# LangGraphJS 源码解读

## 这本书是什么

这是一份对 LangGraphJS 源码的深度解读，目标读者是熟悉 TypeScript/JavaScript、了解 AI Agent 基本概念，但未深入读过 LangGraph 源码的开发者。

每章回答一个具体的工程问题，不是功能说明书，而是"为什么这样设计，不这样设计会怎样"。

## 章节目录

| 章节 | 核心问题 | 关键文件 |
|------|---------|---------|
| [第一章：LangGraph 解决的不是 AI 问题，是工程问题](chapters/ch01-why-langgraph-exists.md) | 为什么需要 LangGraph，它解决了什么问题 | `pregel/index.ts`, `interrupt.ts` |
| [第二章：Channel 是状态的通信协议，不是存储容器](chapters/ch02-channel-is-the-state.md) | 多节点并发写同一个 key 时会发生什么 | `channels/last_value.ts`, `channels/topic.ts` |
| [第三章：PregelLoop 是执行引擎的心跳，不是调度器](chapters/ch03-pregel-loop-heartbeat.md) | 执行引擎如何推进状态机 | `pregel/loop.ts`, `pregel/runner.ts` |
| [第四章：Checkpoint 不是备份，是执行的坐标系](chapters/ch04-checkpoint-is-not-backup.md) | Checkpoint 如何支持 time-travel 和断点恢复 | `checkpoint/src/base.ts`, `pregel/loop.ts` |
| [第五章：interrupt() 的暂停代价：一次异常传播，两次节点执行](chapters/ch05-interrupt-the-cost-of-pause.md) | interrupt 机制如何工作，副作用陷阱在哪里 | `interrupt.ts`, `pregel/loop.ts` |
| [第六章：StateGraph 是语法糖，compile() 之后才是真正的执行引擎](chapters/ch06-stategraph-from-declaration-to-execution.md) | StateGraph 如何被翻译成 Pregel 实例 | `graph/state.ts`, `pregel/read.ts` |

## 阅读建议

- 第一章建立全局认知，建议先读
- 第二、三章是执行引擎的核心，建议连续阅读
- 第四、五章是持久化和中断机制，可以独立阅读
- 第六章是用户 API 层，可以在理解底层后再读

## 源码版本

基于 LangGraphJS 仓库 `feature/study` 分支（2026-04-24）。
主要包：`@langchain/langgraph-core`（`libs/langgraph-core/`）。
