# 数据源详细说明

## 数据源全览（12 源，3 类 + 辅助参考）

### 🔒 A 类：内部数据源（美团内网）

| # | 数据源 | 访问方式 | 语言 | 适用场景 | 权重 |
|---|--------|---------|------|---------|------|
| 1 | **学城 KM** | `oa-skills citadel searchContent --keyword "XX"` / `getMarkdown --contentId` | 中 | 内部方案设计、技术调研、踩坑记录 | 0.85 |
| 2 | **美团技术博客** | `web_search site:tech.meituan.com` | 中 | 大规模工程实践（公开，可外链引用） | 0.8 |

#### 辅助参考（非搜索数据源，按需使用）

| 工具 | 访问方式 | 说明 | 局限 |
|------|---------|------|------|
| ONES | `ones search --keyword` | 查工作项中的技术讨论/决策背景 | 项目管理搜索，非全文技术检索 |
| Code 仓库 | `git clone` + 本地 grep | 定位到仓库后阅读内部源码 | 无代码搜索 API，需先知道仓库地址 |
| Friday Skill | `friday-skill-cli search` | 搜索已有 AI 工具能力，避免重复造轮子 | 搜工具列表，非技术知识内容 |

### 🌐 B 类：外部数据源（公网）

| # | 数据源 | 访问方式 | 语言 | 适用场景 | 权重 |
|---|--------|---------|------|---------|------|
| 3 | **Web（通用搜索）** | `web_search` | 中/英 | 官方文档、技术博客、RFC | 0.7 |
| 4 | **GitHub** | `web_search site:github.com` + 源码阅读 | 英 | 源码、Issue、PR、Release | 1.0 |
| 5 | **Stack Overflow** | `web_search site:stackoverflow.com` | 英 | 技术问答、最佳实践 | 0.75 |
| 6 | **官方文档站** | `web_search site:{docs-domain}` | 英 | 框架/语言权威文档 | 1.0 |
| 7 | **Hacker News** | `web_search site:news.ycombinator.com` | 英 | 技术深度讨论、架构辩论 | 0.65 |
| 8 | **InfoQ** | `web_search site:infoq.com` / `infoq.cn` | 中/英 | 企业级架构实践 | 0.85 |

### 📚 C 类：学术/专业数据源

| # | 数据源 | 访问方式 | 语言 | 适用场景 | 权重 |
|---|--------|---------|------|---------|------|
| 9 | **arXiv** | `web_search site:arxiv.org` | 英 | AI/大模型论文、前沿研究 | 0.95 |
| 10 | **Hugging Face** | `web_search site:huggingface.co` | 英 | 模型卡片、技术报告 | 0.85 |
| 11 | **掘金** | `web_search site:juejin.cn` | 中 | 中文深度技术文章 | 0.6 |
| 12 | **Papers With Code** | `web_search site:paperswithcode.com` | 英 | 论文+代码对照、SOTA 排名 | 0.9 |

## 补充数据源（按需启用）

| 场景 | 来源 | 访问方式 |
|------|------|---------|
| Java 规范/JVM/JEP | OpenJDK | `site:openjdk.org` |
| Spring 生态 | Spring 官方 | `site:spring.io` |
| 云原生/K8s | CNCF | `site:kubernetes.io` |
| 分布式系统 | Martin Fowler | `site:martinfowler.com` |
| LLM API | OpenAI/Anthropic | `site:platform.openai.com` / `site:docs.anthropic.com` |
| Agent 框架 | LangChain/LlamaIndex | `site:docs.langchain.com` / `site:docs.llamaindex.ai` |

## MCP 工具（可选增强）

| 工具 | 说明 |
|------|------|
| `github-mcp` | 直接访问 GitHub API，速度更快 |
| `arxiv-mcp` | 直接检索 arXiv 论文元数据 |

> 本 Skill 不强依赖外部 MCP，全部通过 `web_search` + site 限定 + 内部 CLI 工具实现。

