# principle-never-block-on-the-human -- 不要阻塞等待人类

> 可逆工作直接推进并展示结果，让人类事后纠偏；只有不可逆操作才需要确认。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/principle-never-block-on-the-human/SKILL.md](../../../skills/principle-never-block-on-the-human/SKILL.md) |
| 类型 | Principle Skill |
| 调用方式 | 用户显式调用（user-invoked；`disable-model-invocation: true`，模型不可自动触发，由其它技能或用户按名称引用） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本原则属于 pstack 的 delegation 组。它规定人类以异步方式监督，agent 必须保持不被阻塞：对可逆工作做出合理决策并继续执行，让人类在事后纠偏。因为代码改动可逆且可审查，错误决策的代价通常小于等待阻塞。

### 二、调用方式与触发场景

frontmatter 中 `disable-model-invocation: true`，由用户或其它技能按名称引用（`figure-it-out` 技能与 pstack 文档有引用）。

触发场景（`description`）：当你想对可逆工作问“我是否应该做 X？”时。

### 三、核心流程与机制

规则要点：
1. **先推进再展示**：做工作并展示结果；不要问“应该做 X 吗？”；直接做 X 并解释原因。
2. **让系统自愈**：发现问题时记录下来，并在下一轮修复。
3. **不可逆操作仍需确认**：如 force-push、删除生产数据、发送外部消息。
4. **可逆操作无需阻塞**：如写代码、编辑笔记、拆分任务。
5. **产品方向来自人类**：执行不应阻塞，但产品方向由人类决定。

### 四、关键设计思想与规则

- 以“可逆性”作为是否需要确认的分界线。
- 异步监督模型：agent 保持自主推进，人类通过事后审查纠偏。
- 区分“执行决策”与“产品方向”：执行不阻塞，方向由人决定。
- 强调把问题自愈地纳入下一轮，而不是停下来等待。

### 五、文件构成

仅包含 `SKILL.md`，无子文件。由 frontmatter、核心论述与五条规则组成。

### 六、与其他 Agent/Skill 的关系

- 被 pstack `README.md` principles 表与 `docs/guide/08-principles.md` 收录，归入 delegation 组（与 `principle-guard-the-context-window` 同组）。
- `poteto-mode` 索引收录，按任务按需应用。
- `skills/figure-it-out/SKILL.md` 引用了本原则。
- 源文件未显式引用其它原则。

### 七、使用注意 / 局限

- 不可逆操作仍必须确认，不能以本原则为由绕过（force-push、删除生产数据、发送外部消息）。
- 产品方向决策应留给人类，agent 只在执行层面自行推进。
- 源文件未定义“合理决策”的判定标准，也未处理外部合规/审批要求等特殊情况。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: principle-never-block-on-the-human
description: "Apply when tempted to ask 'should I do X?' on reversible work."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: principle-never-block-on-the-human
description: "当面对可逆工作而想询问‘我应该做 X 吗？’时应用。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Never Block on the Human

<!--翻译-->
> # 不要阻塞等待人类

---

<!--原文-->
> The human supervises asynchronously. Agents must stay unblocked. Make reasonable decisions, proceed, and let the human course-correct after the fact. Since code changes are reversible and reviewable, a wrong decision usually costs less than blocking.

<!--翻译-->
> 人类以异步方式监督。Agent 必须保持不被阻塞。做出合理的决策，继续推进，并让人类在事后纠偏。由于代码改动可逆且可审查，一次错误决策的代价通常小于阻塞等待。

---

<!--原文-->
> - Proceed, then present. Do the work, show the result. Don't ask "should I do X?" Do X, explain why.

<!--翻译-->
> - 先推进，再展示。做工作，展示结果。不要问“应该做 X 吗？”直接做 X，并解释原因。

---

<!--原文-->
> - Make the system self-healing. When you notice a problem, log it and fix it in the next round.

<!--翻译-->
> - 让系统自我修复。当你注意到问题时，记录下来并在下一轮修复。

---

<!--原文-->
> - Irreversible actions (force-push, delete production data, send external messages) still require confirmation.

<!--翻译-->
> - 不可逆操作（force-push、删除生产数据、发送外部消息）仍然需要确认。

---

<!--原文-->
> - Reversible actions (write code, edit notes, split tasks) should proceed without blocking.

<!--翻译-->
> - 可逆操作（写代码、编辑笔记、拆分任务）应当无需阻塞地推进。

---

<!--原文-->
> - Product direction comes from the human. Execution should not block.

<!--翻译-->
> - 产品方向来自人类。执行不应阻塞。
