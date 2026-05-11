# 函数式 API（Functional API）

> **注意**：函数式 API 需要 `@langchain/langgraph>=0.2.42`。

## 概述

**函数式 API** 允许你以最小的代码改动，将 LangGraph 的核心功能——[持久化](./persistence.md)、[内存](./memory.md)、[human-in-the-loop](./human_in_the_loop.md) 和[流式输出](./streaming.md)——添加到现有应用中。

它的设计目标是将这些功能集成到使用标准语言原语（`if` 语句、`for` 循环、函数调用等）进行分支和控制流的现有代码中。与许多需要将代码重构为显式管道或 DAG 的数据编排框架不同，函数式 API 允许你在不强制使用刚性执行模型的情况下集成这些功能。

**函数式 API** 使用两个关键构建块：

- **`entrypoint`**：工作流的起点包装器，封装工作流逻辑并管理执行流，包括处理长时间运行的任务和中断。
- **`task`**：表示工作的离散单元（如 API 调用或数据处理步骤），可以在 entrypoint 中异步执行。Tasks 返回一个类似 future 的对象，可以被 await 或同步解析。

> **提示**：对于偏好声明式方法的用户，LangGraph 的[图 API](./low_level.md) 允许使用图范式定义工作流。两种 API 共享相同的底层运行时，可以在同一应用中混用。

## 示例

下面是一个简单应用，写一篇文章并中断以请求人类审查：

```typescript
import { task, entrypoint, interrupt, MemorySaver } from "@langchain/langgraph";

const writeEssay = task("write_essay", (topic: string): string => {
  return `关于主题的文章：${topic}`;
});

const workflow = entrypoint(
  { checkpointer: new MemorySaver(), name: "workflow" },
  async (topic: string) => {
    const essay = await writeEssay(topic);
    const isApproved = interrupt({
      essay,
      action: "请批准/拒绝这篇文章",
    });

    return {
      essay,
      isApproved,
    };
  }
);
```

工作流会写一篇关于主题的文章，然后暂停等待人类审查。工作流可以无限期中断，直到提供审查意见。

恢复时，工作流从头开始执行，但因为 `writeEssay` task 的结果已保存，会从 checkpoint 加载而不是重新计算。

## Entrypoint

`entrypoint` 函数可以从一个函数创建工作流，封装工作流逻辑并管理执行流。

### 定义

**entrypoint** 通过向 `entrypoint` 函数传递一个函数来定义。

函数**必须接受单个位置参数**作为工作流输入。如果需要传递多个数据，使用对象作为第一个参数的输入类型。

通常需要向 `entrypoint` 函数传递 **checkpointer** 以启用持久化和 human-in-the-loop 等功能：

```typescript
import { entrypoint, MemorySaver } from "@langchain/langgraph";

const checkpointer = new MemorySaver();

const myWorkflow = entrypoint(
  { checkpointer, name: "myWorkflow" },
  async (someInput: Record<string, any>): Promise<number> => {
    // 可能涉及长时间运行任务（如 API 调用）的逻辑
    // 可能被 human-in-the-loop 中断
    return result;
  }
);
```

> **重要**：entrypoint 的**输入**和**输出**必须是 JSON 可序列化的，以支持 checkpointing。

### 可注入参数

声明 `entrypoint` 时，可以使用 `getPreviousState` 函数和其他工具访问运行时自动注入的额外参数：

| 参数 | 描述 |
|------|------|
| **config** | 访问运行时配置，自动作为 `entrypoint` 函数的第二个参数（但不是 `task`，因为 task 可以有可变数量的参数） |
| **config.store** | `BaseStore` 实例，用于长期记忆 |
| **config.writer** | 用于流式传输自定义数据的 `writer` |
| **getPreviousState()** | 使用 `getPreviousState` 访问给定线程上一个 checkpoint 关联的 state |

### 执行

```typescript
const config = { configurable: { thread_id: "some_thread_id" } };

// invoke
await myWorkflow.invoke(someInput, config);

// stream
for await (const chunk of await myWorkflow.stream(someInput, config)) {
  console.log(chunk);
}
```

