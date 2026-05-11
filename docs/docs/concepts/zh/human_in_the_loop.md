# Human-in-the-loop（人机协作）

> **提示**：本指南使用新的 `interrupt` 函数。从 LangGraph 0.2.31 起，推荐使用 `interrupt` 函数设置断点，它简化了 human-in-the-loop 模式。

**Human-in-the-loop**（或"on-the-loop"）工作流将人类输入集成到自动化流程中，允许在关键阶段进行决策、验证或修正。这在**基于 LLM 的应用**中尤其有用，因为底层模型可能偶尔产生不准确的结果。在低容错场景（如合规、决策或内容生成）中，人类参与通过审查、修正或覆盖模型输出来确保可靠性。

## 使用场景

Human-in-the-loop 工作流的主要使用场景：

1. **审查工具调用**：人类可以在工具执行前审查、编辑或批准 LLM 请求的工具调用。
2. **验证 LLM 输出**：人类可以审查、编辑或批准 LLM 生成的内容。
3. **提供上下文**：让 LLM 明确请求人类输入以获取澄清或额外细节，或支持多轮对话。

## `interrupt`

LangGraph 中的 `interrupt` 函数通过在特定节点暂停图、向人类展示信息、并用其输入恢复图来实现 human-in-the-loop 工作流。`interrupt` 函数与 `Command` 对象配合使用来恢复图：

```typescript
import { interrupt } from "@langchain/langgraph";

function humanNode(state: typeof GraphAnnotation.State) {
  const value = interrupt({
    text_to_revise: state.some_text,
  });
  return {
    some_text: value,
  };
}

const graph = workflow.compile({
  checkpointer, // interrupt 工作需要 checkpointer
});

const threadConfig = { configurable: { thread_id: "some_id" } };
await graph.invoke(someInput, threadConfig);

// 以下代码可以在一段时间后、在不同进程中运行

// 用人类输入恢复图
const valueFromHuman = "...";
await graph.invoke(new Command({ resume: valueFromHuman }), threadConfig);
```

## 使用要求

使用 `interrupt` 需要：

1. **指定 checkpointer** 在每步后保存图 state。
2. 在适当位置**调用 `interrupt()`**。
3. 用 **thread ID** **运行图**直到触发 `interrupt`。
4. 使用 `invoke`/`stream` **恢复执行**。

## 设计模式

Human-in-the-loop 工作流通常有三种**操作**：

1. **批准或拒绝**：在关键步骤（如 API 调用）前暂停，审查并批准操作。若拒绝，可阻止图执行该步骤，并可能采取替代操作。
2. **编辑图 state**：暂停图以审查和编辑图 state，用于纠正错误或用额外信息更新 state。
3. **获取输入**：在图的特定步骤明确请求人类输入，用于收集额外信息或支持多轮对话。

> **注意**：`interrupt` 函数通过抛出特殊的 `GraphInterrupt` 错误来传播。因此应避免在 `interrupt` 函数周围使用 `try/catch` 块，或者如果使用，确保在 `catch` 块中重新抛出 `GraphInterrupt` 错误。

### 批准或拒绝

在关键步骤前暂停，根据人类的批准或拒绝，图可以继续执行或采取替代路径：

```typescript
function humanApproval(state: typeof GraphAnnotation.State): Command {
  const isApproved = interrupt({
    question: "这样做正确吗？",
    llm_output: state.llm_output,
  });

  if (isApproved) {
    return new Command({ goto: "some_node" });
  } else {
    return new Command({ goto: "another_node" });
  }
}

const graph = graphBuilder
  .addNode("human_approval", humanApproval)
  .compile({ checkpointer });

const threadConfig = { configurable: { thread_id: "some_id" } };
await graph.invoke(new Command({ resume: true }), threadConfig);
```

### 审查和编辑 State

```typescript
function humanEditing(state: typeof GraphAnnotation.State): Command {
  const result = interrupt({
    task: "审查 LLM 输出并进行必要的编辑。",
    llm_generated_summary: state.llm_generated_summary,
  });

  return {
    llm_generated_summary: result.edited_text,
  };
}

await graph.invoke(
  new Command({ resume: { edited_text: "编辑后的文本" } }),
  threadConfig
);
```

### 审查工具调用

```typescript
function humanReviewNode(state: typeof GraphAnnotation.State): Command {
  const humanReview = interrupt({
    question: "这样做正确吗？",
    tool_call: toolCall,
  });

  const [reviewAction, reviewData] = humanReview;

  if (reviewAction === "continue") {
    return new Command({ goto: "run_tool" });
  } else if (reviewAction === "update") {
    const updatedMsg = getUpdatedMsg(reviewData);
    return new Command({
      goto: "run_tool",
      update: { messages: [updatedMsg] },
    });
  } else if (reviewAction === "feedback") {
    const feedbackMsg = getFeedbackMsg(reviewData);
    return new Command({
      goto: "call_llm",
      update: { messages: [feedbackMsg] },
    });
  }
}
```

