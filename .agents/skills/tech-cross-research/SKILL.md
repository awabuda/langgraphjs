---
name: tech-cross-research
description: "面向技术人员的多源交叉检索与验证 Skill。并行搜索 10 大专业技术数据源（GitHub/arXiv/SO/官方文档/HN/InfoQ/掘金/HuggingFace/大厂博客等），交叉验证信息准确性与权威性，输出带置信度评分的结构化搜索报告。触发词：深度搜索、技术调研、多源验证、交叉检索、源码分析报告、技术选型对比、置信度评分、tech research、cross validation。"

metadata:
  skillhub.creator: "huangkang10"
  skillhub.updater: "huangkang10"
  skillhub.version: "V2"
  skillhub.source: "FRIDAY Skillhub"
  skillhub.skill_id: "24430"
  skillhub.high_sensitive: "false"
---

# tech-cross-research — 多源交叉检索与验证

> 并行搜索多个专业技术数据源，交叉验证信息准确性，输出带置信度评分的结构化报告。适用于技术书刊、深度博客、架构设计文档等出版级内容创作。

## Description

```
面向技术人员的多源交叉检索与验证 Skill。并行搜索 10 大专业技术数据源（GitHub/arXiv/SO/官方文档/HN/InfoQ/掘金/HuggingFace/大厂博客等），交叉验证信息准确性与权威性，输出带置信度评分的结构化搜索报告。触发词：深度搜索、技术调研、多源验证、交叉检索、源码分析报告、技术选型对比、置信度评分、tech research、cross validation。
```

---

## 设计原则

1. **权威优先**：官方文档 > 学术论文 > 权威媒体 > 社区高票 > 个人博客
2. **源码为王**：涉及实现原理时，必须阅读源码，不依赖二手转述
3. **出版级严谨**：所有结论可溯源、可复现
4. **版本敏感**：所有技术信息标注适用版本

---

## 搜索模式

| 模式 | 触发信号 | 数据源 | 输出 |
|------|---------|--------|------|
| **快速检索** | 简单事实问题、被其他 Skill 调用 | 3-4 个 | 摘要 + 关键发现 + 引用 |
| **深度研究** | "调研"、涉及架构/源码/选型/原理 | 6-10 个 | 完整报告 + 验证矩阵 |

判断规则：
- 用户明确指定 → 遵从
- 简单事实（"XX 注解作用"）→ 快速
- 架构/源码/选型/原理 → 深度
- 被调用且未指定 → 快速

---

## 数据源体系（12 源 + 3 辅助参考）

### 🔒 内部数据源（美团内网）

| # | 数据源 | 访问方式 | 适用 |
|---|--------|---------|------|
| 1 | **学城 KM** | `oa-skills citadel searchContent` / `oa-skills citadel getMarkdown` | 内部技术方案、设计文档、最佳实践 |
| 2 | **美团技术博客** | `web_search site:tech.meituan.com` | 大规模工程实践、公开技术文章 |

#### 辅助参考（非搜索数据源）

| 工具 | 说明 | 局限 |
|------|------|------|
| ONES | `ones search` 查工作项中的技术讨论 | 项目管理搜索，非全文技术检索 |
| Code 仓库 | `git clone` 后本地 grep | 无代码搜索 API，需先知道仓库地址 |
| Friday Skill | 搜索已有 AI 工具能力 | 搜工具列表，非技术知识内容 |

### 🌐 外部数据源（公网）

| # | 数据源 | 访问方式 | 适用 |
|---|--------|---------|------|
| 3 | **Web 通用** | `web_search` | 官方文档、RFC、技术博客 |
| 4 | **GitHub** | `web_search site:github.com` + 源码阅读 | 源码、Issue、PR |
| 5 | **Stack Overflow** | `web_search site:stackoverflow.com` | 技术问答、最佳实践 |
| 6 | **官方文档站** | `web_search site:{docs-domain}` | 框架权威文档 |
| 7 | **Hacker News** | `web_search site:news.ycombinator.com` | 深度技术讨论 |
| 8 | **InfoQ** | `web_search site:infoq.com` / `infoq.cn` | 企业级架构实践 |

### 📚 学术/专业数据源

| # | 数据源 | 访问方式 | 适用 |
|---|--------|---------|------|
| 9 | **arXiv** | `web_search site:arxiv.org` | AI/大模型论文 |
| 10 | **Hugging Face** | `web_search site:huggingface.co` | 模型卡片、技术报告 |
| 11 | **掘金** | `web_search site:juejin.cn` | 中文深度技术文章 |
| 12 | **Papers With Code** | `web_search site:paperswithcode.com` | 论文+代码对照 |

### 数据源选择策略

根据问题类型自动选择数据源组合：

| 问题类型 | 首选（必查） | 辅助（按需） |
|---------|------------|-------------|
| 内部系统/业务 | 学城 + 美团博客 | — |
| 开源框架原理 | GitHub + 官方文档 + SO | arXiv, HN |
| AI/大模型 | arXiv + HuggingFace + GitHub | HN, 官方文档 |
| 技术选型对比 | 官方文档 + InfoQ + 美团博客 | SO, HN, 掘金 |
| 工程实践/踩坑 | 学城 + 掘金 + 美团博客 | SO, InfoQ |
| 性能优化 | 官方文档 + GitHub + 美团博客 | SO, 掘金 |

