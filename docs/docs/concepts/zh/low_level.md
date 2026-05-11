# LangGraph 术语表

## 图（Graphs）

LangGraph 的核心是将 Agent 工作流建模为图。你用三个关键组件定义 Agent 的行为：

1. [`State`](#state)：表示应用当前快照的共享数据结构，用 `Annotation` 对象表示。

2. [`Nodes`](#nodes)：编码 Agent 逻辑的 JavaScript/TypeScript 函数。接收当前 `State` 作为输入，执行计算或副作用，返回更新后的 `State`。

3. [`Edges`](#edges)：根据当前 `State` 决定下一步执行哪个 `Node` 的函数，可以是条件分支或固定跳转。

通过组合 `Nodes` 和 `Edges`，你可以创建复杂的循环工作流，随时间演化 `State`。真正的能力来自 LangGraph 管理 `State` 的方式。强调一点：`Nodes` 和 `Edges` 只是普通的 JavaScript/TypeScript 函数，可以包含 LLM 调用，也可以只是普通代码。

简言之：_节点做事，边决定下一步做什么_。

LangGraph 底层图算法使用[消息传递](https://en.wikipedia.org/wiki/Message_passing)定义通用程序。当一个 Node 完成操作后，它沿一条或多条边向其他节点发送消息。接收节点执行其函数，将结果消息传递给下一批节点，如此循环。受 Google [Pregel](https://research.google/pubs/pregel-a-system-for-large-scale-graph-processing/) 系统启发，程序以离散的"超步（super-steps）"方式推进。

超步可以理解为对图节点的一次迭代。并行运行的节点属于同一个超步，顺序运行的节点属于不同超步。图执行开始时，所有节点处于 `inactive`（非活跃）状态。当节点在任意入边（或"channel"）上收到新消息（状态）时变为 `active`（活跃）。活跃节点执行函数并返回更新。每个超步结束时，没有收到消息的节点投票 `halt`，将自己标记为 `inactive`。当所有节点都 `inactive` 且没有消息在传输时，图执行终止。

### StateGraph

`StateGraph` 类是主要的图类，由用户定义的 `State` 对象参数化（使用 `Annotation` 对象定义，作为第一个参数传入）。

### MessageGraph（已弃用）{#messagegraph}

`MessageGraph` 是一种特殊类型的图，其 `State` 只是一个消息数组。除了聊天机器人场景外很少使用，因为大多数应用需要比消息数组更复杂的 `State`。

### 编译图

构建图时，先定义 [state](#state)，再添加 [nodes](#nodes) 和 [edges](#edges)，最后编译。编译做了什么，为什么需要它？

编译是一个简单步骤，对图结构做基本检查（如没有孤立节点等），也是指定运行时参数（如 checkpointer 和[断点](#breakpoints)）的地方。通过调用 `.compile` 方法编译图：

```typescript
const graph = graphBuilder.compile(...);
```

使用图之前**必须**先编译。

## State

定义图时，第一步是定义图的 `State`。`State` 包含图结构信息以及指定如何应用状态更新的 [`reducer` 函数](#reducers)。`State` 的 schema 将作为图中所有 `Nodes` 和 `Edges` 的输入 schema，应使用 `Annotation` 对象定义。所有 `Nodes` 会向 `State` 发送更新，这些更新通过指定的 `reducer` 函数应用。

### Annotation

指定图 schema 的方式是定义一个根 `Annotation` 对象，其中每个 key 是 state 中的一项。

#### 多个 schema

通常，所有图节点使用单一的 state annotation 通信，即读写相同的 state channel。但有时需要更多控制：

- 内部节点可以传递图输入/输出不需要的信息。
- 可能希望为图使用不同的输入/输出 schema。例如输出只包含单个相关的输出 key。

节点可以向图内部的私有 state channel 写入，用于内部节点通信——只需定义一个私有 annotation `PrivateState`。

也可以为图定义显式的输入和输出 schema。这种情况下，定义一个包含所有图操作相关 key 的"内部" schema，同时定义 `input` 和 `output` schema 作为"内部" schema 的子集，约束图的输入输出。

示例：

```ts
import {
  Annotation,
  START,
  StateGraph,
  StateType,
  UpdateType,
} from "@langchain/langgraph";

const InputStateAnnotation = Annotation.Root({
  user_input: Annotation<string>,
});

const OutputStateAnnotation = Annotation.Root({
  graph_output: Annotation<string>,
});

const OverallStateAnnotation = Annotation.Root({
  foo: Annotation<string>,
  bar: Annotation<string>,
  user_input: Annotation<string>,
  graph_output: Annotation<string>,
});

const node1 = async (state: typeof InputStateAnnotation.State) => {
  return { foo: state.user_input + " name" };
};

const node2 = async (state: typeof OverallStateAnnotation.State) => {
  return { bar: state.foo + " is" };
};

const node3 = async (state: typeof OverallStateAnnotation.State) => {
  return { graph_output: state.bar + " Lance" };
};

const graph = new StateGraph<...>({
  input: InputStateAnnotation,
  output: OutputStateAnnotation,
  stateSchema: OverallStateAnnotation,
})
  .addNode("node1", node1)
  .addNode("node2", node2)
  .addNode("node3", node3)
  .addEdge("__start__", "node1")
  .addEdge("node1", "node2")
  .addEdge("node2", "node3")
  .compile();

await graph.invoke({ user_input: "My" });
// { graph_output: "My name is Lance" }
```

注意 `node1` 的输入 schema 是 `InputStateAnnotation.State`，但它写入了 `OverallStateAnnotation` 中的 `foo`。这是因为节点可以写入图 state 中的任意 channel。图 state 是初始化时定义的所有 state channel 的并集。

### Reducers

Reducer 是理解节点更新如何应用到 `State` 的关键。`State` 中的每个 key 都有独立的 reducer 函数。若未显式指定 reducer，则该 key 的所有更新都直接覆盖原值。

**示例 A（无 reducer）：**

```typescript
const State = Annotation.Root({
  foo: Annotation<number>,
  bar: Annotation<string[]>,
});
```

输入 `{ foo: 1, bar: ["hi"] }`，第一个节点返回 `{ foo: 2 }`，状态变为 `{ foo: 2, bar: ["hi"] }`。第二个节点返回 `{ bar: ["bye"] }`，状态变为 `{ foo: 2, bar: ["bye"] }`。

**示例 B（有 reducer）：**

```typescript
const State = Annotation.Root({
  foo: Annotation<number>,
  bar: Annotation<string[]>({
    reducer: (state: string[], update: string[]) => state.concat(update),
    default: () => [],
  }),
});
```

`bar` 字段有 reducer，输入 `{ foo: 1, bar: ["hi"] }`，第一个节点返回 `{ foo: 2 }`，状态变为 `{ foo: 2, bar: ["hi"] }`。第二个节点返回 `{ bar: ["bye"] }`，状态变为 `{ foo: 2, bar: ["hi", "bye"] }`——`bar` 通过数组拼接合并。

### 在图 State 中使用消息

#### 为什么使用消息？

大多数现代 LLM 提供商有接受消息列表的聊天模型接口。LangChain 的 `ChatModel` 接受 `Message` 对象列表作为输入，包括 `HumanMessage`（用户输入）和 `AIMessage`（LLM 响应）等形式。

#### 在图中使用消息

在 graph state 中存储对话历史是常见需求。可以在图 state 中添加一个存储 `Message` 对象列表的 key，并用 reducer 函数注解（见下面的 `messages` key）。reducer 函数告诉图如何用每次 state 更新来更新消息列表。不指定 reducer 时，每次 state 更新会用最新提供的值覆盖消息列表。

如果需要手动更新图 state 中的消息（如 human-in-the-loop），使用 `(a, b) => a.concat(b)` 这样的 reducer 会把手动发送的 state 更新追加到现有消息列表，而不是更新已有消息。为避免这个问题，需要能追踪消息 ID 并正确覆盖已有消息的 reducer——可以使用预置的 `messagesStateReducer` 函数。

#### 序列化

除了追踪消息 ID，`messagesStateReducer` 还会在 `messages` channel 收到 state 更新时，尝试将消息反序列化为 LangChain `Message` 对象。这允许以以下格式发送图输入/state 更新：

```ts
// 支持这种格式
{ messages: [new HumanMessage({ content: "message" })] }

// 也支持这种格式
{ messages: [{ role: "user", content: "message" }] }
```

#### MessagesAnnotation

由于在 state 中使用消息列表非常常见，LangGraph 提供了预置的 `MessagesAnnotation`，其包含一个 `messages` key（`BaseMessage` 对象列表），使用 `messagesStateReducer` 作为 reducer：

```typescript
import { MessagesAnnotation, StateGraph } from "@langchain/langgraph";

const graph = new StateGraph(MessagesAnnotation)
  .addNode(...)
  ...
```

等价于手动定义：

```typescript
export const StateAnnotation = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: messagesStateReducer,
    default: () => [],
  }),
});
```

通常消息只是 state 的一部分，可以扩展 `MessagesAnnotation` 添加更多字段：

```typescript
const StateWithDocuments = Annotation.Root({
  ...MessagesAnnotation.spec,
  documents: Annotation<string[]>,
});
```

## Nodes

LangGraph 中，节点通常是 JavaScript/TypeScript 函数（同步或 `async`），**第一个**位置参数是 [state](#state)，可选的**第二个**位置参数是 "config"，包含可选的[可配置参数](#configuration)（如 `thread_id`）。

使用 `addNode` 方法向图添加节点：

```typescript
const myNode = (state: typeof GraphAnnotation.State, config?: RunnableConfig) => {
  console.log("In node: ", config.configurable?.user_id);
  return { results: `Hello, ${state.input}!` };
};

const builder = new StateGraph(GraphAnnotation)
  .addNode("myNode", myNode)
  ...
```

### `START` 节点

`START` 节点是特殊节点，表示向图发送用户输入的节点。引用它的主要目的是确定哪些节点应该首先被调用：

```typescript
import { START } from "@langchain/langgraph";
graph.addEdge(START, "nodeA");
```

### `END` 节点

`END` 节点是特殊节点，表示终止节点。当某些边完成后不需要后续操作时引用它：

```typescript
import { END } from "@langchain/langgraph";
graph.addEdge("nodeA", END);
```

## Edges

边定义了逻辑如何路由以及图如何决定停止。有几种关键类型：

- **普通边**：直接从一个节点到下一个节点。
- **条件边**：调用函数决定下一步去哪个节点。
- **入口点**：用户输入到达时首先调用哪个节点。
- **条件入口点**：调用函数决定用户输入到达时首先调用哪个节点。

一个节点可以有多条出边。若一个节点有多条出边，**所有**目标节点都会作为下一个超步的一部分**并行**执行。

### 普通边

```typescript
graph.addEdge("nodeA", "nodeB");
```

### 条件边

```typescript
graph.addConditionalEdges("nodeA", routingFunction);
// 或带映射
graph.addConditionalEdges("nodeA", routingFunction, {
  true: "nodeB",
  false: "nodeC",
});
```

> **提示**：如果需要在单个函数中同时更新状态和路由，使用 [`Command`](#command) 替代条件边。

### 入口点

```typescript
import { START } from "@langchain/langgraph";
const graph = new StateGraph(...)
  .addEdge(START, "nodeA")
  .compile();
```

### 条件入口点

```typescript
const graph = new StateGraph(...)
  .addConditionalEdges(START, routingFunction)
  .compile();
```

## `Send`

默认情况下，`Nodes` 和 `Edges` 提前定义，操作同一个共享 state。但有时边在运行前不可知，或者希望同时存在不同版本的 `State`。常见例子是 map-reduce 设计模式：一个节点可能生成对象数组，你想对所有对象应用另一个节点。对象数量事先未知（边的数量未知），下游节点的输入 `State` 应该不同（每个生成的对象一个）。

LangGraph 支持从条件边返回 `Send` 对象来支持这种设计模式。`Send` 接受两个参数：节点名称和传递给该节点的 state：

```typescript
const continueToJokes = (state: { subjects: string[] }) => {
  return state.subjects.map(
    (subject) => new Send("generate_joke", { subject })
  );
};

const graph = new StateGraph(...)
  .addConditionalEdges("nodeA", continueToJokes)
  .compile();
```

## `Command`

在同一个节点中同时执行 state 更新和路由控制有时很方便。LangGraph 通过从节点函数返回 `Command` 对象来实现：

```ts
const myNode = (state: typeof StateAnnotation.State) => {
  return new Command({
    update: { foo: "bar" },  // state 更新
    goto: "myOtherNode",     // 控制流
  });
};
```

使用 `Command` 时，必须在 `addNode` 中添加 `ends` 参数：

```typescript
.addNode("myNode", myNode, { ends: ["myOtherNode"] })
```

### 何时使用 Command 而不是条件边？

- 需要**同时**更新图 state **并**路由到不同节点时，使用 `Command`（例如实现多 Agent 交接）。
- 只需要条件路由而不更新 state 时，使用条件边。

### 在父图中导航到节点

使用子图时，可以指定 `graph: Command.PARENT` 从子图节点导航到父图中的不同节点：

```ts
const myNode = (state: typeof StateAnnotation.State) => {
  return new Command({
    update: { foo: "bar" },
    goto: "other_subgraph",
    graph: Command.PARENT,
  });
};
```

### 在工具中使用

从工具内部更新图 state 是常见用例：

```ts
const lookupUserInfo = tool(async (input, config) => {
  const userInfo = getUserInfo(config);
  return new Command({
    update: {
      user_info: userInfo,
      messages: [new ToolMessage({ content: "成功查询用户信息", tool_call_id: config.toolCall.id })],
    },
  });
}, { ... });
```

从工具返回 `Command` 时，**必须**在 `Command.update` 中包含 `messages`，且消息列表中**必须**包含 `ToolMessage`。

## 持久化（Persistence）

LangGraph 通过 checkpointer 为 Agent state 提供内置持久化。Checkpointer 在每个超步保存图 state 的快照，允许随时恢复。这实现了 human-in-the-loop 交互、内存管理和容错等功能。

## 线程（Threads）

LangGraph 中的线程表示图与用户之间的单个会话或对话。使用 checkpointing 时，单次对话中的轮次（甚至单次图执行中的步骤）通过唯一的 thread ID 组织。

## 存储（Storage）

LangGraph 通过 `BaseStore` 接口提供内置文档存储。与按 thread ID 保存 state 的 checkpointer 不同，store 使用自定义命名空间组织数据，实现跨线程持久化，让 Agent 能维护长期记忆、从过去交互中学习。

## 图迁移

即使使用 checkpointer 追踪 state，LangGraph 也能轻松处理图定义（节点、边、state）的迁移：

- 对于已结束的线程（未中断），可以更改整个图拓扑
- 对于当前已中断的线程，支持除重命名/删除节点外的所有拓扑更改
- 对于修改 state，添加和删除 key 完全向前和向后兼容
- 重命名的 state key 在现有线程中会丢失已保存的 state

## 配置（Configuration）

创建图时，可以将某些部分标记为可配置，常用于在模型或系统提示之间轻松切换：

```typescript
const config = { configurable: { llm: "anthropic" } };
await graph.invoke(inputs, config);
```

在节点中访问配置：

```typescript
const nodeA = (state, config) => {
  const llmType = config?.configurable?.llm;
  ...
};
```

### 递归限制

递归限制设置图在单次执行中可以执行的最大[超步](#graphs)数。达到限制时，LangGraph 会抛出 `GraphRecursionError`。默认值为 25 步：

```ts
await graph.invoke(inputs, { recursionLimit: 50 });
```

## `interrupt`

使用 `interrupt` 函数在特定点**暂停**图，以收集用户输入：

```ts
import { interrupt } from "@langchain/langgraph";

const humanApprovalNode = (state: typeof StateAnnotation.State) => {
  const answer = interrupt({ question: "是否继续？" });
  ...
};
```

通过传递带 `resume` key 的 `Command` 对象来恢复图执行：

```ts
await graph.stream(new Command({ resume: "用户输入" }), threadConfig);
```

## 断点（Breakpoints）

断点在特定点暂停图执行，支持逐步调试。断点由 LangGraph 的**持久化层**驱动，在每个图步骤后保存 state。

## 子图（Subgraphs）

子图是在另一个图的节点中使用的图，是封装的体现。使用子图的原因：

- 构建[多 Agent 系统](./multi_agent.md)
- 在多个图中复用一组节点
- 让不同团队独立开发图的不同部分

两种向父图添加子图的方式：

**直接添加编译后的子图**（父图和子图共享 state key 时）：
```ts
.addNode("subgraph", subgraphBuilder.compile());
```

**添加调用子图的函数**（父图和子图有不同 state schema 时）：
```ts
const callSubgraph = async (state: typeof StateAnnotation.State) => {
  return subgraph.invoke({ subgraph_key: state.parent_key });
};
.addNode("subgraph", callSubgraph)
```

## 可视化

LangGraph 内置将图渲染为 Mermaid 图的功能：

```ts
const representation = graph.getGraph();
const image = await representation.drawMermaidPng();
```

## 流式输出（Streaming）

LangGraph 对流式输出提供一流支持，支持多种流式模式：

- `"values"`：每步后流式输出完整 state 值。
- `"updates"`：每步后流式输出 state 更新。
- `"messages"`：流式输出节点内 LLM 调用的 token 和元数据。
- `"custom"`：从图节点内部流式输出自定义数据。
- `"debug"`：流式输出尽可能多的执行信息。
