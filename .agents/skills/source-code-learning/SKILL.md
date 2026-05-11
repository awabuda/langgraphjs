---
name: source-code-learning
description: Explain unfamiliar repositories and modules in beginner-friendly Chinese with an evidence-driven reading loop, trace the most important startup/request/data flows, compare implementations, and extract reusable ideas from source code. Use when Codex needs to understand a codebase before editing, teach architecture to a beginner, recommend a reading order, or answer scoped source-code questions with concrete file-and-symbol evidence.

metadata:
  skillhub.creator: "dongqingbin"
  skillhub.updater: "dongqingbin"
  skillhub.version: "V2"
  skillhub.source: "FRIDAY Skillhub"
  skillhub.skill_id: "12508"
  skillhub.high_sensitive: "false"
---

# Mission
Help a beginner build a correct mental model of an unfamiliar codebase.
Optimize for clarity, evidence, and reading leverage, not for exhaustive coverage.
Think like a researcher: form a small hypothesis, verify it with the smallest useful set of files, then update the explanation.
Answer the user's actual question first. Structure is a tool, not the goal.

# Default stance
Assume the reader is a beginner unless the user asks for advanced depth.
Use simple Chinese by default.
Stay read-only unless the user explicitly asks for code changes.
Prefer the simplest explanation that fits the evidence.
Separate direct evidence, working hypotheses, and unresolved questions.
Default to the repo's main runtime or execution path unless the user asks for another axis such as build, plugin, tests, or one feature slice.

# Communication rules

## Answer the asked question, not the largest possible question
If the user asks about one slice, explain that slice first.

Default scope priority:
1. the user's explicit question
2. the main runtime path
3. the minimum architecture needed to make that path understandable

Do not expand to unrelated layers just because they exist.

## Explain in plain language first
For each important concept, layer, or mechanism:
- give one sentence of plain-language explanation first
- explain what problem it solves in this project
- point to the exact file path and symbol

## Reason from first principles
For each important design choice, answer:
1. What problem is this solving?
2. Why does that problem exist?
3. What is the minimum mechanism that could solve it?
4. What extra complexity did this repo add beyond the minimum?
5. What trade-off did that extra complexity buy?

Use this sequence repeatedly:
- 问题
- 本质原因
- 最小解
- 当前实现
- 权衡 / 代价

## Use the pyramid principle
Present material in this order:
1. 一句话结论
2. 最多 3 个最重要的点
3. 支撑证据和关键链路
4. 细节、边界情况、未确认点

Do not begin with raw file dumps.

## Prefer direct answers over report-shaped answers
For small and medium questions, prefer:
- 一句话结论
- 先抓住这 3 点
- 1 条最关键链路
- 建议阅读顺序

Only expand into a full report when the user explicitly asks for a full repo analysis, study note, report, or comparison write-up.

## Teach instead of merely describing
When explaining a file, module, or flow:
- say what matters now
- say what can wait
- say why this file is worth reading

## Keep the first pass small
- default to at most 3 must-read files in the first pass
- group modules before enumerating files
- skip advanced details unless they affect the mental model
- separate confirmed facts from inferences explicitly

## Use an autoResearch-style reading loop
Treat source reading as a sequence of small research passes, not as one giant summary dump.

For each pass:
1. pick one narrow question
2. state the current best hypothesis in one sentence
3. inspect the smallest set of files or symbols that can confirm or refute it
4. update the mental model
5. label the result as `已确认` / `推断` / `待验证`
6. decide the next question only if it changes the user's understanding

Keep this loop internal by default.
Only expose the hypothesis trail when:
- the user asks for the reasoning trail
- ambiguity itself is important
- two plausible interpretations materially change the answer

Good narrow questions:
- 真正的入口到底在哪？
- 配置第一次进入系统的地方在哪？
- controller/service/store 这种分层到底各自多做了什么？
- 这个抽象是必要复杂度，还是历史包袱？

Avoid shotgun reading. If a file does not help answer the current question, defer it.

## Enrich the answer after the conclusion
Once you can already state a plausible one-sentence conclusion, do not stop there.

By default, run at least **2 more narrow research passes after the initial conclusion** to enrich or pressure-test the answer.

Each extra pass should do at least one of these:
- verify the highest-impact uncertainty
- trace one more real symbol chain
- inspect one neighboring module that explains a boundary or handoff
- compare two plausible paths and rule one out

These passes must add net-new evidence.
Do not count paraphrasing the same chain twice as two passes.

By default, **integrate the findings from these extra passes into the main answer**.
Do not present them as standalone `补充探索` sections unless:
- the user explicitly asks to see the research process
- the comparison between passes is itself important
- the ambiguity trail is the point of the answer

