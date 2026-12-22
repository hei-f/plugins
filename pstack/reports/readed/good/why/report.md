# why -- 依据记录回答设计动机

> 从 commit、PR 讨论等记录中回答某物为何如此设计，引用作者原话并区分推论与未知。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/why/SKILL.md](../../../skills/why/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

`why` 回答设计动机问题，例如为何这样实现、为何选某方案、回归、复盘、带数据依据的阈值。它强调从记录而非代码回答，给出带引用的决策与权衡解读。

### 二、调用方式与触发场景

`disable-model-invocation: true`，用户显式调用。description 场景："why does X work this way"、"why we picked Y"、设计理由、回归、postmortem、数据支撑的阈值。与 `how` 分工：how 查运行时行为。

### 三、核心流程与机制

1. 从记录回答，而不是从代码回答。
2. 阅读引入目标的 commit 与 PR 讨论，以及之后每一次相关变更；若记录链稀疏，再查阅其他来源。
3. 引用作者实际写的内容。
4. 把自己的推论明确标为推论。
5. 说明记录没有回答什么。

### 四、关键设计思想与规则

- **记录优先**：设计动机通常存在于 commit/PR 讨论，不在当前代码里。
- **证据可追溯**：引用作者原话。
- **区分事实与推论**：自己的推断要标注。
- **声明未知**：明确指出记录未覆盖的空白，不臆测。

### 五、文件构成

仅 `SKILL.md` 一个文件，包含 frontmatter 与一段流程规则。

### 六、与其他 Agent/Skill 的关系

- 与 **how** 互补；`teach` 会调用 `why`；`comment-sicko` 在判断注释/抑制是否合理时会运行 `/why`。
- README 明确 `/why` 从记录而非代码回答。

### 七、使用注意 / 局限

- 依赖历史记录完整度；记录稀薄时只能借助其他来源并标注不确定。
- 不解释运行时行为，应使用 `how`。
- 显式调用，不自动触发。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: why
description: "Use for 'why does X work this way', 'why we picked Y', design rationale, regressions, postmortems, or data-backed thresholds. Returns a cited read on decisions and tradeoffs. Use how for runtime behavior."
disable-model-invocation: true
---
```
<!--翻译-->
```yaml
---
name: why
description: "用于 'why does X work this way'、'why we picked Y'、设计理由、回归、postmortem 或带数据依据的阈值。返回关于决策与权衡的带引用解读。用 how 了解运行时行为。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Why
<!--翻译-->
> # Why

---

<!--原文-->
> Answer from the record, not the code: read the commits and PR discussions that introduced the target and each later change, and other sources if the trail is thin.
<!--翻译-->
> 从记录回答，而不是从代码回答：阅读引入目标的 commit 与 PR 讨论以及之后的每一次变更；若记录链稀疏，再阅读其他来源。

---

<!--原文-->
> Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.
<!--翻译-->
> 引用作者所写的内容，把自己的推论标记为推论，并说明记录没有回答什么。