> 📎 完整数据源列表、补充源、查询模板：`references/data-sources.md`

---

## 执行流程（5 步）

### Step 1：查询分析

分析用户输入，确定：
- **核心技术主题**：提取关键技术实体
- **搜索模式**：快速 or 深度
- **话题类型**：源码分析 / Java / AI / Agent / 云原生 / 系统设计 / 性能优化
- **是否需要源码阅读**：涉及原理时强制标记
- **版本约束**：目标版本
- **时效要求**：实时(24h) / 近期(30d) / 不限
- **语言策略**：英文优先 / 中文优先 / 双语

### Step 2：并行搜索

根据话题类型选择数据源组合（参见 `references/data-sources.md` 话题矩阵），构造查询并行发起。

查询构造要点：
- 中英文双语查询
- 添加版本号限定
- 指定权威域名（`site:` 限定）

### Step 3：源码阅读（涉及原理时强制）

触发条件：涉及框架/库/工具的实现原理。

执行步骤：
1. 定位 GitHub 仓库
2. 按优先级阅读：README → 构建文件 → 入口类 → 核心接口 → 核心实现 → 测试 → CHANGELOG
3. 形成一手理解
4. 与文档/论文交叉验证

源码引用格式：
```
[仓库名]/[文件路径]#L起始行-结束行 (@tag 或 @commit)
```

> 📎 完整源码阅读规范：`references/cross-validation.md`

### Step 4：交叉验证

**6 条核心规则**：

1. 重要结论 ≥2 个独立来源，单源标注「待验证」
2. 来源层级：官方文档/源码 > 论文 > 权威媒体 > SO 高票 > 社区文章 > 个人博客
3. 博客与源码矛盾时，以源码为准
4. 信息必须适用于目标版本
5. 中英文交叉验证提升置信度（+15%）
6. 纯博客孤证降级处理

> 📎 完整验证算法和矛盾处理：`references/cross-validation.md`

### Step 5：输出

按模式输出对应格式。

> 📎 完整输出模板：`references/output-templates.md`

---

## 置信度评分速查

| 等级 | 分数 | 含义 | 可否引用 |
|------|------|------|---------|
| 权威确认 | 90-100% | 官方/源码 + 多源一致 | ✅ 直接引用 |
| 高可信 | 70-89% | 多源支持无矛盾 | ✅ 注明多源 |
| 中等可信 | 50-69% | 有支持但存在差异 | ⚠️ 需核实 |
| 低可信 | 30-49% | 仅博客来源 | ❌ 不建议 |
| 未验证 | 0-29% | 单源 | ❌ 不可引用 |

### 来源权重速查

```
1.0  官方文档/源码
0.95 学术论文
0.9  官方博客/Release Notes
0.85 权威媒体(InfoQ等)
0.8  大厂博客
0.75 SO 高票(≥50)
0.65 HN 高赞
0.6  专业社区文章
0.4  个人博客
0.1  未知来源
```

> 📎 完整计算公式和示例：`references/confidence-scoring.md`

---

## 被其他 Skill 调用

### 调用参数

| 参数 | 必选 | 说明 | 默认 |
|------|------|------|------|
| `query` | 是 | 搜索查询 | - |
| `mode` | 否 | `quick` / `deep` | `quick` |
| `sources` | 否 | 数据源子集 | 自动选择 |
| `freshness` | 否 | `realtime`/`recent`/`any` | `any` |
| `language` | 否 | `zh`/`en`/`both` | `both` |
| `version` | 否 | 目标软件版本 | - |
| `topic` | 否 | 话题类型 | 自动检测 |
| `read_source` | 否 | 强制读源码 | `auto` |

### 调用示例

```
使用 tech-cross-research skill 搜索：
- query: "LangChain ReAct Agent 实现原理"
- mode: deep
- sources: ["github", "arxiv", "official-docs"]
- version: "LangChain 0.2.x"
- topic: "agent"
- read_source: true
```

---

## 容错与降级

| 场景 | 降级策略 |
|------|---------|
| GitHub 超时 | 标注「源码未读取」，置信度 -20% |
| arXiv 无结果 | 扩展到 Semantic Scholar |
| 官方文档不可访问 | 使用 Web 缓存或 GitHub 文档源码 |
| 某源超时 | 跳过，标注「[来源] 未响应」 |
| 搜索为空 | 调整关键词重试一次 |
| 仅旧版本信息 | 显著标注版本差异 |
| 源码过于复杂 | 聚焦核心入口，标注「部分分析」 |

---

## 出版级质量门禁

输出前必须检查：

- [ ] 所有结论标注适用版本
- [ ] 涉及原理时有源码引证（文件路径+行号）
- [ ] 核心观点 ≥2 个独立来源
- [ ] 引用含可访问 URL
- [ ] 矛盾信息已说明并给出判断
- [ ] 不同版本信息未混淆
- [ ] 术语一致准确
- [ ] 已知坑点已标注

---

## 文件结构

```
tech-cross-research/
├── SKILL.md                         # 本文件
└── references/
    ├── data-sources.md              # 数据源详细说明 + 查询模板
    ├── confidence-scoring.md        # 置信度评分体系 + 计算公式
    ├── cross-validation.md          # 交叉验证算法 + 源码阅读规范
    └── output-templates.md          # 快速/深度输出模板
```
