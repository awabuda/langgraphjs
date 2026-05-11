# 断点（Breakpoints）

断点在特定点暂停图执行，支持逐步调试。断点由 LangGraph 的**持久化层**驱动，在每个图步骤后保存 state。断点也可用于实现 [**human-in-the-loop**](./human_in_the_loop.md) 工作流，但推荐使用 [`interrupt` 函数](./human_in_the_loop.md#interrupt)。

## 使用要求

使用断点需要：

1. **指定 checkpointer** 在每步后保存图 state。
2. **设置断点**，指定执行应在哪里暂停。
3. 用 **thread ID** **运行图**，在断点处暂停执行。
4. 使用 `invoke`/`stream` **恢复执行**。

## 设置断点

有两种设置断点的方式：

1. 在节点执行**之前**或**之后**，通过在**编译时**或**运行时**设置断点——称为**静态断点**。
2. 在节点**内部**使用 `NodeInterrupt` 错误。

### 静态断点

静态断点在节点执行**之前**或**之后**触发，通过在**编译时**或**运行时**指定 `interruptBefore` 和 `interruptAfter` 来设置：

**编译时设置：**

```typescript
const graph = graphBuilder.compile({
    interruptBefore: ["nodeA"],
    interruptAfter: ["nodeB", "nodeC"],
    checkpointer: ...,
});

const threadConfig = { configurable: { thread_id: "someThread" } };

// 运行图直到断点
await graph.invoke(inputs, threadConfig);

// 可选：根据用户输入更新图 state
await graph.updateState(update, threadConfig);

// 恢复图
await graph.invoke(null, threadConfig);
```

**运行时设置：**

```typescript
await graph.invoke(
    inputs,
    {
        configurable: { thread_id: "someThread" },
        interruptBefore: ["nodeA"],
        interruptAfter: ["nodeB", "nodeC"]
    }
);

// 恢复图
await graph.invoke(null, { configurable: { thread_id: "someThread" } });
```

> **注意**：不能在运行时为**子图**设置静态断点，必须在编译时设置。

静态断点对于调试特别有用，可以逐节点步进图执行，或在特定节点暂停图执行。

### `NodeInterrupt` 错误

> **推荐**：如果要实现 [human-in-the-loop](./human_in_the_loop.md) 工作流，推荐使用 `interrupt` 函数而不是 `NodeInterrupt` 错误。`interrupt` 函数更易用且更灵活。

开发者可以定义触发断点的条件（动态断点）。这使用 `NodeInterrupt`，这是一种特殊类型的错误，可以在节点内部根据某些条件抛出：

```typescript
function myNode(state: typeof GraphAnnotation.State) {
    if (state.input.length > 5) {
        throw new NodeInterrupt(`收到长度超过 5 个字符的输入：${state.input}`);
    }
    return state;
}
```

触发动态断点后，如果尝试传入 `null` 简单地恢复图执行，图会再次中断，因为该节点会以相同的图 state 重新运行。需要更改图 state 使触发动态断点的条件不再满足：

```typescript
// 更新 state 以通过动态断点
await graph.updateState({ input: "foo" }, threadConfig);
```

或者，如果想保持当前输入并跳过执行检查的节点，可以用 `"myNode"` 作为第三个位置参数、`null` 作为值来执行图更新。这不会更新图 state，但会以 `myNode` 身份运行更新，有效地跳过该节点：

```typescript
// 此更新将完全跳过节点 `myNode`
await graph.updateState(null, threadConfig, "myNode");
```
