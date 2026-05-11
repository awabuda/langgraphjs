# 第二章：Channel 是状态的通信协议，不是存储容器

> ① 核心结论：Channel 的本质是"写入语义"的定义，不同 Channel 类型决定了多个节点同时写入同一个 key 时会发生什么。
> ② 关键机制：`update(values[])` 是 Channel 的核心方法，接收本 superstep 内所有写入，返回是否发生变化。
> ③ 边界：`LastValue` 在多节点并发写入时抛出 `InvalidUpdateError`；这不是 bug，是设计上的显式约束。
> ④ 可迁移原则：在任何需要"合并来自多个来源的写入"的场景中，把合并逻辑从执行逻辑中分离出来，是降低复杂度的有效手段。

---

## 为什么不用一个大对象表示状态

最直觉的做法是用一个普通的 JavaScript 对象表示图的状态，每个节点读取并修改这个对象。但这个做法在并行执行时立刻遇到问题：两个节点同时修改同一个字段，谁的结果算数？

LangGraph 的回答是：把"谁的结果算数"这个问题从执行逻辑里分离出来，交给 Channel 处理。每个 key 对应一个 Channel 实例，Channel 的 `update()` 方法定义了合并规则。

这个分离有一个重要后果：节点不需要知道"其他节点也在写同一个 key"。节点只管写，Channel 负责合并。

---

## 三种核心 Channel 的语义差异

**LastValue：写入冲突是错误，不是竞争。**

`last_value.ts#L34-L43`

```typescript
update(values: Value[]): boolean {
  if (values.length === 0) return false;
  if (values.length !== 1) {
    throw new InvalidUpdateError(
      "LastValue can only receive one value per step.",
      { lc_error_code: "INVALID_CONCURRENT_GRAPH_UPDATE" }
    );
  }
  this.value = [values[values.length - 1]];
  return true;
}
```

`LastValue` 是最严格的 Channel：一个 superstep 内，只允许一个节点写入这个 key。如果两个节点都写了，直接抛出 `InvalidUpdateError`。这不是"最后写入获胜"，而是"不允许并发写入"。

这个设计适合状态字段是"当前值"语义的场景，比如 `currentStep: number`、`status: string`。

**Topic：收集所有写入，顺序不保证。**

`topic.ts#L54-L76`

```typescript
update(values: Array<Value | Value[]>): boolean {
  let updated = false;
  if (!this.accumulate) {
    updated = this.values.length > 0;
    this.values = [];  // 每 step 清空
  }
  const flatValues = values.flat() as Value[];
  if (flatValues.length > 0) {
    if (this.unique) {
      // 去重逻辑
    } else {
      updated = true;
      this.values.push(...flatValues);
    }
  }
  return updated;
}
```

`Topic` 收集本 superstep 内所有写入，默认每 step 清空（`accumulate: false`）。它是 `TASKS` channel 的类型，用于收集节点发出的 `Send` 包（动态路由）。

`accumulate: false` 的语义很重要：Topic 不是消息队列，它是"当前 step 的广播收件箱"，每 step 开始时清空。

**BinOp（通过 reducer）：自定义合并函数。**

`channels/binop.ts`（inference：通过 `graph/annotation.ts` 的 reducer 参数实现）

StateGraph 里最常用的 `messages` 字段使用的就是 BinOp 语义：

```typescript
const StateAnnotation = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (state, update) => state.concat(update),
    default: () => [],
  }),
});
```

每个节点可以返回 `{ messages: [newMessage] }`，BinOp Channel 会把所有写入用 reducer 合并。这让"追加消息"成为天然并发安全的操作。

---

## Channel 版本号是调度的信号，不是数据版本

`_applyWrites` 在每次 Channel 被更新时递增版本号（`algo.ts#L347-L349`）：

```typescript
if (updated && getNextVersion !== undefined) {
  checkpoint.channel_versions[chan] = getNextVersion(maxVersion);
}
```

`_prepareNextTasks` 在准备下一批任务时，通过比较 `channel_versions` 和 `versions_seen[nodeName]` 来判断"这个节点的触发条件是否满足"。如果 channel 版本比节点上次看到的版本新，说明有新数据，节点应该被触发。

这个机制是 LangGraph 调度的核心：不是"节点主动轮询"，而是"channel 版本变化被动触发"。

---

## consume() 和 finish() 是生命周期钩子

`base.ts#L78-L92`

`consume()` 在节点读取 channel 后被调用，某些 Channel 类型用它来"消费"值（防止重复触发）。`finish()` 在 graph 执行结束时被调用，`LastValueAfterFinish` 用它来延迟暴露值（`last_value.ts#L127-L133`）。

这两个钩子让 Channel 可以参与执行的生命周期，而不只是被动存储。

---

## 边界：EphemeralValue 和 UntrackedValue

`EphemeralValue`：值不写入 checkpoint，每次 graph 调用结束后清空。适合传递"当前调用的上下文"，不需要跨调用持久化。

`UntrackedValue`：写入操作不触发 channel 版本更新，因此不会触发依赖它的节点。同时，写入也不保存到 checkpoint（`loop.ts#L583-L599`：明确过滤掉 UntrackedValue 的写入）。

这两种 Channel 是"不需要持久化"场景的显式支持，而不是靠调用方自己绕开 checkpoint 机制。

---

**本章不覆盖：** Channel 如何从 Checkpoint 恢复（`emptyChannels` 函数）、`NamedBarrierValue` 的 fan-in 语义。这些在 Checkpoint 章节和高级调度章节展开。
