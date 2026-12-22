# principle-redesign-from-first-principles -- 从第一性原理重新设计

> 整合新需求时不要将其硬贴到既有设计上，而是假设该需求从一开始就是基础假设来重新设计。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/principle-redesign-from-first-principles/SKILL.md](../../../skills/principle-redesign-from-first-principles/SKILL.md) |
| 类型 | Principle Skill |
| 调用方式 | 用户显式调用（user-invoked；`disable-model-invocation: true`，模型不可自动触发，由其它技能或用户按名称引用） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本原则属于 pstack 的 core 组。它主张在整合变更时不要“bolting onto”现有设计，而是假设该需求从一开始就是基础性假设（foundational assumption），从而重新设计系统。它是“在向既有设计集成变更时保留 option value”的方法。

### 二、调用方式与触发场景

frontmatter 中 `disable-model-invocation: true`，由用户或其它技能按名称引用（被 `arena`、`no-comments`、`poteto-mode/playbooks/refactoring.md` 等引用）。

触发场景（`description`）：把新需求集成到既有设计时。

### 三、核心流程与机制

步骤要点：
1. 阅读所有受影响的文件，理解当前设计。
2. 提问：“如果带着这个新需求从零开始写，我们会构建什么？”
3. 将变更传播到每一处引用：类型、文档、示例、理由说明（rationale）章节。
4. 先在脑中完成整体重设计，然后增量交付（think about the whole redesign, then deliver it incrementally）。

### 四、关键设计思想与规则

- 反对把新需求硬贴在旧设计上造成的补丁式架构。
- 用“从零开始假设需求存在”的提问触发本质设计。
- 要求全面传播变更（类型、文档、示例、rationale），避免局部修改不一致。
- 与增量交付结合：整体思考，分步落地，从而保留 option value。

### 五、文件构成

仅包含 `SKILL.md`，无子文件。正文由 frontmatter、标题、四条要点和一句定位组成。

### 六、与其他 Agent/Skill 的关系

- 被 pstack `README.md` principles 表与 `docs/guide/08-principles.md` 收录，归入 core 组。
- `poteto-mode` 索引收录。
- `skills/arena/SKILL.md`、`skills/no-comments/SKILL.md`、`poteto-mode/playbooks/refactoring.md` 引用了本原则。
- 与 `principle-subtract-before-you-add` 在 core 组中并列，但源文件未显式交叉引用。

### 七、使用注意 / 局限

- 需要阅读所有受影响的文件；范围较大时成本较高。
- 要求最终完整传播变更到类型、文档、示例与 rationale，容易遗漏非代码引用。
- 源文件未说明何时应避免全盘重设计（例如极小改动）。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: principle-redesign-from-first-principles
description: "Apply when integrating a new requirement into an existing design."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: principle-redesign-from-first-principles
description: "将新需求集成到既有设计中时应用。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Redesign From First Principles

<!--翻译-->
> # 从第一性原理重新设计

---

<!--原文-->
> When integrating a change, don't bolt it onto the existing design. Redesign as if the requirement had been a foundational assumption from the start.

<!--翻译-->
> 在整合一项变更时，不要把它硬贴到现有设计上。要把它当作从开始就存在的基础假设来重新设计。

---

<!--原文-->
> - Read all affected files and understand the current design

<!--翻译-->
> - 阅读所有受影响的文件并理解当前设计

---

<!--原文-->
> - Ask: "if we were writing this from scratch with this new requirement, what would we build?"

<!--翻译-->
> - 提问：“如果带着这个新需求从零开始编写，我们会构建什么？”

---

<!--原文-->
> - Propagate the change through every reference: types, docs, examples, rationale sections

<!--翻译-->
> - 把变更传播到每一处引用：类型、文档、示例、理由说明章节

---

<!--原文-->
> - Think about the whole redesign, then deliver it incrementally

<!--翻译-->
> - 先构思完整重设计，再增量交付

---

<!--原文-->
> This is the method for preserving option value when integrating changes into an existing design.

<!--翻译-->
> 这是在向既有设计集成变更时保留选项价值（option value）的方法。
