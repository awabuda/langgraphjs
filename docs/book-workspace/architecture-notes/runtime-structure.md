# 运行时结构

## PregelLoop 状态机（verified）

状态字段：`status: "pending" | "done" | "interrupt_before" | "interrupt_after" | "out_of_steps"`

核心字段：
- `channels`：当前 step 的 Channel 实例集合
- `checkpoint`：当前 checkpoint（包含 channel_versions）
- `checkpointPendingWrites`：本 step 内已完成任务的待提交写入
- `tasks`：当前 step 待执行的任务集合（`Record<string, PregelExecutableTask>`）
- `step`：当前步骤计数器
- `stop`：最大步骤数（= step + recursionLimit + 1）

源码锚点：`loop.ts#L216-L317`

## tick() 的三条分支（verified）

`loop.ts#L747-L896`

```
tick() 调用时：
  分支1：input 未处理 → _first(inputKeys)  # 处理输入，写入 input checkpoint
  分支2：有待中断任务 → throw GraphInterrupt  # interrupt_before
  分支3：所有 tasks 都有 writes → 
    _applyWrites()  # 把 writes 应用到 channels
    _putCheckpoint({ source: "loop" })  # 保存 checkpoint
    检查 interruptAfter → 可能 throw GraphInterrupt
    _prepareNextTasks()  # 根据 channel 变化准备下一批任务
    如果没有新 tasks → status = "done", return false
    检查 interruptBefore → 可能 throw GraphInterrupt
    return true  # 继续下一轮
```

## PregelRunner 并发模型（verified）

`runner.ts#L83-L120`

- 每次 `runner.tick()` 拿到 `loop.tasks`，并发执行所有任务
- 任务完成后调用 `loop.putWrites(taskId, writes)`
- 使用 `promiseBarrier` 模式：任何任务完成就触发检查，不等全部完成
- 支持 `maxConcurrency` 限制并发数
- 任务错误处理：`GraphBubbleUp`（向上冒泡）vs 普通错误（收集后统一抛出）

## Channel 类型与语义（verified）

| Channel 类型 | 源文件 | 语义 |
|-------------|--------|------|
| `LastValue` | channels/last_value.ts | 每 step 最多一个写入，多写报错 |
| `Topic` | channels/topic.ts | 收集所有写入，可配置 unique/accumulate |
| `BinOp` | channels/binop.ts | 用 reducer 函数合并所有写入（如 messages 的 append） |
| `EphemeralValue` | channels/ephemeral_value.ts | 不持久化，每 step 后清空 |
| `UntrackedValue` | channels/untracked_value.ts | 不写入 checkpoint |
| `NamedBarrierValue` | channels/named_barrier_value.ts | 等所有指定节点都写入后才触发 |

## _applyWrites 的确定性保证（verified）

`algo.ts#L245-L349`

关键设计：
1. tasks 按 path 前 3 个元素排序（确定性）
2. 先 consume 被读取的 channels（触发版本号递增）
3. 按 channel 分组所有 writes
4. 调用 `channel.update(vals)` 合并
5. 更新 `checkpoint.versions_seen[task.name]`（用于 interrupt 检测）

## Checkpoint 结构（verified）

`checkpoint/src/base.ts#L17-L45`

```typescript
{
  v: 4,                          // 格式版本
  id: string,                    // uuid6(step)
  ts: string,                    // ISO 时间戳
  channel_values: Record<string, unknown>,  // 各 channel 的序列化值
  channel_versions: Record<string, number | string>,  // 各 channel 的版本号
  versions_seen: Record<string, Record<string, number | string>>  // 每个节点上次看到的版本
}
```

`versions_seen` 是 interrupt 检测的关键：`shouldInterrupt()` 通过比较 `checkpoint.channel_versions` 和 `checkpoint.versions_seen[INTERRUPT]` 来判断是否有新的更新。
