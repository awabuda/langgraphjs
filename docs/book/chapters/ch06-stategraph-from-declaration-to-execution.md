# 第六章：StateGraph 是语法糖，compile() 之后才是真正的执行引擎

> ① 核心结论：`StateGraph` 是面向用户的声明式 API，`compile()` 把它翻译成 `Pregel` 实例，两者之间有一层不可见的转换。
> ② 关键机制：每个 `addNode()` 被包装成 `PregelNode`，每个 `addEdge()`/`addConditionalEdges()` 被编译成 `ChannelWrite`，状态字段的 reducer 被翻译成对应的 Channel 类型。
> ③ 边界：StateGraph 的类型系统在编译时检查，运行时不做类型校验。类型错误会在 TypeScript 编译阶段被捕获，但 JavaScript 用户看不到这层保护。
> ④ 可迁移原则：声明式 API 和执行引擎分离，让用户不需要理解执行细节，同时保留了底层灵活性。

---

## StateGraph 做了什么，compile() 做了什么

用户写的代码：

```typescript
const graph = new StateGraph(StateAnnotation)
  .addNode("agent", agentNode)
  .addNode("tools", toolNode)
  .addEdge("agent", "tools")
  .addConditionalEdges("tools", shouldContinue, {
    continue: "agent",
    end: END,
  })
  .compile({ checkpointer: new MemorySaver() });
```

`StateGraph` 只是在收集声明：节点列表、边列表、条件边列表。所有信息存储在 `Graph` 类（`graph/graph.ts`）的内部数据结构中，不做任何执行。

`compile()` 才是真正的翻译工作：
1. 验证图结构（没有孤立节点、没有无效的边）
2. 把每个节点函数包装成 `PregelNode`（添加 channel 订阅和写入配置）
3. 把边翻译成 `ChannelWrite`（把节点输出路由到目标 channel）
4. 把 `Annotation.Root` 翻译成 Channel 实例集合
5. 创建并返回 `CompiledGraph`（extends `Pregel`）

---

## Annotation 是 Channel 类型的选择器

`graph/annotation.ts`（inference：通过 `graph/state.ts#L66-L69` 的导入推断）

```typescript
const StateAnnotation = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (state, update) => state.concat(update),
    default: () => [],
  }),
  status: Annotation<string>({
    default: () => "pending",
  }),
});
```

这段代码实际上是在声明：
- `messages` 字段 → `BinOp` Channel（有 reducer）
- `status` 字段 → `LastValue` Channel（无 reducer）

`compile()` 读取这些声明，创建对应的 Channel 实例，放入 `Pregel.channels`。

---

## addNode 的包装过程

`graph/state.ts#StateGraph.addNode()`（inference：通过 `graph/graph.ts#addNode` 和 `pregel/read.ts#PregelNode` 推断）

用户传入的节点函数被包装成 `PregelNode`：

```typescript
new PregelNode({
  channels: { /* 订阅的 channels */ },
  triggers: [/* 触发 channels */],
  bound: _coerceToRunnable(nodeFunc),
  writers: [/* ChannelWrite 实例 */],
})
```

`triggers` 决定这个节点在哪些 channel 更新时被触发。
`writers` 是节点执行后自动调用的 `ChannelWrite`，把节点的输出写入对应 channel。

用户不需要手动写 `ChannelWrite`，StateGraph 在 `compile()` 时自动生成。

---

## addEdge 和 addConditionalEdges 的翻译

`addEdge("agent", "tools")` 被翻译为：在 `agent` 节点的 `writers` 里添加一个 `ChannelWrite`，把节点输出写入 `tools` 节点的触发 channel。

`addConditionalEdges("tools", shouldContinue, { continue: "agent", end: END })` 更复杂：
- `shouldContinue` 函数被包装成一个特殊的 `ChannelWrite`
- 它读取当前状态，调用 `shouldContinue`，根据返回值决定写入哪个 channel

这个翻译过程让"图的结构"（边）和"图的执行"（channel 写入）统一在同一套机制下。

---

## 两种 API 风格的对比

LangGraph 提供了两种构建图的方式：

**StateGraph（声明式）：**
```typescript
const graph = new StateGraph(StateAnnotation)
  .addNode("agent", agentNode)
  .compile();
```
适合：结构固定、边在编译时已知的工作流。

**函数式 API（`entrypoint` + `task`）：**
```typescript
const workflow = entrypoint({ checkpointer }, async (input) => {
  const result = await task("step1", processInput)(input);
  if (result.needsApproval) {
    const approval = interrupt("请审批");
    // ...
  }
  return result;
});
```
适合：动态结构、需要在运行时决定执行路径的工作流。

两种方式都返回 `Pregel` 实例，底层执行引擎完全相同。

---

## compile() 时的图验证

`pregel/validate.ts#validateGraph()`（`pregel/index.ts#L607-L624`）

验证内容：
- 所有 `interruptBefore`/`interruptAfter` 中的节点名存在于图中
- `inputChannels` 和 `outputChannels` 中的 channel 存在于图中
- `streamChannels` 中的 channel 存在于图中

验证不通过时抛出 `GraphValueError`，而不是在运行时才发现问题。

这是"fail fast"原则的体现：在构建阶段就发现配置错误，而不是在执行时才报错。

---

**本章不覆盖：** Zod schema 作为 StateGraph 输入的支持（`graph/zod/`）、`CompiledGraph.getGraph()` 的可视化功能。这些是用户体验层面的功能，不影响执行语义。
