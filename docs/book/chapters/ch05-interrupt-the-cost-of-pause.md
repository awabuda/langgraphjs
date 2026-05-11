# 第五章：interrupt() 的暂停代价：一次异常传播，两次节点执行

> ① 核心结论：`interrupt()` 通过抛出异常来暂停执行，恢复时节点会**从头开始重新执行**，直到再次遇到 `interrupt()` 调用。
> ② 关键机制：`scratchpad.resume` 数组记录了历史 resume 值，重新执行时按索引顺序返回，让节点"感觉"没有被重启过。
> ③ 边界：节点内有副作用（如发送邮件）时，重新执行会导致副作用被执行两次。这是 interrupt 机制的最大陷阱。
> ④ 可迁移原则：任何"暂停-恢复"机制都需要解决"恢复时如何跳过已完成的工作"，LangGraph 的方案是"重放 + 索引"，而不是"从暂停点继续"。

---

## interrupt() 不是 yield，是 throw

理解 interrupt 的关键是：它不像 JavaScript 的 `yield`（暂停后从暂停点继续），而是 `throw`（抛出异常，调用栈展开，下次调用从函数入口重新开始）。

`interrupt.ts#L63-L113`

```typescript
export function interrupt<I, R>(value: I): R {
  const scratchpad = conf[CONFIG_KEY_SCRATCHPAD];
  scratchpad.interruptCounter += 1;
  const idx = scratchpad.interruptCounter;

  // 如果有历史 resume 值，直接返回（重放模式）
  if (scratchpad.resume.length > 0 && idx < scratchpad.resume.length) {
    return scratchpad.resume[idx] as R;
  }

  // 如果有当前 resume 值（用户刚提供的），消费并返回
  if (scratchpad.nullResume !== undefined) {
    const v = scratchpad.consumeNullResume();
    scratchpad.resume.push(v);
    return v as R;
  }

  // 没有 resume 值，抛出中断异常
  throw new GraphInterrupt([{ id, value }]);
}
```

`scratchpad` 是每次节点执行的临时状态，存储在 `config.configurable` 中，不持久化。

---

## 两次执行的完整流程

假设一个节点调用了两次 `interrupt()`：

```typescript
async function reviewNode() {
  const approval1 = interrupt("请审批步骤一");  // 第一次中断
  const approval2 = interrupt("请审批步骤二");  // 第二次中断
  return { result: `${approval1} + ${approval2}` };
}
```

**第一次执行（第一个 interrupt）：**
1. `interrupt("请审批步骤一")` 被调用
2. `scratchpad.resume = []`，`idx = 1`，没有 resume 值
3. 抛出 `GraphInterrupt([{ value: "请审批步骤一" }])`
4. 异常向上冒泡，`loop.finishAndHandleError()` 捕获
5. `_suppressInterrupt()` 返回 true（顶层图），抑制异常
6. 用户看到 stream 中有 `{ [INTERRUPT]: [{ value: "请审批步骤一" }] }`

**第一次恢复（提供 approval1）：**
1. 用户调用 `graph.stream(new Command({ resume: "同意" }))`
2. `loop._first()` 处理 Command，把 `"同意"` 写入 `scratchpad.nullResume`
3. 节点**从头开始重新执行**
4. `interrupt("请审批步骤一")` 再次被调用
5. `idx = 1`，`scratchpad.nullResume = "同意"`，`scratchpad.resume.length === 1`
6. 消费 nullResume，`scratchpad.resume = ["同意"]`，返回 `"同意"`
7. `approval1 = "同意"`，继续执行
8. `interrupt("请审批步骤二")` 被调用
9. `idx = 2`，`scratchpad.resume.length === 1`，没有 resume 值
10. 抛出 `GraphInterrupt([{ value: "请审批步骤二" }])`

**第二次恢复（提供 approval2）：**
1. 用户调用 `graph.stream(new Command({ resume: "批准" }))`
2. 节点再次从头开始执行
3. `interrupt("请审批步骤一")`：`idx = 1`，`scratchpad.resume[1] = "同意"`，直接返回（重放）
4. `interrupt("请审批步骤二")`：`idx = 2`，`scratchpad.nullResume = "批准"`，消费并返回
5. `approval2 = "批准"`，节点正常完成

---

## 副作用的陷阱

节点每次恢复都从头执行，这意味着：

```typescript
async function dangerousNode() {
  await sendEmail("执行开始通知");  // ← 每次恢复都会重新执行！
  const approval = interrupt("请审批");
  await sendEmail("审批完成通知");
  return { approved: approval };
}
```

"执行开始通知"这封邮件会在每次恢复时重新发送。

正确的做法是把副作用放在 interrupt 之后：

```typescript
async function safeNode() {
  const approval = interrupt("请审批");
  await sendEmail("审批完成通知");  // ← 只在审批后执行一次
  return { approved: approval };
}
```

或者用幂等性保护副作用（检查是否已发送）。

---

## interruptBefore/interruptAfter 是另一种中断机制

`interrupt()` 是节点内部主动中断，`interruptBefore`/`interruptAfter` 是外部配置的中断。

`shouldInterrupt()` 的判断逻辑（`algo.ts#L124-L159`）：

```typescript
// 检查 channel 是否有新更新（相对于上次 INTERRUPT 看到的版本）
const anyChannelUpdated = ...;
// 检查当前任务是否在中断节点列表中
const anyTriggeredNodeInInterruptNodes = tasks.some(
  task => interruptNodes === "*" ? !isHidden(task) : interruptNodes.includes(task.name)
);
return anyChannelUpdated && anyTriggeredNodeInInterruptNodes;
```

这种中断不重新执行节点，而是在节点执行前/后暂停，等待用户调用 `updateState()` 修改状态后再继续。

两种中断的区别：
- `interrupt()`：节点内部暂停，恢复时节点重新执行，通过 scratchpad 重放历史 resume 值
- `interruptBefore/After`：执行引擎层面暂停，节点不重新执行，用户通过 `updateState()` 修改状态

---

## _suppressInterrupt 的子图传播规则

`loop.ts#L1014-L1016`

```typescript
protected _suppressInterrupt(e?: Error): boolean {
  return isGraphInterrupt(e) && !this.isNested;
}
```

顶层图的 `isNested = false`，所以 `GraphInterrupt` 被抑制（不抛出给用户，而是作为正常的 stream 事件）。

子图的 `isNested = true`，所以 `GraphInterrupt` 继续向上冒泡，直到顶层图处理。

这意味着：子图内的 `interrupt()` 调用，最终会被顶层图的 `finishAndHandleError()` 处理，用户在顶层 stream 中看到中断事件。

---

**本章不覆盖：** `Command(goto=...)` 的路由语义、`interruptBefore` 和 `updateState()` 的组合用法。这些在 human-in-the-loop 模式章节展开。
