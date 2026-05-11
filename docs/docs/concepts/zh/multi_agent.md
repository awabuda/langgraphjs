# 多 Agent 系统（Multi-agent Systems）

[Agent](./agentic_concepts.md#agent-architectures) 是_使用 LLM 决定应用控制流的系统_。随着这些系统变得越来越复杂，你可能遇到以下问题：

- Agent 可用工具太多，对下一步调用哪个工具做出糟糕的决策
- 单个 Agent 难以追踪过于复杂的上下文
- 系统中需要多个专业领域（如规划者、研究者、数学专家等）

为了解决这些问题，可以考虑将应用拆分为多个更小的独立 Agent，并将它们组合成**多 Agent 系统**。这些独立 Agent 可以简单到只有一个提示和一次 LLM 调用，也可以复杂到像 [ReAct](./agentic_concepts.md#react-implementation) Agent 这样。

使用多 Agent 系统的主要好处：

- **模块化**：独立 Agent 使开发、测试和维护 Agent 系统更容易。
- **专业化**：可以创建专注于特定领域的专家 Agent，提升系统整体性能。
- **控制**：可以显式控制 Agent 之间的通信方式（而不是依赖函数调用）。

## 多 Agent 架构

连接多 Agent 系统中 Agent 的几种方式：

- **网络（Network）**：每个 Agent 可以与其他所有 Agent 通信，任何 Agent 都可以决定下一步调用哪个 Agent。
- **监督者（Supervisor）**：每个 Agent 与单个[监督者](https://langchain-ai.github.io/langgraphjs/tutorials/multi_agent/agent_supervisor/) Agent 通信，监督者决定下一步调用哪个 Agent。
- **层级（Hierarchical）**：可以定义带有监督者的监督者的多 Agent 系统，是监督者架构的泛化，允许更复杂的控制流。
- **自定义多 Agent 工作流**：每个 Agent 只与部分 Agent 通信，部分流程是确定性的，只有部分 Agent 可以决定下一步调用哪个 Agent。

### 交接（Handoffs）

在多 Agent 架构中，Agent 可以表示为图节点。每个 Agent 节点执行其步骤并决定是完成执行还是路由到另一个 Agent。**交接**是多 Agent 交互中的常见模式，允许指定：

- **目标**：要导航到的目标 Agent（如节点名称）
- **有效载荷**：传递给该 Agent 的信息（如 state 更新）

在 LangGraph 中，Agent 节点可以返回 `Command` 对象来实现交接：

```ts
const agent = (state: typeof StateAnnotation.State) => {
  const goto = getNextAgent(...)  // 'agent' / 'another_agent'
  return new Command({
    goto: goto,
    update: { foo: "bar" }
  });
};
```

在每个 Agent 节点本身是子图的更复杂场景中，子图中的某个节点可能需要导航到不同的 Agent：

```ts
const some_node_inside_alice = (state) => {
  return new Command({
    goto: "bob",
    update: { foo: "bar" },
    graph: Command.PARENT,  // 指定导航到哪个图
  })
}
```

### 网络架构

在此架构中，Agent 定义为图节点，每个 Agent 可以与其他所有 Agent 通信（多对多连接），并决定下一步调用哪个 Agent：

```ts
const graph = new StateGraph(MessagesAnnotation)
  .addNode("agent1", agent1, { ends: ["agent2", "agent3", "__end__"] })
  .addNode("agent2", agent2, { ends: ["agent1", "agent3", "__end__"] })
  .addNode("agent3", agent3, { ends: ["agent1", "agent2", "__end__"] })
  .addEdge("__start__", "agent1")
  .compile();
```

### 监督者架构

在此架构中，我们将 Agent 定义为节点，并添加一个监督者节点（LLM），决定下一步调用哪个 Agent 节点：

```ts
const supervisor = async (state: typeof MessagesAnnotation.State) => {
  const response = await model.withStructuredOutput(...).invoke(...);
  return new Command({ goto: response.next_agent });
};

const graph = new StateGraph(MessagesAnnotation)
  .addNode("supervisor", supervisor, { ends: ["agent1", "agent2", "__end__"] })
  .addNode("agent1", agent1, { ends: ["supervisor"] })
  .addNode("agent2", agent2, { ends: ["supervisor"] })
  .addEdge("__start__", "supervisor")
  .compile();
```

### 自定义多 Agent 工作流

在此架构中，将各个 Agent 作为图节点添加，并提前定义 Agent 调用的顺序：

- **显式控制流（普通边）**：通过普通图边显式定义应用控制流（Agent 通信的顺序）。这是最确定性的变体——我们总是提前知道下一步调用哪个 Agent。
- **动态控制流（条件边）**：允许 LLM 决定应用控制流的部分，使用 `Command` 实现。

## Agent 间通信

构建多 Agent 系统时，最重要的是弄清楚 Agent 如何通信。主要考虑：

- 如果两个 Agent 有[**不同的 state schema**](#不同的-state-schema)?
- 如何通过[**共享消息列表**](#共享消息列表)通信？

### 不同的 State Schema

Agent 可能需要与其他 Agent 不同的 state schema。有两种方式：

- 定义带有独立 state schema 的[子图](./low_level.md#subgraphs) Agent。如果子图和父图之间没有共享 state key（channel），需要添加输入/输出转换。
- 定义带有私有输入 state schema 的 Agent 节点函数，与整体图 state schema 不同，允许传递只需要执行该特定 Agent 的信息。

### 共享消息列表

Agent 通信最常见的方式是通过共享 state channel，通常是消息列表。当通过共享消息列表通信时，有一个额外考虑：Agent 应该共享其思考过程的**完整历史**还是只共享**最终结果**？

**共享完整历史**：Agent 与所有其他 Agent 共享其思考过程的完整历史（"草稿本"）。好处是可能帮助其他 Agent 做出更好的决策，提升系统整体推理能力。缺点是随着 Agent 数量和复杂度增长，"草稿本"会快速增长，可能需要额外的[内存管理](./memory.md#管理长对话历史)策略。

**只共享最终结果**：Agent 有自己的私有"草稿本"，只与其他 Agent 共享最终结果。这种方法对于有许多 Agent 或更复杂 Agent 的系统可能更好。
