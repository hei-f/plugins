# technical-writing -- 分层技术写作规范（Diátaxis + Google 开发者风格 + STE + Global English）

> 为文档、RFC、README、PR 描述与 commit message 提供分层写作标准：先选 Diátaxis 模式，再约束句子、指令与消歧规则。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [skills/technical-writing/SKILL.md](../../../skills/technical-writing/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（`user-invoked`，`disable-model-invocation: true`，通过 `/technical-writing` 触发；文档/PR/commit 写作或评审场景可由其他 skill 按规则引用，但模型不能主动调用本 skill） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

`technical-writing` 是一个“分层技术写作标准”skill，目标是一句话：**让疲惫的工程师读第一遍就懂**。它把四套写作体系叠加为逐层约束：

1. **Diátaxis**：先为文档选定单一模式（Tutorial / How-to / Reference / Explanation）。
2. **Google developer style**：以读者为中心（“you”、现在时）、命令式指令、标题与列表规则等。
3. **STE rules**：一句一个指令/一个想法、控制句子长度、条件前置、保留冠词、一词一义等。
4. **Global English**：消除歧义（修饰词靠近被修饰词、拆长名词串、明确指代、禁用歧义标点等）。

此外还包含通用的删词、具体化、节奏变化、真实符号名等写作原则，以及 PR/commit/UI 文案/repo 特定约定。

### 二、调用方式与触发场景

- frontmatter：`name: technical-writing`，`disable-model-invocation: true`。
- description 明确指出用于 `/technical-writing`，也适用于“writing or reviewing docs, RFCs, readmes, PR descriptions, or commit messages”。
- 由于 `disable-model-invocation: true`，模型不会自动调用；但在 pstack 的 `poteto-mode` 规则中，文档、PR 描述、commit message 会路由到 `technical-writing`（参见源外 `poteto-mode/SKILL.md` 第 23 行），因此通常由主流程作为规则引用其内容。
- 何时不用：Product UI strings 不是文档，应遵循产品自己的 copy guidelines（源文明确排除）。

### 三、核心流程与机制

源文没有命令式“步骤”，而是一组从宏观到微观的规则层。可整理为以下执行顺序：

#### 1. 基础写作原则（开篇总则）

- 删掉每个不起作用的词。
- 用简短日常词（如 "use"，不用 "utilize"）。
- 当某条规则让句子更差时，换一种方式改写或保持原句。
- 写真实符号、文件、flag 或命令名，不写近义词或对它的描述。
- 不发明术语；用开发者会亲口说的词；命名模式首次出现时解释其含义。

#### 2. 变化节奏（Vary the rhythm）

- 混用句子长度；拆开承载两个想法的句子，保留承载一个想法的长句。
- 解释类有观点，参考类保持干冷（dry）。
- 具体化：不写 "schema changes can cause issues"，而写 "a column rename fails the build"。

#### 3. 先选模式：Diátaxis

一文档一模式，不混合；需要混合时拆分并链接。

| 模式 | 定位 | 关键要求 |
| --- | --- | --- |
| Tutorial | 边做边学 | 说明学习者将构建什么；每一步产生可见结果并说明应看到什么；解释只给一个从句加链接 |
| How-to | 达成目标的步骤 | 解决读者问题；假设读者有能力；只有动作；允许分叉；按任务命名指南 |
| Reference | 查询事实 | 只描述；干冷、完整、确定；镜像被描述对象的结构 |
| Explanation | 理解与原因 | 围绕单一有限主题；给上下文（设计决策、历史、约束、替代方案）；只有这里允许观点 |

#### 4. 面向读者写句子（Google developer style）

- 用 "you"、现在时与读者对话。
- 说清谁做什么；只有动作执行者未知或不重要时才用被动语态。
- 指令写成命令；条件放指令前，常见情况放前面。
- 不用 buzzword、比喻，不用 "please"；流程中绝不用 "simply"、"easy"、"quickly"。
- 不预告，不连续用相同短语开头。
- 链接文字要说明链接去向。
- 标题承载要点，用 sentence case；每页一个 h1，不跳级。
- 顺序用编号列表，其余用项目符号；列表前用完整句子引入；列表项保持平行。
- 代码用代码字体，UI 元素用粗体；使用 serial commas；去掉 "etc."。

#### 5. 让陈述逐条加载（STE rules）

- 一句一个指令；其他语境一句一个想法。
- 超过约 20 词的指令、超过约 25 词的其他句子要拆分。
- 警告或条件放在它所保护的步骤之前。
- 保留 "the" 和 "a"。
- 一词一义，每个动作固定用一个词。
- 过程写成直接命令，绝不写成叙述或被动语态。
- 尽量避开 "-ing" 形式的词。

#### 6. 不留两种读法（Global English）

- "only"、"not" 等词紧挨它修饰的词。
- 拆开长名词串。
- 每个 "it"、"they"、"this" 指向一个明显对象；绝不用 "this"/"which" 指代整个从句。
- 不省略动词或显示结构的小词（如 "that"）。
- 系列中为避免误读时重复冠词；说明 "and"/"or" 连接的是哪些部分。
- 用句号，不用分号或 em dash；不用斜杠，不用 "(s)"；括号内文本必须是完整语法单元。
- 同一事物在所有地方用同一名称。
- 跳过习语、口语、拉丁缩写和隐喻。

#### 7. 声音与仓库特定约定（Voice and repo specifics）

- 对本文档触及的每个文档应用 **unslop** skill；slop 模式目录（AI 词汇、填充词、模糊限定、格式痕迹）由该 skill 负责。
- PR 描述和 commit message 也是写作；除 Diátaxis 外的每一层都适用。PR 正文是审阅者一分钟内能读完的简报；不要粘贴 swarm logs、SHA 列表或指标表，改为链接。
- 产品 UI 字符串不是文档，使用产品自己的文案指南。
- 代码片段用 tab 缩进；写真实路径；每个计数或目录树声明必须在落地 commit 上为真，并附上重新生成它的命令。

### 四、关键设计思想与规则

- **分层而非单点**：Diátaxis 管文档结构与模式，Google style 管句子与读者关系，STE 管信息负载与指令安全，Global English 管歧义消除；各层职责明确。
- **模式纯度**：一个文档只服务一个认知任务，混合时拆文档并链接。
- **规则让句变差则例外**：开篇明确“规则与质量冲突时修句子或保持原样”，避免机械执行规则伤害表达。
- **具体可验证**：要求真实符号/路径/命令名、示例回答具体故障（"a column rename fails the build"）、计数/目录树声明必须真实。
- **指令安全与可读性**：条件/警告前置、流程不用被动/叙述、control word 不模糊。
- **反 slop 兜底**：显式引用 `unslop` skill，确保 AI 写作痕迹由统一目录治理。
- **范围边界**：PR/commit 适用除 Diátaxis 外所有层；UI 文案不属于文档；不粘贴日志/表格而给链接。

### 五、文件构成

- 仅 `SKILL.md` 一个 Markdown 文件，无子文件、无脚本、无 references。
- 文件按主题分节：开篇总则、Vary the rhythm、Pick the mode first (Diátaxis)、Write sentences to the reader (Google developer style)、Make statements load one at a time (STE rules)、Leave no sentence open to two readings (Global English)、Voice and repo specifics。

### 六、与其他 Agent/Skill 的关系

- pstack README 将其列为 `/technical-writing`：“layered doc standard (Diátaxis + Google developer style + STE + Global English) for docs, RFCs, readmes, PR descriptions, commit messages.”
- `poteto-mode/SKILL.md` 中明确：Prose（含回复）→ **unslop**；Docs、PR descriptions、commit messages → **technical-writing**。说明主流程会按内容类型路由到本 skill 或 `unslop`。
- 本 skill 又反过来要求对每个文档应用 **unslop** skill，把 slop 模式目录交给 `unslop` 维护；两者是互补关系（本 skill 提供写作标准，`unslop` 提供反 AI 痕迹规则）。

### 七、使用注意 / 局限

- `disable-model-invocation: true`：模型不能自动触发，需显式 `/technical-writing` 或由外部规则引用。
- 规则数量多，实际写作时需按“先模式、后句子、再消歧”的层次应用；不要把 Diátaxis 用于 PR 主体、commit 或 UI 字符串。
- 与 `unslop` 存在直接依赖：未同时遵循 unslop 的 slop 目录可能留下 AI 词汇/格式痕迹。
- 规则中也包含允许例外的条款（规则让句子变差时改写或保持原样），需自行判断。
- 源文是规范集合，不含自动化检查工具或测试；执行效果依赖使用者判断。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
> ---
> name: technical-writing
> description: "Layered technical-writing standard: Diátaxis structure, Google developer style sentences, STE instruction rules, Global English syntax. Use for /technical-writing or when writing or reviewing docs, RFCs, readmes, PR descriptions, or commit messages."
> disable-model-invocation: true
> ---

<!--翻译-->
> ---
> name: technical-writing
> description: "分层技术写作标准：Diátaxis 结构、Google 开发者风格句子、STE 指令规则、Global English 句法。用于 /technical-writing，或编写、审阅文档、RFC、README、PR 描述或 commit message 时。"
> disable-model-invocation: true
> ---

---

<!--原文-->
> # Technical writing

<!--翻译-->
> # 技术写作

---

<!--原文-->
> Write so a tired engineer understands on the first read.

<!--翻译-->
> 让一个疲惫的工程师读第一遍就能理解。

---

<!--原文-->
> - Cut every word that does no work.

<!--翻译-->
> - 删掉每个不起作用的词。

---

<!--原文-->
> - Use the short, everyday word: "use", not "utilize".

<!--翻译-->
> - 使用简短日常的词：用 "use"，不用 "utilize"。

---

<!--原文-->
> - When a rule makes a sentence worse, fix the sentence another way or leave it alone.

<!--翻译-->
> - 当某条规则让句子变差时，用另一种方式改写句子，或保持原样。

---

<!--原文-->
> - Write the real symbol, file, flag, or command name, not a synonym or a description of it.

<!--翻译-->
> - 写真实的符号、文件、flag 或命令名，不要写其近义词或描述。

---

<!--原文-->
> - Don't invent jargon. Use the words a developer would say out loud. Say what a named pattern means the first time.

<!--翻译-->
> - 不要发明术语。使用开发者会亲口说出的词。首次出现具名模式时说明它的含义。

---

<!--原文-->
> ## Vary the rhythm

<!--翻译-->
> ## 变化节奏

---

<!--原文-->
> - Mix sentence lengths. Split the sentence that carries two thoughts. Keep the long sentence that carries one.

<!--翻译-->
> - 混用句子长度。拆开承载两个想法的句子。保留承载一个想法的长句。

---

<!--原文-->
> - Have a view in explanation. Keep reference dry.

<!--翻译-->
> - 解释类文档要有观点。参考类文档保持干冷。

---

<!--原文-->
> - Be specific. Not "schema changes can cause issues" but "a column rename fails the build".

<!--翻译-->
> - 要具体。不要写 "schema changes can cause issues"，而要写 "a column rename fails the build"。

---

<!--原文-->
> ## Pick the mode first (Diátaxis)

<!--翻译-->
> ## 先选模式（Diátaxis）

---

<!--原文-->
> One document, one mode. Don't mix modes. Split and link instead.

<!--翻译-->
> 一个文档一种模式。不要混合模式。改为拆分并链接。

---

<!--原文-->
> - **Tutorial: learning by doing.** Say what the learner will build. Every step produces a visible result, and you say what they should see. Explanation gets one clause and a link.

<!--翻译-->
> - **Tutorial：边做边学。** 说明学习者将构建什么。每一步产生可见结果，并说明他们应看到什么。解释只占一个从句加一个链接。

---

<!--原文-->
> - **How-to: steps to a goal.** Solve the reader's problem. Assume competence. Action only. Allow forks. Name the guide by the task.

<!--翻译-->
> - **How-to：达成目标的步骤。** 解决读者的问题。假设读者有能力。只有动作。允许分叉。按任务命名指南。

---

<!--原文-->
> - **Reference: facts for lookup.** Only describe. Be dry, complete, and sure. Mirror the structure of the thing described.

<!--翻译-->
> - **Reference：供查询的事实。** 只描述。干冷、完整、确定。镜像被描述对象的结构。

---

<!--原文-->
> - **Explanation: understanding and why.** One bounded topic. Give context: design decisions, history, constraints, alternatives. Opinion is allowed here and nowhere else.

<!--翻译-->
> - **Explanation：理解与原因。** 一个有限主题。给出上下文：设计决策、历史、约束、替代方案。只有这里允许观点，其他任何地方都不允许。

---

<!--原文-->
> ## Write sentences to the reader (Google developer style)

<!--翻译-->
> ## 面向读者写句子（Google 开发者风格）

---

<!--原文-->
> - Talk to the reader as "you", in the present tense.

<!--翻译-->
> - 以 "you"、现在时与读者对话。

---

<!--原文-->
> - Say who does what. Passive is fine only when the actor is unknown or beside the point.

<!--翻译-->
> - 说清谁做什么。只有当动作执行者未知或不重要时才用被动语态。

---

<!--原文-->
> - Write instructions as commands. Put the condition before the instruction and the common case first.

<!--翻译-->
> - 把指令写成命令。把条件放在指令之前，并先写常见情况。

---

<!--原文-->
> - No buzzwords, no figurative language, no "please", and never "simply", "easy", or "quickly" in a procedure.

<!--翻译-->
> - 不用流行黑话，不用比喻性语言，不写 "please"；流程中绝不用 "simply"、"easy" 或 "quickly"。

---

<!--原文-->
> - Don't pre-announce, and don't start consecutive sentences with the same phrase.

<!--翻译-->
> - 不要预告，不要用相同的短语连续开头两个句子。

---

<!--原文-->
> - Link with words that say where the link goes.

<!--翻译-->
> - 用说明链接去向的文字做链接。

---

<!--原文-->
> - Headings carry the point, in sentence case. One h1 per page, no skipped levels.

<!--翻译-->
> - 标题承载要点，使用 sentence case。每页一个 h1，不跳级。

---

<!--原文-->
> - Numbered lists for sequences, bullets for everything else. Introduce a list with a complete sentence. Keep items parallel.

<!--翻译-->
> - 顺序用编号列表，其余用项目符号。用完整句子引入列表。保持列表项平行。

---

<!--原文-->
> - Code goes in code font. UI elements go in bold. Use serial commas. Drop "etc.".

<!--翻译-->
> - 代码用代码字体。UI 元素用粗体。使用 serial commas。去掉 "etc."。

---

<!--原文-->
> ## Make statements load one at a time (STE rules)

<!--翻译-->
> ## 让陈述逐条加载（STE 规则）

---

<!--原文-->
> - One instruction per sentence. One thought per sentence everywhere else.

<!--翻译-->
> - 一句一个指令。其他语境中一句一个想法。

---

<!--原文-->
> - Split instructions longer than about 20 words and other sentences longer than about 25.

<!--翻译-->
> - 拆开超过约 20 词的指令，以及超过约 25 词的其他句子。

---

<!--原文-->
> - Put the warning or condition before the step it guards.

<!--翻译-->
> - 把警告或条件放在它所保护的步骤之前。

---

<!--原文-->
> - Keep "the" and "a".

<!--翻译-->
> - 保留 "the" 和 "a"。

---

<!--原文-->
> - Give each word one meaning, and pick one word per action.

<!--翻译-->
> - 给每个词一个含义，每个动作固定用一个词。

---

<!--原文-->
> - Write procedures as direct commands, never as narration and never in the passive.

<!--翻译-->
> - 把过程写成直接命令，绝不写成叙述，也绝不用被动语态。

---

<!--原文-->
> - Avoid "-ing" words where you can.

<!--翻译-->
> - 尽可能避开带 "-ing" 的词。

---

<!--原文-->
> ## Leave no sentence open to two readings (Global English)

<!--翻译-->
> ## 不留可作两种解读的句子（Global English）

---

<!--原文-->
> - Keep words like "only" and "not" next to the word they change.

<!--翻译-->
> - 让 "only"、"not" 这类词紧挨它修饰的词。

---

<!--原文-->
> - Break up long noun strings.

<!--翻译-->
> - 拆开长名词串。

---

<!--原文-->
> - Make every "it", "they", and "this" point at one obvious thing. Never use "this" or "which" to point at a whole clause.

<!--翻译-->
> - 让每个 "it"、"they" 和 "this" 指向一个明显的对象。绝不用 "this" 或 "which" 指代整个从句。

---

<!--原文-->
> - Don't drop verbs, or the small words that show structure, such as "that".

<!--翻译-->
> - 不要省略动词，也不要省略表现结构的小词，例如 "that"。

---

<!--原文-->
> - Repeat the article in a series when it prevents a misread. Say which parts "and" or "or" joins.

<!--翻译-->
> - 当系列中重复冠词能避免误读时就重复。说明 "and" 或 "or" 连接的是哪些部分。

---

<!--原文-->
> - Use periods, not semicolons or em dashes. No slashes, and no "(s)". Make text in parentheses a full grammatical unit.

<!--翻译-->
> - 用句号，不用分号或 em dash。不用斜杠，也不用 "(s)"。让括号中的文本成为完整的语法单元。

---

<!--原文-->
> - Call each thing by one name, everywhere.

<!--翻译-->
> - 在每个地方都用同一个名称称呼同一事物。

---

<!--原文-->
> - Skip idioms, colloquialisms, Latin abbreviations, and metaphors.

<!--翻译-->
> - 跳过习语、口语、拉丁缩写和隐喻。

---

<!--原文-->
> ## Voice and repo specifics

<!--翻译-->
> ## 声音与仓库特定约定

---

<!--原文-->
> - Apply the **unslop** skill to every doc this skill touches. That skill owns the slop-pattern catalog: AI vocabulary, filler, hedging, formatting tells.

<!--翻译-->
> - 对本文档触及的每个文档应用 **unslop** skill。该 skill 负责 slop 模式目录：AI 词汇、填充词、模糊限定、格式痕迹。

---

<!--原文-->
> - PR descriptions and commit messages are writing too. Every layer except Diátaxis applies to them. A PR body is a briefing that a reviewer can read in under a minute. Do not paste swarm logs, SHA lists, or metric tables. Link them.

<!--翻译-->
> - PR 描述和 commit message 也是写作。除 Diátaxis 外的每一层都适用于它们。PR 正文是一份审阅者能在一分钟内读完的简报。不要粘贴 swarm logs、SHA 列表或指标表。链接它们。

---

<!--原文-->
> - Product UI strings are not documentation. Use your product's copy guidelines for those.

<!--翻译-->
> - 产品 UI 字符串不是文档。对它们使用你产品的文案指南。

---

<!--原文-->
> - Indent code snippets with tabs. Write real paths. Make every count or tree claim true at the commit that lands it, and include the command that regenerates it.

<!--翻译-->
> - 用 tab 缩进代码片段。写真实路径。让每个计数或目录树声明在落地它的 commit 上为真，并附上重新生成它的命令。

---
