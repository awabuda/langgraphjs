# 项目状态

## 当前目标
分析 LangGraphJS 仓库，产出一本结构化技术解读书。
目标读者：熟悉 TypeScript/JavaScript，了解 AI Agent 基本概念，但未深入读过 LangGraph 源码的开发者。

## 当前阶段
**阶段 A 完成**：已读取核心源码，建立全局定位。
**阶段 B 完成**：架构笔记已写完。
**阶段 C 完成**：6 个核心章节已写完。

## 已完成
- [x] 工作区目录初始化
- [x] 核心源码读取（pregel/loop.ts, pregel/index.ts, algo.ts, channels/base.ts, graph/state.ts, interrupt.ts, errors.ts）
- [x] architecture-notes/system-overview.md
- [x] architecture-notes/runtime-structure.md
- [x] architecture-notes/execution-flow-guide.md
- [x] references/chapter-evidence-map.md
- [x] ch01-why-langgraph-exists.md
- [x] ch02-channel-is-the-state.md
- [x] ch03-pregel-loop-heartbeat.md
- [x] ch04-checkpoint-is-not-backup.md
- [x] ch05-interrupt-the-cost-of-pause.md
- [x] ch06-stategraph-from-declaration-to-execution.md
- [x] docs/book/README.md

## 可选后续工作
- [ ] 子图与命名空间（ch07）
- [ ] 通俗版文章（easy-chapters/）
- [ ] 博客模板部署

## 关键发现摘要
1. PregelLoop + PregelRunner 分离：状态机推进 vs 并发执行，是可测试性的基础
2. Channel 的 update() 方法是合并语义的定义，LastValue 的"多写报错"是设计约束不是 bug
3. interrupt() 通过 throw + scratchpad 重放实现暂停-恢复，副作用陷阱是节点会被重新执行
4. versions_seen 是 interrupt 检测和恢复调度的核心数据结构
5. StateGraph.compile() 是声明式 API 到 Pregel 实例的翻译层
