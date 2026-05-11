# Human-in-the-loop（旧版，v0）

> **注意**：这是旧版 human-in-the-loop 指南，使用静态断点和 `NodeInterrupt` 异常。推荐使用[新版指南](./human_in_the_loop.md)，它使用更简单的 `interrupt` 函数。

Human-in-the-loop（或"on-the-loop"）通过几种常见的用户交互模式增强 Agent 能力。

常见交互模式：

1. **批准（Approval）**：中断 Agent，向用户展示当前 state，允许用户接受一个操作。
2. **编辑（Editing）**：中断 Agent，向用户展示当前 state，允许用户编辑 Agent state。
3. **输入（Input）**：显式创建一个图节点来收集人类输入，并将该输入直接传递给 Agent state。

使用场景：

1. **审查工具调用**：中断 Agent 以审查和编辑工具调用的结果。
2. **时间旅行**：手动重放和/或分叉 Agent 的过去操作。

## 持久化

所有这些交互模式都由 LangGraph 内置的[持久化](/langgraphjs/concepts/persistence)层实现，它在每步写入图 state 的 checkpoint。持久化允许图停止，以便人类可以审查和/或编辑图的当前 state，然后用人类的输入恢复。

### 断点（静态）

在图流程中的特定位置添加[断点](/langgraphjs/concepts/low_level#breakpoints)是实现 human-in-the-loop 的一种方式。在这种情况下，开发者知道工作流中*哪里*需要人类输入，并在特定图节点之前或之后放置断点：

```typescript
// 用 checkpointer 和断点编译图（在 "step_for_human_in_the_loop" 之前中断）
const graph = builder.compile({
  checkpointer,
  interruptBefore: ["step_for_human_in_the_loop"]
});

const threadConfig = { configurable: { thread_id: "1" }, streamMode: "values" as const };

// 运行图直到断点
for await (const event of await graph.stream(inputs, threadConfig)) {
    console.log(event);
}

// 执行需要 human-in-the-loop 的操作

// 从当前 checkpoint 继续图执行
for await (const event of await graph.stream(null, threadConfig)) {
    console.log(event);
}
```

### 动态断点

开发者可以定义触发断点的*条件*（动态断点）。使用 `NodeInterrupt`——一种可以在节点内部根据某些条件抛出的特殊错误类型：

```typescript
function myNode(state: typeof GraphAnnotation.State): typeof GraphAnnotation.State {
    if (state.input.length > 5) {
        throw new NodeInterrupt(`收到长度超过 5 个字符的输入：${state['input']}`);
    }
    return state;
}
```

触发动态断点后，如果传入 `null` 尝试恢复图执行，图会再次中断，因为该节点会以相同的图 state 重新运行。需要更改图 state 使触发断点的条件不再满足：

```typescript
// 更新 state 以通过动态断点
await graph.updateState(threadConfig, { input: "foo" });
for await (const event of await graph.stream(null, threadConfig)) {
    console.log(event);
}
```

或者，如果想保持当前输入并跳过执行检查的节点，可以用 `"myNode"` 作为第三个位置参数、`null` 作为值来执行图更新：

```typescript
// 此更新将完全跳过节点 `myNode`
await graph.updateState(null, threadConfig, "myNode");
```
