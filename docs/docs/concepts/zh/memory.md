# 内存（Memory）

## 什么是内存？

AI 应用中的内存是指处理、存储和有效回忆过去交互信息的能力。有了内存，Agent 可以从反馈中学习并适应用户偏好。本指南分为两部分：短期内存和长期内存。

**短期内存**（或线程范围内存）可以在与用户的单次对话线程**内**随时回忆。LangGraph 将短期内存作为 Agent [state](low_level.md#state) 的一部分管理。State 使用 [checkpointer](persistence.md#checkpoints) 持久化到数据库，线程可以随时恢复。

**长期内存**在对话线程**间**共享，可以_随时_、**在任意线程**中回忆。记忆按自定义命名空间范围划分，不只限于单个 thread ID。LangGraph 提供 [store](persistence.md#memory-store) 来保存和回忆长期记忆。

## 短期内存

短期内存让应用记住单个[线程](persistence.md#threads)或对话中的之前交互。

LangGraph 将短期内存作为 Agent state 的一部分管理，通过线程范围的 checkpoint 持久化。这种 state 通常包括对话历史和其他有状态数据（如上传的文件、检索的文档或生成的工件）。

### 管理长对话历史

长对话对今天的 LLM 是一个挑战。完整历史可能超出 LLM 的上下文窗口，导致不可恢复的错误。即使 LLM 技术上支持完整上下文长度，大多数 LLM 在长上下文中表现也较差——会被过时或离题内容"分心"，同时响应时间更慢、成本更高。

常见技术：

#### 编辑消息列表

最直接的方法是从列表中删除旧消息（类似最近最少使用缓存）。

```typescript
const StateAnnotation = Annotation.Root({
  myList: Annotation<any[]>({
    reducer: (existing, updates) => {
      if (Array.isArray(updates)) {
        return [...existing, ...updates];
      } else if (typeof updates === "object" && updates.type === "keep") {
        return existing.slice(updates.from, updates.to);
      }
      return existing;
    },
    default: () => [],
  }),
});

function myNode(state: State) {
  return {
    // 只保留最后 5 个值
    myList: { type: "keep", from: -5, to: undefined },
  };
}
```

如果使用 LangChain 消息和 `messagesStateReducer` reducer（或 `MessagesAnnotation`），可以使用 `RemoveMessage`：

```typescript
function myNode2(state: State) {
  // 从 `messages` 列表中删除除最后 2 条以外的所有消息
  const deleteMessages = state.messages
    .slice(0, -2)
    .map((m) => new RemoveMessage({ id: m.id }));
  return { messages: deleteMessages };
}
```

#### 总结过去的对话

修剪或删除消息可能丢失信息。某些应用受益于使用聊天模型总结消息历史的更复杂方法：

```typescript
const MyGraphAnnotation = Annotation.Root({
  ...MessagesAnnotation.spec,
  summary: Annotation<string>,
});

async function summarizeConversation(state: State) {
  const summary = state.summary || "";
  let summaryMessage: string;

  if (summary) {
    summaryMessage =
      `这是迄今为止的对话摘要：${summary}\n\n` +
      "通过考虑上面的新消息来扩展摘要：";
  } else {
    summaryMessage = "创建上面对话的摘要：";
  }

  const messages = [...state.messages, new HumanMessage({ content: summaryMessage })];
  const model = new ChatOpenAI();
  const response = await model.invoke(messages);

  // 删除除最新 2 条以外的所有消息
  const deleteMessages = state.messages
    .slice(0, -2)
    .map((m) => new RemoveMessage({ id: m.id }));

  return {
    summary: response.content,
    messages: deleteMessages,
  };
}
```

#### 何时删除消息

大多数 LLM 有最大支持上下文窗口（以 token 计）。决定何时截断消息的简单方法是计算消息历史中的 token，在接近限制时截断。可以使用 `trimMessages` 工具：

```typescript
import { trimMessages } from "@langchain/core/messages";

trimMessages(messages, {
  strategy: "last",
  tokenCounter: new ChatOpenAI({ modelName: "gpt-4" }),
  maxTokens: 45,
  startOn: "human",
  endOn: ["human", "tool"],
  includeSystem: true,
});
```

## 长期内存

LangGraph 中的长期内存允许系统在不同对话或会话间保留信息。与线程范围的短期内存不同，长期内存保存在自定义"命名空间"中。

LangGraph 将长期记忆以 JSON 文档形式存储在 [store](persistence.md#memory-store) 中。每条记忆按自定义 `namespace`（类似文件夹）和唯一 `key`（类似文件名）组织：

```typescript
import { InMemoryStore } from "@langchain/langgraph";

const store = new InMemoryStore();
const userId = "my-user";
const applicationContext = "chitchat";
const namespace = [userId, applicationContext];

await store.put(namespace, "a-memory", {
  rules: [
    "用户喜欢简短、直接的语言",
    "用户只说中文和 TypeScript",
  ],
  "my-key": "my-value",
});

// 按 ID 获取记忆
const item = await store.get(namespace, "a-memory");

// 在此命名空间内列出记忆，按内容过滤
const items = await store.search(namespace, {
  filter: { "my-key": "my-value" },
});
```

### 写入记忆

**热路径写入记忆**：在应用主逻辑运行时创建记忆（实时）。例如 ChatGPT 使用 `save_memories` 工具将记忆作为内容字符串更新。优点：实时发生，用户可以看到何时存储记忆。缺点：使 Agent 的决策复杂化，可能降低工具调用性能，并导致存储的记忆较少（因为 Assistant 在多任务处理）。

**后台写入记忆**：作为独立的图或函数更新记忆。由于在后台发生，不会增加延迟。将应用逻辑与记忆逻辑分离，使其更模块化、易于管理。缺点：需要考虑写入记忆的频率，以及何时触发此任务。

### 管理记忆

**管理单个配置文件（Profile）**：将记忆管理为单个持续更新的文档。适用于有关用户、组织或其他实体的范围明确的特定信息。查询简单（对 JSON 文档的简单 GET 操作）。精度较高，但召回率较低（因为需要预先建模领域）。

**管理记忆集合**：将记忆保存为文档集合，可存储无限量的信息。适用于需要在长时间范围内反复提取和记忆项目的情况。这种方法倾向于更高的召回率，但查询和管理更复杂。

### 表示记忆

**更新自身指令**：让用户个性化 Agent 应遵循的规则和指令。使用"反思"或"元提示"步骤——用当前指令集和与用户的对话提示 LLM，指示 LLM 优化指令：

```typescript
const callModel = async (state: State, store: BaseStore) => {
  const namespace = ["agent_instructions"];
  const instructions = await store.get(namespace, "agent_a");
  const prompt = promptTemplate.format({
    instructions: instructions[0].value.instructions,
  });
  // ... 其余逻辑
};

const updateInstructions = async (state: State, store: BaseStore) => {
  const namespace = ["instructions"];
  const currentInstructions = await store.search(namespace);
  // 记忆逻辑
  const output = await llm.invoke(prompt);
  await store.put(["agent_instructions"], "agent_a", {
    instructions: output.content,
  });
};
```

**少样本示例**：将记忆存储为因果示例，每条记忆存储输入/上下文和预期响应。包含推理轨迹（思维链）可以提供足够的上下文，使记忆在未来使用时不太可能被误用。