### 恢复

中断后恢复执行，通过向 `Command` 原语传递 **resume** 值：

```typescript
import { Command } from "@langchain/langgraph";

await myWorkflow.invoke(new Command({ resume: someResumeValue }), config);
```

**从临时错误中恢复**

要从临时错误（如模型提供商中断）中恢复，用 `null` 和相同的 **thread id** 运行 `entrypoint`：

```typescript
await myWorkflow.invoke(null, config);
```

### 状态管理

当 `entrypoint` 用 `checkpointer` 定义时，它在同一 **thread id** 的连续调用之间在 checkpoint 中存储信息。

可以使用 `getPreviousState` 函数访问上一次调用的 state：

```typescript
const myWorkflow = entrypoint(
  { checkpointer, name: "myWorkflow" },
  async (number: number) => {
    const previous = getPreviousState<number>();
    return number + (previous ?? 0);
  }
);

await myWorkflow.invoke(1, config); // 1（之前为 undefined）
await myWorkflow.invoke(2, config); // 3（之前为 1）
```

#### `entrypoint.final`

`entrypoint.final` 是一个特殊原语，允许**解耦**保存在 checkpoint 中的值和 entrypoint 的**返回值**：

```typescript
const myWorkflow = entrypoint(
  { checkpointer, name: "myWorkflow" },
  async (number: number) => {
    const previous = getPreviousState<number>();
    // 向调用者返回 previous 值，同时将 2 * number 保存到 checkpoint
    return entrypoint.final({
      value: previous ?? 0,
      save: 2 * number,
    });
  }
);

await myWorkflow.invoke(3, config); // 0（之前为 undefined）
await myWorkflow.invoke(1, config); // 6（之前为 3 * 2 = 6）
```

## Task

**task** 表示工作的离散单元（如 API 调用或数据处理步骤）。有三个关键特征：

- **异步执行**：task 设计为异步执行，允许多个操作并发运行而不阻塞。
- **Checkpointing**：task 结果保存到 checkpoint，实现从上次保存 state 恢复工作流。
- **重试**：task 可以配置重试策略以处理临时错误。

### 定义

```typescript
import { task } from "@langchain/langgraph";

const slowComputation = task("slowComputation", async (inputValue: any) => {
  // 模拟长时间运行的操作
  return result;
});
```

> **重要**：task 的**输出**必须是 JSON 可序列化的。

### 执行