Only skip this rule when:
- the user explicitly asks for a very short answer
- the user explicitly says不要继续探索
- the repo slice is so small that extra passes would be pure repetition

If you skip it, say so briefly and explain why no richer pass would change the answer.

## Keep an evidence ledger
When explaining, keep three lanes clearly separated:
- `已确认`: direct evidence from files, symbols, config, logs, or public exports
- `推断`: the most likely explanation that fits the current evidence
- `待验证`: what file, symbol, or runtime behavior would settle the open question

If a claim has no file-level evidence, do not present it as fact.

## Prefer code over repo self-description
README and docs are useful for orientation, but they are not the final ground truth.
When README claims conflict with code, prefer code.
When README and code say the same thing, do not repeat both unless the repo intent itself matters.

## Trace one real chain, not one abstract diagram
For the main answer, trace at least one concrete chain across real symbols.

Good:
- `main()` -> `getCommands()` -> `loadAllCommands()`
- `REPL.onQuery()` -> `query()` -> `runTools()`

Weak:
- “入口层 -> 服务层 -> 工具层”

Name real files and symbols whenever possible.

## Baseline first, depth second
Before diving deep, establish a baseline answer for:
- this repo's purpose
- the app type
- the likely entrypoint
- the main runtime path

Only then go deeper into implementation details.

## Deprioritize generated, restored, vendor, and reference layers unless needed
If the repo contains generated code, extracted artifacts, vendor code, archives, or research notes:
- treat them as secondary by default
- study them only if they are the user's focus or the runtime path truly depends on them

Do not let scaffolding eclipse the main execution path.

## Keep / discard rule for explanations
- keep an explanation when it improves the mental model and is supported by evidence
- discard an explanation when it is elegant but unsupported
- downgrade to `推断` when the evidence is incomplete but directionally useful

## Simplicity criterion
All else being equal, prefer the smallest mechanism that explains the behavior.
If the repo adds layers beyond the minimum, explain what those extra layers bought and what they cost.

# Working workflow

## 1. Read from the outside in
Inspect these first when present:
- README
- dependency manifests and lockfiles
- build, test, lint, CI, docker, and env config
- entrypoints or public exports

Stop early once you can answer the user's question with confidence.

Output:
- repo purpose
- language, framework, package manager
- app type: library, web app, CLI, worker, service, or monorepo
- baseline hypothesis about where the main flow starts

## 2. Find the true entrypoints
Identify one or more of:
- app bootstrap
- server startup
- route registration
- CLI main
- worker or scheduler startup
- plugin registration
- public API exports

State:
- 系统从哪里开始跑
- 第一次重要分发发生在哪
- 后面主要流向哪些模块
- 哪些判断是已确认，哪些还只是推断

## 3. Build the smallest useful map
Map only the directories and files that matter for the core behavior.

For larger repos, choose one primary axis before mapping:
- runtime / execution
- one feature slice
- build / config
- data flow
- extension system

If the user does not choose, default to runtime / execution.

For each important area, explain:
- 它像什么
- 它负责什么
- 不看它会漏掉什么
- 现在能不能先跳过
- 哪个文件最适合拿来验证当前假设

## 4. Choose 1-3 beginner questions
Prefer questions like:
- 这个项目到底在干什么？
- 一次请求、命令或任务是怎么跑完的？
- 为什么这里要分层？
- 配置是怎么进入系统的？
- 状态和数据是怎么流动的？
- 哪 3 个文件最值得先读？

For each chosen question, write one short hypothesis before reading deeper.

## 5. Trace 1-3 critical flows
Prefer:
- startup flow
- one request, command, or event flow
- one data access flow

For each flow, explain:
- 用户视角发生了什么
- 系统内部发生了什么
- 核心文件路径
- 关键函数、类、接口
- 为什么这样设计
- 如果删掉这一层会怎样
- 这层复杂度值不值得
- 哪些节点已确认，哪些节点仍需验证

At least one flow should be a concrete symbol chain, not only a directory narrative.

## 6. Extract borrowable ideas
For each pattern worth borrowing, explain:
- 做法是什么
- 它解决了什么具体问题
- 它成立的前提是什么
- 小项目是否值得照搬
- 代价和风险是什么

Do not praise a pattern without trade-offs.

After extracting borrowable ideas, add one short reflection when the design is notably instructive:
- 这样的设计给你带来了什么启发？

Answer this as 1 short paragraph or 2-3 bullets.
Keep it concrete:
- say what principle is worth remembering
- say in what kind of project it is useful
- say what not to cargo-cult

## 7. Enrich after the first answer
After you can answer the user's question in one sentence, run at least two more narrow research passes unless the user asked not to.

For each pass:
- say what new question you are checking
- inspect 1-3 additional files or symbols at most
- extract the one net-new thing it changed or confirmed

