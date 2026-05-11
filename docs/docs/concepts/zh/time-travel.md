# 时间旅行（Time Travel）⏱️

> **前置要求**：本指南假设你熟悉 LangGraph 的 checkpoint 和 state。如不熟悉，请先阅读[持久化](./persistence.md)概念。

在处理基于模型决策的非确定性系统（如由 LLM 驱动的 Agent）时，详细检查其决策过程很有用：

1. 🤔 **理解推理**：分析导致成功结果的步骤。
2. 🐞 **调试错误**：识别错误发生的位置和原因。
3. 🔍 **探索替代方案**：测试不同路径以发现更好的解决方案。

我们将这些调试技术称为**时间旅行**，由两个关键操作组成：[**回放**](#回放) 🔁 和 [**分叉**](#分叉) 🔀。

## 回放（Replaying）

回放允许我们重新访问和重现 Agent 的过去操作，可以从图的当前 state（或 checkpoint）或特定 checkpoint 进行。

**从当前 state 回放**，只需传入 `null` 作为输入以及 `threadConfig`：

```typescript
const threadConfig = { configurable: { thread_id: "1" }, streamMode: "values" };

for await (const event of await graph.stream(null, threadConfig)) {
    console.log(event);
}
```

**从特定 checkpoint 回放**，先获取线程的所有 checkpoint：

```typescript
const allCheckpoints = [];

for await (const state of graph.getStateHistory(threadConfig)) {
    allCheckpoints.push(state);
}
```

每个 checkpoint 有唯一 ID。确定目标 checkpoint 后（如 `xyz`），在配置中包含其 ID：

```typescript
const threadConfig = {
  configurable: { thread_id: '1', checkpoint_id: 'xyz' },
  streamMode: "values"
};

for await (const event of await graph.stream(null, threadConfig)) {
    console.log(event);
}
```

图会高效地回放之前执行过的节点，而不是重新执行它们——利用其对之前 checkpoint 执行情况的了解。

## 分叉（Forking）

分叉允许你重新访问 Agent 的过去操作并在图中探索替代路径。

要编辑特定 checkpoint（如 `xyz`），在更新图 state 时提供其 `checkpoint_id`：

```typescript
const threadConfig = { configurable: { thread_id: "1", checkpoint_id: "xyz" } };

graph.updateState(threadConfig, { state: "updated state" });
```

这会从 `xyz` 创建一个新的分叉 checkpoint `xyz-fork`，可以从此继续运行图：

```typescript
const threadConfig = {
  configurable: { thread_id: '1', checkpoint_id: 'xyz-fork' },
  streamMode: "values"
};

for await (const event of await graph.stream(null, threadConfig)) {
    console.log(event);
}
```