**task** 只能从 **entrypoint**、另一个 **task** 或[状态图节点](./low_level.md#nodes)内部调用，不能直接从主应用代码调用：

```typescript
const myWorkflow = entrypoint(
  { checkpointer, name: "myWorkflow" },
  async (someInput: number) => {
    return await slowComputation(someInput);
  }
);
```

### 重试策略

```typescript
const slowComputation = task(
  {
    name: "slowComputation",
    retry: { maxAttempts: 1 }, // 最多尝试 1 次
  },
  async (inputValue: any) => {
    return result;
  }
);
```

## 何时使用 Task

**task** 在以下场景很有用：

- **Checkpointing**：需要将长时间运行操作的结果保存到 checkpoint，恢复工作流时无需重新计算。
- **Human-in-the-loop**：构建需要人类干预的工作流时，**必须**使用 **task** 封装任何随机性（如 API 调用），确保工作流能正确恢复。
- **并行执行**：对于 I/O 密集型 task，**task** 实现并行执行，允许多个操作并发运行（如调用多个 API）。
- **可观测性**：将操作包装在 **task** 中，可以追踪工作流进度并使用 LangSmith 监控单个操作的执行。
- **可重试工作**：需要重试以处理失败或不一致时，**task** 提供了封装和管理重试逻辑的方式。

## 序列化

LangGraph 中序列化的两个关键方面：

1. `entrypoint` 的输入和输出必须是 JSON 可序列化的。
2. `task` 的输出必须是 JSON 可序列化的。

这些要求对于启用 checkpointing 和工作流恢复是必要的。使用 JavaScript 原语（对象、数组、字符串、数字、布尔值）确保输入和输出可序列化。

## 确定性

要使用 **human-in-the-loop** 等功能，任何随机性都应封装在 **task** 内部。这保证了当执行暂停（如 human-in-the-loop）后恢复时，会遵循相同的**步骤序列**，即使 **task** 结果是非确定性的。

LangGraph 通过在 **task** 和**子图**执行时持久化其结果来实现这一行为。设计良好的工作流确保恢复执行遵循**相同的步骤序列**，允许正确检索之前计算的结果而无需重新执行。

## 幂等性

幂等性确保多次运行相同操作产生相同结果，防止因步骤重新运行而导致重复 API 调用和冗余处理。始终将 API 调用放在 **task** 函数中进行 checkpointing，并将其设计为幂等的，以防重新执行。

## 函数式 API vs 图 API

| 方面 | 函数式 API | 图 API (StateGraph) |
|------|-----------|-------------------|
| **控制流** | 不需要考虑图结构，使用标准语言构造 | 需要显式定义图结构 |
| **状态管理** | 状态限定在函数内，不在函数间共享，无需显式状态管理 | 需要声明 State 并可能定义 reducer |
| **Checkpointing** | task 执行时结果保存到现有 checkpoint，不创建新 checkpoint | 每个超步后生成新 checkpoint |
| **可视化** | 不支持可视化（图在运行时动态生成） | 支持将工作流可视化为图 |

## 常见陷阱

### 处理副作用

将副作用（如写文件、发邮件）封装在 task 中，确保恢复工作流时不会多次执行：

```typescript
// 错误：副作用直接在工作流中，恢复时会再次执行
const myWorkflow = entrypoint(
  { checkpointer, name: "myWorkflow" },
  async (inputs) => {
    await fs.writeFile("output.txt", "副作用已执行"); // 恢复时会再次执行！
    const value = interrupt("question");
    return value;
  }
);

// 正确：副作用封装在 task 中
const writeToFile = task("writeToFile", async () => {
  await fs.writeFile("output.txt", "副作用已执行");
});

const myWorkflow = entrypoint(
  { checkpointer, name: "myWorkflow" },
  async (inputs) => {
    await writeToFile();
    const value = interrupt("question");
    return value;
  }
);
```

### 非确定性控制流

每次可能产生不同结果的操作（如获取当前时间或随机数）应封装在 task 中，确保恢复时返回相同结果：

- 在 task 中：获取随机数(5) → 中断 → 恢复 → (返回 5) → ...
- 不在 task 中：获取随机数(5) → 中断 → 恢复 → 获取新随机数(7) → ...

## 模式

### 并行执行

```typescript
const addOne = task("addOne", (number: number) => number + 1);

const graph = entrypoint(
  { checkpointer, name: "graph" },
  async (numbers: number[]) => {
    return await Promise.all(numbers.map(addOne));
  }
);
```

### 调用子图

函数式 API 和图 API 可以在同一应用中混用：

```typescript
const someWorkflow = entrypoint(
  { name: "someWorkflow" },
  async (someInput) => {
    const result1 = await someGraph.invoke(...);
    const result2 = await anotherGraph.invoke(...);
    return { result1, result2 };
  }
);
```

### 流式自定义数据

```typescript
const main = entrypoint(
  { checkpointer, name: "main" },
  async (inputs, config: LangGraphRunnableConfig) => {
    config.writer?.("hello"); // 向 `custom` stream 写入数据
    await addOne(inputs.number);
    config.writer?.("world");
    await addTwo(inputs.number);
    return 5;
  }
);
```

### 错误后恢复

```typescript
// 第一次调用会因 getInfo task 失败而抛出错误
try {
  await main.invoke({ anyInput: "foobar" }, config);
} catch (err) {
  // 处理失败
}

// 恢复执行时，不需要重新运行 slowTask，因为其结果已保存在 checkpoint 中
await main.invoke(null, config);
```
