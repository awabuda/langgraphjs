# 持久化（Persistence）

LangGraph 通过 checkpointer 实现了内置的持久化层。当你用 checkpointer 编译图时，checkpointer 在每个超步保存图 state 的 `checkpoint`（检查点）。这些 checkpoint 保存在 `thread`（线程）中，可以在图执行后访问。因为 `thread` 允许在执行后访问图 state，所以 human-in-the-loop、内存管理、时间旅行和容错等强大功能都成为可能。

## 线程（Threads）

线程是 checkpointer 为每个保存的 checkpoint 分配的唯一 ID 或线程标识符。使用 checkpointer 调用图时，**必须**在 config 的 `configurable` 部分指定 `thread_id`：

```ts
{"configurable": {"thread_id": "1"}}
```

## Checkpoint

Checkpoint 是每个超步保存的图 state 快照，用 `StateSnapshot` 对象表示，包含以下关键属性：

- `config`：与此 checkpoint 关联的配置。
- `metadata`：与此 checkpoint 关联的元数据。
- `values`：此时刻 state channel 的值。
- `next`：图中下一步要执行的节点名称元组。
- `tasks`：包含下一步要执行任务信息的 `PregelTask` 对象元组。如果该步骤之前尝试过，会包含错误信息。如果图在节点内部被动态中断，tasks 会包含与中断相关的额外数据。

以下面这个简单图为例，调用后会保存 4 个 checkpoint：

```typescript
import { StateGraph, START, END, MemorySaver, Annotation } from "@langchain/langgraph";

const GraphAnnotation = Annotation.Root({
  foo: Annotation<string>,
  bar: Annotation<string[]>({
    reducer: (a, b) => [...a, ...b],
    default: () => [],
  })
});

function nodeA(state: typeof GraphAnnotation.State) {
  return { foo: "a", bar: ["a"] };
}

function nodeB(state: typeof GraphAnnotation.State) {
  return { foo: "b", bar: ["b"] };
}

const workflow = new StateGraph(GraphAnnotation)
  .addNode("nodeA", nodeA)
  .addNode("nodeB", nodeB)
  .addEdge(START, "nodeA")
  .addEdge("nodeA", "nodeB")
  .addEdge("nodeB", END);

const checkpointer = new MemorySaver();
const graph = workflow.compile({ checkpointer });

const config = { configurable: { thread_id: "1" } };
await graph.invoke({ foo: "" }, config);
```

执行后会有 4 个 checkpoint：

- 空 checkpoint，下一个执行节点为 `START`
- 包含用户输入 `{foo: '', bar: []}` 的 checkpoint，下一个执行节点为 `nodeA`
- 包含 `nodeA` 输出 `{foo: 'a', bar: ['a']}` 的 checkpoint，下一个执行节点为 `nodeB`
- 包含 `nodeB` 输出 `{foo: 'b', bar: ['a', 'b']}` 的 checkpoint，没有下一个执行节点

注意 `bar` channel 的值包含两个节点的输出，因为 `bar` channel 有 reducer。

### 获取 state

```typescript
// 获取最新 state 快照
const config = { configurable: { thread_id: "1" } };
const state = await graph.getState(config);

// 获取特定 checkpoint_id 的 state 快照
const configWithCheckpoint = {
  configurable: {
    thread_id: "1",
    checkpoint_id: "1ef663ba-28fe-6528-8002-5a559208592c"
  }
};
const stateWithCheckpoint = await graph.getState(configWithCheckpoint);
```

示例输出：

```
{
  values: { foo: 'b', bar: ['a', 'b'] },
  next: [],
  config: { configurable: { thread_id: '1', checkpoint_ns: '', checkpoint_id: '...' } },
  metadata: { source: 'loop', writes: { nodeB: { foo: 'b', bar: ['b'] } }, step: 2 },
  created_at: '2024-08-29T19:19:38.821749+00:00',
  parent_config: { ... },
  tasks: []
}
```

### 获取 state 历史

```typescript
const config = { configurable: { thread_id: "1" } };
const history = await graph.getStateHistory(config);
```

返回按时间倒序排列的 `StateSnapshot` 对象列表（最新的在前）。

### 回放（Replay）

用 `thread_id` 和 `checkpoint_id` 调用图时，会从对应 checkpoint **重放**图执行。LangGraph 知道某个 checkpoint 是否已执行过，若已执行则直接重放该步骤，不重新执行。

```typescript
const config = {
  configurable: {
    thread_id: "1",
    checkpoint_id: "0c62ca34-ac19-445d-bbb0-5b4984975b2a"
  }
};
await graph.invoke(inputs, config);
```

### 更新 state

除了从特定 checkpoint 重放，还可以**编辑**图 state：

