# LangGraph Platform 计划

## 概述

LangGraph Platform 是将 Agent 应用部署到生产环境的商业解决方案，提供三种不同的计划：

- **Developer（开发者版）**：所有 [LangSmith](https://smith.langchain.com/) 用户均可访问。创建 LangSmith 账户即可注册。可访问[自托管 Lite](./deployment_options.md#自托管-lite) 部署选项。
- **Plus（Plus 版）**：所有拥有 Plus 账户的 LangSmith 用户可访问。将 LangSmith 账户升级到 Plus 计划类型即可注册。可访问[云 SaaS](./deployment_options.md#云-saas) 部署选项。
- **Enterprise（企业版）**：独立于 LangSmith 计划。通过[联系销售团队](https://www.langchain.com/contact-sales)注册。可访问所有部署选项：云 SaaS、自带云和自托管企业版。

## 计划详情

|  | Developer | Plus | Enterprise |
|--|-----------|------|------------|
| 部署选项 | 自托管 Lite | 云 SaaS | 自托管企业版、云 SaaS、自带云 |
| 使用费用 | 免费，每年限 100 万个节点执行 | Beta 期间免费，之后按节点执行计费 | 定制 |
| 检索和更新 state 及对话历史的 API | ✅ | ✅ | ✅ |
| 检索和更新长期内存的 API | ✅ | ✅ | ✅ |
| 水平可扩展的任务队列和服务器 | ✅ | ✅ | ✅ |
| 实时流式输出和中间步骤 | ✅ | ✅ | ✅ |
| Assistants API | ✅ | ✅ | ✅ |
| 定时任务（Cron 调度） | -- | ✅ | ✅ |
| LangGraph Studio 原型设计 | ✅ | ✅ | ✅ |
| 认证和授权 | -- | 即将推出 | 即将推出 |
| 智能缓存（减少 LLM API 流量） | -- | 即将推出 | 即将推出 |