### 多轮对话

多轮对话涉及 Agent 和人类之间的多次来回交互，让 Agent 能以对话方式从人类获取额外信息：

```typescript
// 每个 Agent 使用独立的 human 节点
function humanInput(state: typeof GraphAnnotation.State) {
  const humanMessage = interrupt("human_input");
  return {
    messages: [{ role: "human", content: humanMessage }]
  };
}

// 多个 Agent 共享同一个 human 节点
function humanNode(state: typeof MessagesAnnotation.State): Command {
  const userInput = interrupt("准备好接收用户输入。");
  const activeAgent = ...; // 从 state 确定当前活跃的 Agent

  return new Command({
    goto: activeAgent,
    update: {
      messages: [{ role: "human", content: userInput }]
    }
  });
}
```

### 验证人类输入

如果需要在图内部（而不是客户端）验证人类提供的输入，可以在单个节点中使用多次 interrupt 调用：

```typescript
function humanNode(state: typeof GraphAnnotation.State) {
  let question = "你的年龄是多少？";

  while (true) {
    const answer = interrupt(question);

    if (typeof answer !== "number" || answer < 0) {
      question = `'${answer}' 不是有效的年龄。你的年龄是多少？`;
      continue;
    } else {
      break;
    }
  }

  return { age: answer };
}
```

## `Command` 原语

使用 `interrupt` 函数时，图会在 interrupt 处暂停并等待用户输入。

通过 `invoke` 或 `stream` 方法传入 `Command` 原语来恢复图执行：

1. **向 `interrupt` 传递值**：用 `new Command({ resume: value })` 向图提供数据（如用户响应）。执行从 `interrupt` 所在节点的**开头**恢复，但这次 `interrupt(...)` 调用会返回传入的值而不是暂停图。

   ```typescript
   await graph.invoke(new Command({ resume: { age: "25" } }), threadConfig);
   ```

2. **更新图 state**：用 `Command({ goto: ..., update: ... })` 修改图 state。恢复从 `interrupt` 所在节点的开头开始，但使用更新后的 state。

   ```typescript
   await graph.invoke(
     new Command({ resume: "出发！", update: { foo: "bar" } }),
     threadConfig
   );
   ```

## 与 `invoke` 配合使用

使用 `stream` 运行图时，会收到 `Interrupt` 事件告知 `interrupt` 被触发。

`invoke` 不返回 interrupt 信息。要访问此信息，必须在调用 `invoke` 后使用 `getState` 方法获取图 state：

```typescript
// 运行图直到 interrupt
const result = await graph.invoke(inputs, threadConfig);

// 获取图 state 以获取 interrupt 信息
const state = await graph.getState(threadConfig);

console.log(state.values);  // state 值
console.log(state.tasks);   // pending tasks（包含 interrupts）

// 用用户输入恢复图
await graph.invoke(new Command({ resume: { age: "25" } }), threadConfig);
```

## 从 interrupt 恢复是如何工作的？

从 `interrupt` 恢复时，图执行从**最后一次触发 `interrupt` 的图节点的开头**开始。

从节点开头到 `interrupt` 的**所有代码都会重新执行**：

```typescript
let counter = 0;

function node(state: State) {
  // 恢复时，从节点开头到 interrupt 的所有代码都会重新执行
  counter += 1;
  console.log(`> 进入节点：第 ${counter} 次`);

  const answer = interrupt();

  console.log("counter 的值是：", counter);
}
```

恢复后，counter 会再次递增，输出：
```
> 进入节点：第 2 次
counter 的值是：2
```

## 常见陷阱

### 副作用

将有副作用的代码（如 API 调用）放在 `interrupt` **之后**，避免在节点恢复时重复执行：

```typescript
// 错误：API 调用在 interrupt 之前，恢复时会重新执行
function humanNode(state) {
  apiCall(); // 恢复时会再次执行！
  const answer = interrupt(question);
}

// 正确：API 调用在 interrupt 之后
function humanNode(state) {
  const answer = interrupt(question);
  apiCall(answer); // 在 interrupt 之后，没问题
}
```

### 作为函数调用的子图

当以函数方式调用子图时，**父图**会从调用子图的节点**开头**恢复执行（子图中触发了 `interrupt`）。**子图**也会从调用 `interrupt()` 的节点**开头**恢复。

### 使用多个 interrupt

在单个节点中使用多个 interrupt 时，LangGraph 维护一个特定于执行该节点的任务的 resume 值列表。恢复时，从节点开头开始，对于每个遇到的 interrupt，LangGraph 检查任务的 resume 列表中是否存在匹配值。匹配是**严格基于索引**的，因此节点内 interrupt 调用的顺序至关重要。

为避免问题，不要在执行之间动态更改节点结构（添加、删除或重新排序 interrupt 调用）。
