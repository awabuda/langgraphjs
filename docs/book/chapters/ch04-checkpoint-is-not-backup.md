# 第四章：Checkpoint 不是备份，是执行的坐标系

> ① 核心结论：Checkpoint 的核心价值不是"保存进度"，而是提供了一个可以精确重现任意历史时刻的坐标系，让 time-travel 和 fork 成为可能。
> ② 关键机制：`versions_seen` 字段记录了每个节点"上次看到"各 channel 的版本，是恢复后重新调度的依据。
> ③ 边界：子图的 checkpoint 通过 `checkpoint_ns` 命名空间隔离，但共享同一个 `thread_id`，这是父子图协调的基础。
> ④ 可迁移原则：用"版本号 + 已见版本"的双表结构来表示"谁知道什么"，比用时间戳或序列号更精确。

---

## Checkpoint 的数据结构不是快照，是坐标

`checkpoint/src/base.ts#L17-L45`

```typescript
interface Checkpoint {
  v: 4,                          // 格式版本
  id: string,                    // uuid6(step)，单调递增
  ts: string,                    // ISO 时间戳
  channel_values: Record<string, unknown>,  // 各 channel 的序列化值
  channel_versions: Record<string, number | string>,  // 各 channel 的版本号
  versions_seen: Record<string, Record<string, number | string>>  // 每个节点上次看到的版本
}
```

`channel_values` 是快照（"现在是什么"），`channel_versions` 是版本号（"变化了多少次"），`versions_seen` 是"谁知道什么"。

三者组合，才能回答"从这个 checkpoint 恢复后，哪些节点需要重新执行"这个问题。

---

## versions_seen 是恢复调度的关键

`algo.ts#L277-L285`

```typescript
for (const task of tasks) {
  checkpoint.versions_seen[task.name] ??= {};
  for (const chan of task.triggers) {
    if (chan in checkpoint.channel_versions) {
      checkpoint.versions_seen[task.name][chan] =
        checkpoint.channel_versions[chan];
    }
  }
}
```

每次 `_applyWrites` 执行后，`versions_seen[nodeName][channelName]` 被更新为当前 channel 版本。这记录了"这个节点上次执行时，它的触发 channel 的版本是多少"。

恢复时，`_prepareNextTasks` 通过比较：
- `checkpoint.channel_versions[chan]`（当前版本）
- `checkpoint.versions_seen[nodeName][chan]`（节点上次看到的版本）

如果当前版本更新，说明 channel 有新数据，节点需要执行。

---

## 两种 checkpoint 的写入时机

`loop.ts` 中有两处写 checkpoint：

**input checkpoint**（`source: "input"`）：在 `_first()` 处理完输入后写入（`loop.ts#L1150`）。这个 checkpoint 记录了"输入已被接受"的状态。如果 graph 在这之后崩溃，恢复时不需要重新处理输入。

**loop checkpoint**（`source: "loop"`）：在每个 superstep 结束后写入（`loop.ts#L785`）。这个 checkpoint 记录了"所有任务都完成，写入已应用"的状态。

两种 checkpoint 的区别：input checkpoint 的 `channel_values` 包含输入数据，loop checkpoint 的 `channel_values` 包含执行结果。

---

## 子图命名空间的隔离机制

`constants.ts#L28-L30`

```
checkpoint_ns 格式：
顶层图：""（空字符串）
子图："{parentNode}:{taskId}|{childNode}:{taskId}"
```

`CHECKPOINT_NAMESPACE_SEPARATOR = "|"`（层级分隔符）
`CHECKPOINT_NAMESPACE_END = ":"`（节点名和 taskId 的分隔符）

子图的每次执行都有唯一的 `taskId`，因此即使同一个子图被调用多次，每次调用都有独立的 checkpoint 命名空间。

这个设计的代价：`getState()` 需要递归解析 `checkpoint_ns`，找到对应的子图实例（`pregel/index.ts#L959-L977`）。

---

## time-travel 的实现

`getStateHistory()` 返回历史 checkpoint 的迭代器（`pregel/index.ts#L1003-L1057`）。

`updateState()` 可以从任意历史 checkpoint 创建新的执行分支（`pregel/index.ts#L1685-L1693`）。

这两个 API 组合，就是 time-travel 的完整实现：
1. 用 `getStateHistory()` 找到目标 checkpoint
2. 用 `updateState()` 在那个 checkpoint 上修改状态
3. 用 `stream(null, { configurable: { checkpoint_id: targetId } })` 从那个 checkpoint 继续执行

---

## durability 控制写入时机的权衡

`pregel/index.ts#L1804-L1809`

三种模式：
- `"async"`（默认）：checkpoint 异步写入，执行不等待写入完成。吞吐量最高，但崩溃时可能丢失最近几个 checkpoint。
- `"sync"`：执行完后等所有 checkpoint 写完。保证一致性，但增加延迟。
- `"exit"`：只在 graph 退出时写 checkpoint。I/O 最少，但崩溃时丢失所有中间状态。

这三种模式是"可靠性 vs 性能"的显式权衡，不是"哪个更好"，而是"哪个适合你的场景"。

---

**本章不覆盖：** 各 checkpoint 后端（Memory、Redis、Postgres、SQLite）的实现细节、checkpoint 的序列化格式（`serde/`）。这些是存储层的关注点，不影响执行语义。
