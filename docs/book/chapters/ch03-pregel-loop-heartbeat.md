# 第三章：PregelLoop 是执行引擎的心跳，不是调度器

> ① 核心结论：PregelLoop 是一个状态机，它推进"图执行的状态"，但不直接执行节点——执行交给 PregelRunner 并发处理。
> ② 关键机制：`tick()` 是状态机的单次推进，返回 `true` 表示还有任务要执行，`false` 表示执行结束或需要暂停。
> ③ 边界：`tick()` 是同步状态机推进，`runner.tick()` 是异步并发执行，两者必须交替调用，不能合并。
> ④ 可迁移原则：把"状态机推进"和"副作用执行"分离，是让复杂工作流可测试、可恢复的关键设计。

---

## Loop 和 Runner 的分工

`_runLoop` 的主循环（`pregel/index.ts#L2297-L2329`）：

```typescript
while (await loop.tick({ inputKeys: this.inputChannels })) {
  // loop.tick() 推进状态机，准备好下一批任务
  await runner.tick({ timeout, retryPolicy, ... });
  // runner.tick() 并发执行这批任务
}
```

这个分工不是偶然的。`loop.tick()` 是纯状态机操作：读取当前状态，决定下一批任务，更新内部状态。`runner.tick()` 是副作用操作：并发调用节点函数，收集写入结果。

分离的好处：`loop.tick()` 是可测试的（不需要真实节点），`runner.tick()` 是可替换的（测试时可以用 mock runner）。

---

## tick() 的三条执行路径

`loop.ts#L747-L896`

**路径一：处理输入（第一次调用）**

```typescript
if (![INPUT_DONE, INPUT_RESUMING].includes(this.input)) {
  await this._first(inputKeys);
}
```

`_first()` 处理三种情况：
- 普通输入 → 写入 input channel，保存 input checkpoint
- `Command(resume=...)` → 把 resume 值写入 pendingWrites
- 恢复执行（`isResuming = true`）→ 跳过输入处理

**路径二：有待中断任务（interrupt_before）**

```typescript
} else if (this.toInterrupt.length > 0) {
  this.status = "interrupt_before";
  throw new GraphInterrupt();
}
```

`toInterrupt` 是在 `acceptPush()` 中填充的，当一个 push 任务需要在执行前中断时。

**路径三：所有任务完成（正常推进）**

```typescript
} else if (Object.values(this.tasks).every((task) => task.writes.length > 0)) {
  // 应用写入到 channels
  this.updatedChannels = _applyWrites(...);
  // 保存 loop checkpoint
  await this._putCheckpoint({ source: "loop" });
  // 检查 interrupt_after
  if (shouldInterrupt(...)) {
    this.status = "interrupt_after";
    throw new GraphInterrupt();
  }
}
// 准备下一批任务
const nextTasks = _prepareNextTasks(...);
this.tasks = nextTasks;
if (Object.values(this.tasks).length === 0) {
  this.status = "done";
  return false;
}
return true;
```

这条路径是正常执行的主干：应用写入、保存 checkpoint、检查中断、准备下一批任务。

---

## _prepareNextTasks 是调度的核心

`algo.ts#_prepareNextTasks`（inference：通过 `loop.ts#L810` 调用路径推断）

这个函数根据当前 checkpoint 的 `channel_versions` 和 `versions_seen` 决定哪些节点应该在下一个 superstep 执行。

一个节点被触发的条件：
1. 它的 triggers（订阅的 channels）中，至少有一个 channel 的版本比 `versions_seen[nodeName][channel]` 更新
2. 所有触发 channels 都有值（不为空）

这个机制是"数据驱动调度"：节点不主动请求执行，而是被 channel 变化触发。

---

## putWrites 是任务完成的信号

`loop.ts#L558-L650`

当 `runner.tick()` 执行完一个任务后，调用 `loop.putWrites(taskId, writes)`：

1. 去重特殊 channel 的写入（最后写入获胜）
2. 过滤 UntrackedValue channel 的写入
3. 更新 `checkpointPendingWrites`
4. 如果 `durability !== "exit"`，立即异步提交到 checkpointer
5. 调用 `_outputWrites` 向 stream 发送更新事件
6. 如果有 cache，写入缓存

步骤 4 是"每个任务完成就立即持久化写入"的实现。这意味着即使 graph 在中途崩溃，已完成任务的写入也不会丢失。

---

## 并发执行的安全性保证

`runner.ts` 使用 `promiseBarrier` 模式（`runner.ts#L30-L48`）：

```typescript
function createPromiseBarrier() {
  // 任何一个 promise resolve 都会触发 barrier.next()
  // 而不是等所有 promise 都完成
}
```

这让 runner 可以在任何一个任务完成后立即处理它的写入，而不是等所有任务都完成。对于"部分任务很快完成，部分任务很慢"的场景，这减少了不必要的等待。

但并发执行有一个约束：同一 superstep 内的任务写入在 `_applyWrites` 时统一合并，不是先到先得。这保证了合并结果的确定性。

---

## out_of_steps 是递归保护，不是超时

```typescript
if (this.step > this.stop) {
  this.status = "out_of_steps";
  return false;
}
```

`stop = step + recursionLimit + 1`（`loop.ts#L497`），默认 `recursionLimit = 25`。

这个限制是防止 Agent 无限循环的保护，不是执行时间的限制。一个执行了 26 个 superstep 的 graph 会抛出 `GraphRecursionError`，即使每个 superstep 只用了 1ms。

用 `stepTimeout` 控制单个 superstep 的执行时间，用 `recursionLimit` 控制最大 superstep 数，两者是正交的。

---

**本章不覆盖：** `PregelRunner` 的重试策略（RetryPolicy）、`acceptPush` 的动态任务注入机制。这些在高级执行控制章节展开。
