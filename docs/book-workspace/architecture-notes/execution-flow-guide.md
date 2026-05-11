# 执行链路指南

## interrupt() 机制（verified）

`interrupt.ts#L63-L113`

interrupt 不是一个普通的"暂停"，它是一个异常传播链：

```
用户节点调用 interrupt(value)
  → 检查 scratchpad.resume 是否有对应的 resume 值
  → 有 → 直接返回 resume 值（节点继续执行）
  → 无 → throw GraphInterrupt([{ id, value }])
       ↑ 这个异常向上冒泡
  → runner.ts 捕获（isGraphBubbleUp）
  → loop.ts#finishAndHandleError() 处理
  → _suppressInterrupt() 判断：顶层图 → 返回 true（抑制异常）
  → 用户看到的是正常返回，不是报错
```

关键：`_suppressInterrupt` 只在非嵌套图（`!this.isNested`）时返回 true。
子图的 interrupt 会继续向上冒泡，直到顶层图。

## resume 流程（verified）

`interrupt.ts#L83-L103`

```
用户调用 graph.stream(new Command({ resume: "answer" }))
  → loop._first() 处理 Command
  → mapCommand() 把 resume 值写入 pendingWrites
  → loop.isResuming = true
  → 重新执行被中断的节点
  → interrupt() 被再次调用
    → 检查 scratchpad.resume[idx] → 找到 → 返回 resume 值
  → 节点继续执行
```

## 子图命名空间（verified）

`constants.ts#L28-L30`

```
CHECKPOINT_NAMESPACE_SEPARATOR = "|"
CHECKPOINT_NAMESPACE_END = ":"
```

子图的 checkpoint_ns 格式：`"parentNode:taskId|childNode:taskId"`
- 每层子图有独立的 checkpoint_ns
- `isNested` 通过检查 config.configurable 是否有 `CONFIG_KEY_READ` 来判断

## 任务恢复路径（verified）

`loop.ts#L856-L871`

```
skipDoneTasks = true（默认，除非指定了 checkpoint_id）
如果有 checkpointPendingWrites：
  → 对每个 [tid, k, v] in pendingWrites：
    → 找到对应 task（通过 tid 匹配）
    → task.writes.push([k, v])
  → 已完成的 task 不会重新执行（writes 已有值）
```

这是"断点续跑"的核心：checkpoint 保存了部分完成的 writes，恢复时直接跳过已完成的任务。

## durability 模式（verified）

`pregel/index.ts#L1804-L1809`

- `"async"`（默认）：checkpoint 异步写入，不阻塞执行
- `"sync"`：执行完后等所有 checkpoint 写完
- `"exit"`：只在 graph 退出时写 checkpoint（减少 I/O）

`loop.ts#L617`：`durability !== "exit"` 时，每次 putWrites 都立即提交到 checkpointer。
