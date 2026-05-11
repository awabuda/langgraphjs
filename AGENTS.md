# AGENTS

<skills_system priority="1">

## Available Skills

<!-- SKILLS_TABLE_START -->
<usage>
When users ask you to perform tasks, check if any of the available skills below can help complete the task more effectively. Skills provide specialized capabilities and domain knowledge.

How to use skills:
- Invoke: Bash("mtskills read <skill-name>")
- The skill content will load with detailed instructions on how to complete the task
- Base directory provided in output for resolving bundled resources (references/, scripts/, assets/)

Usage notes:
- Only use skills listed in <available_skills> below
- Do not invoke a skill that is already loaded in your context
- Each skill invocation is stateless
</usage>

<available_skills>

<skill>
<name>tech-cross-research</name>
<description>面向技术人员的多源交叉检索与验证 Skill。并行搜索 10 大专业技术数据源（GitHub/arXiv/SO/官方文档/HN/InfoQ/掘金/HuggingFace/大厂博客等），交叉验证信息准确性与权威性，输出带置信度评分的结构化搜索报告。触发词：深度搜索、技术调研、多源验证、交叉检索、源码分析报告、技术选型对比、置信度评分、tech research、cross validation。</description>
<location>project</location>
</skill>

<skill>
<name>source-code-learning</name>
<description>Explain unfamiliar repositories and modules in beginner-friendly Chinese with an evidence-driven reading loop, trace the most important startup/request/data flows, compare implementations, and extract reusable ideas from source code. Use when Codex needs to understand a codebase before editing, teach architecture to a beginner, recommend a reading order, or answer scoped source-code questions with concrete file-and-symbol evidence.</description>
<location>project</location>
</skill>

<skill>
<name>source-analysis-to-book</name>
<description>将复杂代码仓库转化为一本结构化技术解读书的完整工作流 Skill。适用场景：深度理解陌生仓库、把源码分析沉淀为文档/章节/书稿、多人或多 Agent 协作写作、长周期推进并保持状态连续性、写通俗版科普文章、重写章节去 AI 味、画论点树、Feynman+Kernighan 风格写作。触发词：分析仓库、写书、源码解读、架构分析、成书、章节规划、证据整理、通俗版、easy-chapters、去 AI 味、论点树、重写章节、Feynman 风格。</description>
<location>project</location>
</skill>

</available_skills>
<!-- SKILLS_TABLE_END -->

</skills_system>