---

## 话题搜索策略矩阵

| 话题类型 | 内部数据源 | 外部优先数据源 | 外部辅助数据源 | 查询语言 |
|---------|-----------|--------------|--------------|---------|
| **内部系统/业务** | 🔒学城 | 美团博客 | — | 中文 |
| **开源框架原理** | 🔒学城(踩坑) | GitHub+官方文档+SO | HN, InfoQ | 英文优先 |
| **Java 后端** | 🔒学城 | 官方文档+GitHub+SO | InfoQ, 掘金 | 双语 |
| **AI/大模型** | 🔒学城(调研) | arXiv+HuggingFace+GitHub | HN, PWC | 英文优先 |
| **Agent 工程** | 🔒学城 | GitHub+arXiv+官方文档 | HN, InfoQ | 英文优先 |
| **云原生** | 🔒学城 | 官方文档+GitHub | 美团博客, HN | 英文优先 |
| **性能优化** | 🔒学城 | 官方文档+GitHub+美团博客 | SO, 掘金 | 双语 |
| **系统设计** | 🔒学城 | 美团博客+HN+InfoQ | SO, arXiv | 双语 |
| **技术选型对比** | 🔒学城 | 官方文档+InfoQ+GitHub | HN, 掘金 | 双语 |
| **工程踩坑/最佳实践** | 🔒学城 | 掘金+美团博客+SO | InfoQ | 中文优先 |

> 🔒 = 内部数据源，需美团内网环境。非内网环境自动降级到外部数据源。
> 辅助参考工具（ONES/Code/Friday）不作为搜索数据源，仅在已知具体项目/仓库时按需使用。

---

## 查询模板

### 内部数据源查询

```bash
# 学城搜索（注意是 searchContent，不是 search）
oa-skills citadel searchContent --keyword "[技术关键词]" --limit 10

# 学城读取文档内容
oa-skills citadel getMarkdown --contentId [ID]

# ONES 搜索工作项（需 ones CLI）
ones search --keyword "[技术关键词]" --type requirement,task

# Code 搜索仓库（需 code-cli）
code-cli search --keyword "[关键词]"

# Web 搜索（catclaw，零认证，site: 限定数据源）
python3 /app/skills/catclaw-search/scripts/catclaw_search.py search "site:github.com [关键词]" -s google-search -n 5

# Friday Skill 搜索
oa-skills friday-skill search --keyword "[能力关键词]"
```

### 内部数据源使用注意
- 学城搜索结果需阅读全文确认相关性（标题可能不精确）
- ONES 工作项中的技术讨论常在评论区，需 `ones get --id [ID]` 查看详情
- Code 仓库需先 clone 再阅读源码，引用格式与 GitHub 相同
- 内部数据源搜索到的信息**不可外发**，仅在报告中引用标题和结论

### 源码分析

```
- "[项目名] github" → 定位仓库
- "[项目名] architecture design document"
- "[项目名] source code analysis/internals"
- "[项目名] site:news.ycombinator.com"
- "[项目名] 源码分析 site:juejin.cn"
```

### Java 后端

```
- "Java [特性名] JLS/JEP site:openjdk.org"
- "[类名/方法名] Java [版本] site:docs.oracle.com"
- "[技术名] internals site:stackoverflow.com"
- "[技术名] best practices site:infoq.com"
```

### AI / 大模型

```
- "[模型名] arxiv [年份]"
- "[模型名] technical report / model card site:huggingface.co"
- "[模型名] benchmark evaluation [年份]"
```

### Agent 工程

```
- LangGraph/AutoGen/CrewAI → GitHub 源码
- "LLM agent survey arxiv"
- "[框架名] vs [框架名] [年份]"
- "[框架名] site:news.ycombinator.com"
```

### 系统设计

```
- "[模式名] design pattern implementation"
- "[系统类型] system design architecture"
- "[技术名] site:martinfowler.com"
```