```typescript
await graph.updateState(config, { foo: "2", bar: ["b"] });
```

`updateState` 的更新方式与节点更新相同——会经过 reducer 函数处理。例如上面的例子，`foo` 会被覆盖（无 reducer），`bar` 会追加（有 reducer），结果为 `{ foo: "2", bar: ["a", "b"] }`。

`updateState` 的第三个参数 `asNode` 可以指定此更新来自哪个节点，从而控制下一步执行哪个节点。

## Memory Store（内存存储）

Checkpointer 按 thread 保存 state，但如果想在**跨线程**保留信息怎么办？例如聊天机器人需要在与同一用户的**所有**对话中记住特定信息。

这就是 `Store` 接口的用途。`InMemoryStore` 可以跨线程存储用户信息：

```ts
import { InMemoryStore } from "@langchain/langgraph";

const inMemoryStore = new InMemoryStore();

const userId = "1";
const namespaceForMemory = [userId, "memories"];

// 保存记忆
const memoryId = uuid4();
const memory = { food_preference: "I like pizza" };
await inMemoryStore.put(namespaceForMemory, memoryId, memory);

// 读取记忆
const memories = await inMemoryStore.search(namespaceForMemory);
```

记忆对象的属性：
- `value`：记忆的值（字典）
- `key`：此命名空间中记忆的 UUID
- `namespace`：命名空间字符串列表
- `created_at`：创建时间戳
- `updated_at`：更新时间戳

编译图时同时传入 checkpointer 和 store：

```ts
const graph = builder.compile({
  checkpointer,
  store: inMemoryStore
});
```

在节点中通过 `config` 访问 store：

```ts
const updateMemory = async (
  state: typeof MessagesAnnotation.State,
  config: LangGraphRunnableConfig
) => {
  const store = config.store;
  const userId = config.configurable.user_id;
  const namespace = [userId, "memories"];
  await store.put(namespace, uuid4(), { memory });
};
```

## Checkpointer 库

底层 checkpointing 由符合 `BaseCheckpointSaver` 接口的 checkpointer 对象驱动。LangGraph 提供多种实现：

- `@langchain/langgraph-checkpoint`：基础接口和内存实现（`MemorySaver`），适合实验。已包含在 LangGraph 中。
- `@langchain/langgraph-checkpoint-sqlite`：使用 SQLite 数据库（`SqliteSaver`），适合本地工作流。需单独安装。
- `@langchain/langgraph-checkpoint-postgres`：使用 Postgres 数据库（`PostgresSaver`），LangGraph Cloud 使用。适合生产环境。需单独安装。
- `@langchain/langgraph-checkpoint-mongodb`：使用 MongoDB 数据库（`MongoDBSaver`）。需单独安装。

### Checkpointer 接口

每个 checkpointer 实现以下方法：

- `.put`：存储 checkpoint 及其配置和元数据。
- `.putWrites`：存储与 checkpoint 关联的中间写入（即 pending writes）。
- `.getTuple`：根据配置获取 checkpoint 元组。用于 `graph.getState()` 中填充 `StateSnapshot`。
- `.list`：列出匹配给定配置和过滤条件的 checkpoint。用于 `graph.getStateHistory()` 中填充 state 历史。

### 序列化器

Checkpointer 保存图 state 时需要序列化 channel 值，使用序列化器对象完成。`@langchain/langgraph-checkpoint` 定义了序列化器协议和默认实现，支持多种类型，包括 LangChain/LangGraph 原语、日期时间、枚举等。

## 功能

### Human-in-the-loop

Checkpointer 支持 human-in-the-loop 工作流，允许人类检查、中断和批准图步骤。人类需要能在任意时刻查看图 state，图需要在人类更新 state 后恢复执行。

### 内存（Memory）

Checkpointer 允许交互之间的"记忆"。对于重复的人类交互（如对话），后续消息可以发送到同一线程，该线程会保留之前的记忆。

### 时间旅行（Time Travel）

Checkpointer 支持"时间旅行"，允许用户重放之前的图执行以审查和/或调试特定步骤。此外，checkpointer 可以在任意 checkpoint 分叉图 state，探索替代路径。

### 容错（Fault-tolerance）

Checkpointing 还提供容错和错误恢复：如果一个或多个节点在某个超步失败，可以从上一个成功步骤重启图。此外，当图节点在某个超步中途失败时，LangGraph 会存储同一超步中其他成功完成节点的 pending checkpoint writes，这样恢复执行时不会重新运行已成功的节点。

#### Pending Writes

当图节点在某个超步中途执行失败时，LangGraph 存储同一超步中其他成功完成节点的 pending checkpoint writes，这样恢复执行时不会重新运行已成功的节点。
