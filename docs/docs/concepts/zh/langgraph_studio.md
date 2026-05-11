# LangGraph Studio

LangGraph Studio 提供了一种开发 LLM 应用的新方式，它是一个专门的 Agent IDE，支持复杂 Agent 应用的可视化、交互和调试。

通过可视化图和编辑 state 的能力，你可以更好地理解 Agent 工作流并更快地迭代。LangGraph Studio 与 LangSmith 集成，允许你与团队成员协作调试故障模式。

## 功能

LangGraph Studio 的主要功能：

- 可视化你的图
- 通过 UI 运行图来测试
- 通过[修改 state 并重新运行](human_in_the_loop.md)来调试 Agent
- 创建和管理 [assistants](assistants.md)
- 查看和管理[线程](persistence.md#threads)
- 查看和管理[长期内存](memory.md)
- 将节点输入/输出添加到 [LangSmith](https://smith.langchain.com/) 数据集用于测试

## 类型

### 桌面应用

LangGraph Studio 作为 MacOS 用户的[桌面应用](https://studio.langchain.com/)提供。

在 Beta 期间，LangGraph Studio 对所有计划层级的 [LangSmith](https://smith.langchain.com/) 用户免费。

### 云端 Studio

如果你已在 LangGraph Platform（云端）部署了 LangGraph 应用，可以作为其中一部分访问 Studio。

## 常见问题

### 为什么我的项目启动失败？

**Docker 问题（仅桌面版）**：LangGraph Studio（桌面版）需要 Docker Desktop 4.24 或更高版本，以及 docker-compose 2.22.0 或更高版本。

**配置或环境问题**：配置文件定义不正确，或缺少必要的环境变量。

### interrupt 是如何工作的？

当你选择 `Interrupts` 下拉菜单并选择一个节点时，图会在该节点运行之前和之后（除非节点直接到 `END`）暂停执行。这意味着你可以在节点运行前和运行后编辑 state。如果节点是图中的最后一个节点，则无法编辑节点运行后的 state。

### 如何重新加载应用？（仅桌面版）

如果想重新加载应用，不要使用 Command+R。请关闭并重新打开应用以进行完整刷新。
