# principle-foundational-thinking -- 基础性思维

> 写逻辑前先定好数据形状、并发共享与脚手架顺序，让下游代码变得显而易见。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [skills/principle-foundational-thinking/SKILL.md](../../../skills/principle-foundational-thinking/SKILL.md) |
| 类型 | Principle Skill（core 组） |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本 skill 要求在写逻辑之前先做基础决策：选择核心类型与数据结构、安排脚手架与功能工作的顺序、审视并发参与者共享什么。核心目标是让数据结构选对，使下游代码自然清晰。

### 二、调用方式与触发场景

- `disable-model-invocation: true`，用户显式调用 `/principle-foundational-thinking`；`poteto-mode` 内联索引引用该原则。
- 触发场景：写逻辑之前；选择核心类型和数据结构时；安排 scaffold 与 feature 工作顺序时；思考并发参与者共享什么时。

### 三、核心流程与机制

1. 先定数据形状再写逻辑：尽早定义核心类型，追踪每个访问模式（access pattern），选择匹配主路径（dominant paths）的结构；DRY 结构而不是每一行代码。
2. 在参与者之间共享状态之前，问“如果另一个参与者并发修改它会怎样”；如果答案不是“什么都不会发生（nothing）”，就隔离（isolate）。
3. Scaffold first：任何有助于后续所有阶段的内容（CI、测试、共享类型）先做，前提是先移除死代码；保持提交小且单一目的。

### 四、关键设计思想与规则

- 数据结构优先，避免下游逻辑因糟糕的数据形状而复杂化。
- “DRY the structure, not every line”强调结构性去重而非机械提取。
- 并发共享状态的判断标准是“不影响即安全，否则隔离”。
- 脚手架/基础设施前置，并配合小粒度单一目的提交。

### 五、文件构成

仅 `SKILL.md`：frontmatter、标题、三段规则正文。

### 六、与其他 Agent/Skill 的关系

- 依据 README，本 skill 属 core 组，principle 由 `poteto-mode` 内联索引，独立文件供按名称引用。
- `principle-experience-first` 的源文件明确提到 foundational thinking：它管工作顺序（sequence），而非最终目标（target）。

### 七、使用注意 / 局限

- 本 skill 是写逻辑前的时序性原则，不替代具体架构模式选择。
- “Scaffold first”需在移除死代码之后进行，避免在无用基础上继续搭建。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
> ---
> name: principle-foundational-thinking
> description: "Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature work, asking what concurrent actors share. Get the data structures right so downstream code becomes obvious."
> disable-model-invocation: true
> ---

<!--翻译-->
> ---
> name: principle-foundational-thinking
> description: "在写逻辑之前应用：选择核心类型和数据结构、安排脚手架与功能工作的顺序、追问并发参与者共享什么。把数据结构选对，使下游代码变得显而易见。"
> disable-model-invocation: true
> ---

---

<!--原文-->
> # Foundational Thinking

<!--翻译-->
> # 基础性思维

---

<!--原文-->
> Get the data shape right before writing logic. Define core types early, trace every access pattern, and choose structures that match the dominant paths. DRY the structure, not every line.

<!--翻译-->
> 在写逻辑之前先把数据形状弄对。尽早定义核心类型，追踪每个访问模式，并选择与主导路径匹配的数据结构。对结构做 DRY，而不是对每一行做 DRY。

---

<!--原文-->
> Before sharing state between actors, ask what happens if another actor modifies it concurrently. If the answer is not "nothing", isolate.

<!--翻译-->
> 在参与者之间共享状态之前，先问如果另一个参与者并发修改它会发生什么。如果答案不是“什么都不会发生”，就隔离。

---

<!--原文-->
> Scaffold first. Whatever helps every later phase (CI, tests, shared types) goes first, after removing dead code. Keep commits small and single-purpose.

<!--翻译-->
> 脚手架先行。任何有助于后续每个阶段的东西（CI、测试、共享类型）都先做，但要在移除死代码之后。保持提交小而单一目的。
