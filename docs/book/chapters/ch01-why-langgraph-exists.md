# 第一章：LangGraph 解决的不是 AI 问题，是工程问题

> ① 核心结论：LangGraph 的核心价值不是让 AI 更聪明，而是让"AI 执行过程"可中断、可恢复、可审计。
> ② 关键机制：Pregel 消息传递模型 + Checkpoint 持久化，两者结合才能做到"任意位置暂停并从断点恢复"。
> ③ 边界：没有 checkpointer 时，LangGraph 退化为普通的有向图执行器，失去持久化和 human-in-the-loop 能力。
> ④ 可迁移原则：任何需要"长时间运行 + 人工干预 + 错误恢复"的工作流，都适合用这套模型。

---

## LangChain 已经够用了，为什么还需要 LangGraph

用 LangChain 写一个简单的 Agent 很容易：定义工具，写 prompt，调用 LLM，执行工具，循环。但当这个 Agent 需要在某一步等待人工审批，或者在执行到一半时崩溃后从断点重新开始，LangChain 的链式调用模型就没有答案了。

链式调用是无状态的。每次调用从头开始，执行完就结束，中间的状态保存在调用栈上，调用结束就消失。这对于"一次性问答"足够，但对于"多轮、可中断、可恢复"的工作流是根本性的缺陷。

LangGraph 的出发点是：把 Agent 执行过程建模为一个**有状态的图计算**，状态在 superstep 之间持久化，节点之间通过 Channel 通信，任意位置可以暂停并等待外部输入。

---

## 三个设计决策决定了架构形状

**决策一：用 Pregel 模型而不是 DAG 执行器。**

DAG 执行器（如 Airflow、LangChain 的 Chain）假设执行路径在运行前已知。Pregel 模型（来自 Google 的大规模图计算论文）假设图的执行是迭代的：每个 superstep，所有节点根据收到的消息决定是否执行，执行结果写入 Channel，Channel 变化触发下一批节点。

这个区别很关键：Pregel 模型天然支持**循环**（Agent 可以反复调用工具直到满足条件）和**并行**（同一 superstep 内的节点并发执行）。

源码锚点：`pregel/index.ts#L327` 注释明确写着 "message-passing graph computation model inspired by Google's Pregel system"。

**决策二：Channel 是状态的唯一载体，不同 Channel 决定合并语义。**

在 LangGraph 里，图的"状态"不是一个大对象，而是一组 Channel 的集合。每个 Channel 有自己的合并规则：

- `LastValue`：每 step 最多一个写入，多个节点同时写同一个 key 会报错（`last_value.ts#L38-L43`）
- `Topic`：收集所有写入，适合消息队列场景
- `BinOp`（通过 reducer 函数）：把所有写入用 reducer 合并，`messages` 字段的 append 语义就是这么实现的

这个设计让"状态如何演化"成为一个可配置的问题，而不是硬编码在执行逻辑里。

**决策三：Checkpoint 不是备份，是执行的一等公民。**

每个 superstep 结束后，PregelLoop 都会把当前所有 Channel 的状态序列化成 Checkpoint 写入存储（`loop.ts#L785`）。这个 Checkpoint 包含三个字段：

```
channel_values：每个 channel 的当前值
channel_versions：每个 channel 的版本号（单调递增）
versions_seen：每个节点上次"看到"各 channel 时的版本号
```

`versions_seen` 是最反直觉的字段。它不是用来恢复状态的，而是用来判断"中断发生后，哪些 channel 有了新的更新"，从而决定恢复时哪些节点需要重新执行（`algo.ts#L124-L159`）。

---

## 没有 Checkpointer 时系统退化

这是一个值得单独说的边界：当 `checkpointer` 未配置时，`PregelLoop` 仍然运行，但：

1. `_putCheckpoint` 不写入任何存储（`loop.ts#L1271`：`if (doCheckpoint) storeCheckpoint(checkpoint)`）
2. `interrupt()` 函数会抛出 `GraphValueError: No checkpointer set`（`interrupt.ts#L76-L78`）
3. `getState()` 和 `getStateHistory()` 抛出 `GraphValueError`（`pregel/index.ts#L947-L950`）

换句话说，LangGraph 的核心特性（human-in-the-loop、time-travel、断点恢复）全部依赖 checkpointer。没有 checkpointer，它只是一个能处理循环和并行的图执行器。

---

## 可迁移原则

Pregel + Checkpoint 的组合适用于任何满足以下条件的工作流：
- 执行时间超过单次 HTTP 请求（需要持久化）
- 需要在某个节点等待外部输入（需要 interrupt）
- 执行可能失败，需要从中间步骤恢复（需要 checkpoint + resume）

不适用的场景：
- 简单的一次性问答（过度设计）
- 实时性要求极高（checkpoint I/O 有延迟）
- 完全无状态的批处理（不需要 interrupt 和 resume）

---

**本章不覆盖：** Channel 的具体实现、Pregel 执行引擎的内部细节、Checkpoint 的存储后端选择。这些在后续章节展开。
