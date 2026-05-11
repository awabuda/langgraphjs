# 章节证据映射

| 章节 | 主题 | 状态 | 主要证据文件 |
|------|------|------|------------|
| ch01 | 系统全局定位：LangGraph 是什么以及为什么存在 | 待写 | - |
| ch02 | Channel 机制：状态的通信协议 | 待写 | channels/base.ts, channels/last_value.ts, channels/topic.ts |
| ch03 | PregelLoop：执行引擎的心跳 | 待写 | pregel/loop.ts, pregel/algo.ts |
| ch04 | Checkpoint：持久化不只是存档 | 待写 | checkpoint/src/base.ts, pregel/loop.ts#_putCheckpoint |
| ch05 | Interrupt 机制：暂停的代价 | 待写 | pregel/loop.ts#finishAndHandleError, errors.ts |
| ch06 | StateGraph：从声明到执行 | 待写 | graph/state.ts, graph/graph.ts |
| ch07 | 子图与命名空间：嵌套的隔离性 | 待写 | pregel/index.ts#getSubgraphs, constants.ts#CHECKPOINT_NAMESPACE |
