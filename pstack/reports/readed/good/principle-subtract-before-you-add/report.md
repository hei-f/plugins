# principle-subtract-before-you-add -- 先做减法再加东西

> 演进系统时先移除复杂度和冗余，默认减法，在更简单的基础上再构建。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/principle-subtract-before-you-add/SKILL.md](../../../skills/principle-subtract-before-you-add/SKILL.md) |
| 类型 | Principle Skill |
| 调用方式 | 用户显式调用（user-invoked；`disable-model-invocation: true`，模型不可自动触发，由其它技能或用户按名称引用） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本原则属于 pstack 的 core 组。它规定演进系统时先移除复杂度、再构建，默认选择减法（subtraction）。同时把简化视为持续投资：离开时让设计比接手时更简单、更有能力，且表面（surface）相同或更小。

### 二、调用方式与触发场景

frontmatter 中 `disable-model-invocation: true`，由用户或其它技能按名称引用（`poteto-mode` 索引、`poteto-mode/playbooks/refactoring.md` 等有引用）。

触发场景（`description`）：安排一次新增、重构或重写的顺序时。

### 三、核心流程与机制

规则要点：
- 顺序上“移除先于构建”（Sequence removal before construction）。
- 先砍再精修（Cut before you polish）：先达到最小形态，再投资质量。
- 按观察到的使用情况设计，不针对臆测的边界情况（design for observed usage, not speculative edge cases）。
- 不添加规格未要求的投机性校验器、解析器或守卫（no speculative validators, parsers, or guards）。
- 简化提示词/说明：移除冗余指令与过度模板。
- 引用若无新内容，直接删除，而不是留下 stub（占位）。

### 四、关键设计思想与规则

- 减法优先于加法，避免在冗余基础上叠加更多复杂度。
- 以“观察到的使用”和“规格要求”约束新增，拒绝投机性抽象与校验。
- 将简化作为每次改动的持续收益，而非一次性清理。
- 对 stub 持删除态度，避免空壳引用积累。

### 五、文件构成

仅包含 `SKILL.md`，无子文件。正文含定位句、一句投资观与六条要点。

### 六、与其他 Agent/Skill 的关系

- 被 pstack `README.md` principles 表与 `docs/guide/08-principles.md` 收录，归入 core 组。
- `poteto-mode` 索引收录。
- `poteto-mode/playbooks/refactoring.md` 引用了本原则。
- 与 `principle-laziness-protocol`（同为删除/最小改动偏好）思想相近，但源文件未显式交叉引用。

### 七、使用注意 / 局限

- 源文件未说明“冗余校验器/守卫”与必要安全校验的界限，需结合安全边界判断。
- “简化提示词”条目面向 agent 指令/提示词场景，超出纯代码范围。
- 规则是方向性要求，未给可量化判定标准。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: principle-subtract-before-you-add
description: "Apply when sequencing an addition, refactor, or rewrite. Remove dead code, redundant validators, and stub references first, then build on the simpler base."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: principle-subtract-before-you-add
description: "在为一次新增、重构或重写安排顺序时应用。先移除死代码、冗余校验器和 stub 引用，再在更简单的基础上构建。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Subtract Before You Add

<!--翻译-->
> # 先做减法，再添加

---

<!--原文-->
> When evolving a system, remove complexity first, then build. Default to subtraction.

<!--翻译-->
> 演进一个系统时，先移除复杂度，再构建。默认选择减法。

---

<!--原文-->
> Make simplification a continual investment. Leave the design slightly simpler and more capable behind the same or smaller surface than you found it.

<!--翻译-->
> 把简化作为持续的投资。离开时让设计比你接手时略微更简单、更有能力，且表面相同或更小。

---

<!--原文-->
> - Sequence removal before construction

<!--翻译-->
> - 让移除排在构建之前

---

<!--原文-->
> - Cut before you polish (get to the minimum before investing in quality)

<!--翻译-->
> - 先砍再精修（在投入质量之前先达到最小形态）

---

<!--原文-->
> - Design for observed usage, not speculative edge cases

<!--翻译-->
> - 根据观察到的使用情况设计，而不是臆测的边界情况

---

<!--原文-->
> - No speculative validators, parsers, or guards beyond what the spec demands

<!--翻译-->
> - 不添加超出规格要求的投机性校验器、解析器或守卫

---

<!--原文-->
> - Simplify prompts (remove redundant instructions, excessive templates)

<!--翻译-->
> - 简化提示词（移除冗余指令、过度模板）

---

<!--原文-->
> - When a reference has no novel content, delete it rather than leaving a stub

<!--翻译-->
> - 当某个引用没有新内容时，删除它而不是留下 stub
