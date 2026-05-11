# 流式输出（Streaming）

LangGraph 对流式输出提供一流支持，有多种从图运行中流式传回输出的方式。

## 流式图输出（`.stream`）

`.stream` 是用于从图运行中流式传回输出的异步方法。调用时可以指定多种模式（如 `await graph.stream(..., { ...config, streamMode: "values" })`）：

- [`"values"`](/langgraphjs/how-tos/stream-values)：每步后流式输出图 state 的完整值。
- [`"updates"`](/langgraphjs/how-tos/stream-updates)：每步后流式输出 state 的更新。如果同一步骤中有多个更新（如多个节点运行），这些更新会分别流式传输。
- [`"custom"`](/langgraphjs/how-tos/streaming-content)：从图节点内部流式输出自定义数据。
- [`"messages"`](/langgraphjs/how-tos/streaming-tokens)：流式输出调用 LLM 的图节点的 LLM token 和元数据。
- `"debug"`：在图执行过程中流式输出尽可能多的信息。

下图展示了 `values` 和 `updates` 模式的区别：

![values vs updates](./img/streaming/values_vs_updates.png)

## 流式 LLM token 和事件（`.streamEvents`）

此外，可以使用 `streamEvents` 方法流式传回节点**内部**发生的事件，对于流式传输 LLM 调用的 token 很有用。

这是所有 LangChain 对象的标准方法。在图执行时，某些事件会沿途发出，使用 `.streamEvents` 运行图时可以看到这些事件。

所有事件都有 `event`、`name` 和 `data` 字段：

- `event`：正在发出的事件类型。
- `name`：事件名称。
- `data`：与事件关联的数据。

触发事件的操作：

- 每个节点（runnable）在开始执行时发出 `on_chain_start`，执行过程中发出 `on_chain_stream`，完成时发出 `on_chain_end`。节点事件的 `name` 字段包含节点名称。
- 图在执行开始时发出 `on_chain_start`，每个节点执行后发出 `on_chain_stream`，图完成时发出 `on_chain_end`。图事件的 `name` 字段包含 `LangGraph`。
- 向 state channel 的任何写入（即任何时候更新 state key 的值）都会发出 `on_chain_start` 和 `on_chain_end` 事件。

节点内部创建的任何事件（LLM 事件、工具事件、手动发出的事件等）也会出现在 `.streamEvents` 的输出中。

示例：

```typescript
import { ChatOpenAI } from "@langchain/openai";
import { StateGraph, MessagesAnnotation } from "langgraph";

const model = new ChatOpenAI({ model: "gpt-4-turbo-preview" });

function callModel(state: typeof MessagesAnnotation.State) {
  const response = model.invoke(state.messages);
  return { messages: response };
}

const workflow = new StateGraph(MessagesAnnotation)
  .addNode("callModel", callModel)
  .addEdge("start", "callModel")
  .addEdge("callModel", "end");
const app = workflow.compile();

const inputs = [{ role: "user", content: "hi!" }];

for await (const event of app.streamEvents({ messages: inputs }, { version: "v2" })) {
  const kind = event.event;
  console.log(`${kind}: ${event.name}`);
}
```

输出：
```
on_chain_start: LangGraph
on_chain_start: __start__
on_chain_end: __start__
on_chain_start: callModel
on_chat_model_start: ChatOpenAI
on_chat_model_stream: ChatOpenAI
...
on_chat_model_end: ChatOpenAI
on_chain_start: ChannelWrite<callModel,messages>
on_chain_end: ChannelWrite<callModel,messages>
on_chain_stream: callModel
on_chain_end: callModel
on_chain_stream: LangGraph
on_chain_end: LangGraph
```

`on_chat_model_stream` 事件对于流式传输 LLM 响应的 token 特别重要：

```
{
  'event': 'on_chat_model_stream',
  'name': 'ChatOpenAI',
  'metadata': {
    'langgraph_node': 'callModel',  // 告诉我们 LLM 在哪个节点中被调用
    ...
  },
  'data': { 'chunk': AIMessageChunk({ content: 'Hello', id: '...' }) }
}
```

`data.chunk` 包含消息内容和 `id`。`id` 是整个 AIMessage 的 ID（不只是这个 chunk），有助于追踪哪些 chunk 属于同一条消息（便于在 UI 中一起显示）。