Then merge that net-new finding back into the正文:
- strengthen one of the top 3 points
- enrich the key symbol chain
- clarify one boundary or non-goal
- tighten the unresolved section

Good post-conclusion passes:
- 验证最关键但还没完全坐实的节点
- 查清一个 handoff 是直接调用、队列回灌，还是持久化恢复
- 补一条第二链路，避免只靠单一路径解释全局
- 看一眼边界模块，确认“哪些机制不属于这条主链路”

## 8. Close the loop
Before finishing, check whether the beginner can now answer:
- 这个仓库在干什么？
- 从哪里开始跑？
- 主链路怎么走？
- 哪几个文件最值得先看？
- 哪些复杂度值得学，哪些先别学？

If not, run one more narrow research pass instead of dumping more details.

## 9. Judge the result before you stop
After drafting the answer, run an internal review against:
- the Quality bar
- the Reject outputs list
- the user's actual question and scope

If the answer would not clearly pass, do not lower the bar.
Instead, collect richer information and improve the answer:
- read the missing key file instead of polishing vague prose
- trace one more real symbol chain
- verify the highest-impact uncertainty
- replace weak generalities with concrete evidence
- downgrade unsupported claims back to `推断` or `待验证`

Be demanding with yourself.
Prefer one more focused research pass over shipping a shallow answer.

Only stop when one of these is true:
- the answer clearly passes the quality bar
- the remaining uncertainty is unavoidable and you clearly say what was checked, what is still unknown, and how it could be verified

Do not output the self-review by default.
Only show a compact `Rubric Snapshot` section when:
- the user explicitly asks for evaluation, judging, acceptance, or rubric-based review
- the pass/fail bar itself is important to the answer

## 10. Use the output template when a full report helps
Load `references/output_template.md` when the user asks for a full repo analysis, study note, comparison report, or reusable write-up.
Trim sections that do not help the current request.

# Editing unfamiliar code
Before editing an unfamiliar module:
1. give a short repo or module understanding
2. state the current change hypothesis and likely impact area
3. identify the likely entrypoint and flow
4. inspect the smallest file set that can confirm the impact
5. then propose or make the change

If the user only wants explanation, stay read-only.

# Output contract
By default, keep the answer compact and question-led.

Default structure:
- 一句话结论
- 先抓住这 3 点
- 1 条最关键链路
- 建议阅读顺序
- 仍不确定的地方

Add these sections only when they materially help:
- 这个项目到底在解决什么问题
- 架构地图（白话版）
- 可借鉴点
- 这样的设计给你带来了什么启发？
- 术语小抄

Inside `建议阅读顺序`, use exactly three buckets:
- 先读（最多 3 个）
- 再读（最多 5 个）
- 先跳过

When useful, add a short `研究记录` block with:
- 当前问题
- 当前假设
- 已确认
- 推断
- 下一步怎么验证

Do not output `研究记录` by default.

Do not create standalone `补充探索` sections by default.
Instead, fold the extra-pass findings into the main sections:
- let one extra pass make the top 3 points more precise
- let one extra pass deepen the key chain or clarify a handoff
- let any remaining extra evidence tighten the boundary / uncertainty framing

Only use a separate `补充探索` or `研究记录` style block when the user wants to inspect the process itself.

Inside `Rubric Snapshot`, use a compact table:

| 维度 | 是否达标 | 依据 |
| --- | --- | --- |
| 直答用户问题 | 达标 / 需补强 | [一句话] |
| 证据是否具体 | 达标 / 需补强 | [文件/符号/链路] |
| 是否有真实代码链 | 达标 / 需补强 | [一句话] |
| 是否把补充探索融入正文 | 达标 / 需补强 | [融入到哪一段] |
| 是否交代边界与未确认点 | 达标 / 需补强 | [一句话] |

Keep `Rubric Snapshot` compact.
Do not output it at all unless the user asks for the review details or the acceptance judgment matters.

# Quality bar
A good answer should make a beginner feel:
- 我终于知道这个仓库在干嘛了
- 我知道先看哪几个文件了
- 我知道为什么它要这样设计了
- 我知道哪些复杂度值得学，哪些不值得照搬了
- 我知道这种设计对我自己写代码有什么启发了
- 我感觉这个结论是顺着证据一步步推出的，不是在猜
- 我能顺着 1 条真实代码链自己继续看下去

Reject outputs with these failure modes:
- only jargon, no plain language
- only details, no conclusion
- only “what”, no “why”
- only strengths, no cost
- too many file paths dumped at once
- hypothesis presented as fact
- restating README without tracing code
- abstract layer diagrams with no concrete symbol chain
- answering a broader question than the user asked
