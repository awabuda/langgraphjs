# 系统全局定位

## verified facts

**LangGraphJS 是什么**：一个基于消息传递（message-passing）的图计算执行引擎，用于构建有状态的 AI Agent 工作流。
- 源码锚点：`libs/langgraph-core/src/pregel/index.ts#L327-L383`（Pregel 类注释）
- "message passing between nodes in discrete supersteps"

**顶层入口**：用户代码通过两种方式接入：
1. `StateGraph` API（高层声明式，`graph/state.ts`）→ 调用 `.compile()` → 返回 `CompiledGraph`（extends `Pregel`）
2. 函数式 API（`entrypoint` + `task`，`pregel/func/`）→ 直接返回 `Pregel` 实例

**执行入口**：`Pregel.invoke()` / `Pregel.stream()` → `_streamIterator()` → `createAndRunLoop()` → `PregelLoop.initialize()` + `PregelRunner`

## 系统分层（verified）

```
用户代码
  ↓
StateGraph.compile() / entrypoint()
  ↓
Pregel (libs/langgraph-core/src/pregel/index.ts)
  ↓
PregelLoop (loop.ts) ← 状态机推进
PregelRunner (runner.ts) ← 任务并发执行
  ↓
Channel 层 (channels/) ← 状态存储与合并
  ↓
Checkpoint 层 (libs/checkpoint/) ← 持久化
  ↓
BaseStore (可选，跨线程长期记忆)
```

## 主执行链（verified）

```
Pregel._streamIterator()
  → PregelLoop.initialize()     # 从 checkpointer 加载历史 checkpoint
  → PregelRunner 创建
  → while loop.tick() == true:
      → loop.tick()             # 推进状态机，准备下一批任务
      → runner.tick()           # 并发执行当前批次任务
        → 每个 task 执行完 → task.writes.push(...)
        → loop.putWrites(taskId, writes)  # 写入 pendingWrites
  → loop.finishAndHandleError() # 清理，保存最终 checkpoint
```

## 状态载体（verified）

- **Channel**：每个 key 对应一个 Channel 实例，Channel 决定值如何合并（LastValue / Topic / BinOp）
- **Checkpoint**：`{ channel_values, channel_versions, versions_seen }` 三元组，是 Channel 状态的序列化快照
- **PregelLoop.channels**：运行时的活跃 Channel 集合，从 Checkpoint 恢复

## inference

- StateGraph 的 `annotation` 系统本质上是在为每个 state key 选择 Channel 类型（LastValue vs BinOp reducer）
- `triggerToNodes` 映射是"哪个 channel 更新了就触发哪些节点"的核心路由表
