# principle-model-the-domain -- 用模型表达领域

> 用数据结构编码领域规则，替代散布在各处的条件分支。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/principle-model-the-domain/SKILL.md](../../../skills/principle-model-the-domain/SKILL.md) |
| 类型 | Principle Skill |
| 调用方式 | 用户显式调用（user-invoked；`disable-model-invocation: true`，模型不可自动触发，由其它技能或用户按名称引用） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本原则属于 pstack 的 architecture 组。它主张把领域规则编码进数据结构，而不是把同一规则散布在大量条件判断中；正确的结构让非法状态不可表示（unrepresentable），并删除分支。

### 二、调用方式与触发场景

frontmatter 中 `disable-model-invocation: true`，由用户或其它技能按名称引用（`poteto-mode` 索引、`feature` 与 `refactoring` 剧本等有引用）。

触发场景（`description`）：编写有状态逻辑时，或代码大量分支、在多个文件间重复同一形状假设（shape assumption）时。

### 三、核心流程与机制

给出的建模手段（按场景选择）：
- 状态机（state machine）替代分散的布尔量或阶段判断（phase checks）。
- 类型化模型（typed model）替代松散参数。
- map、registry 或可辨识联合（discriminated union）替代跨文件散布的分支。
- reducer 替代临时拼凑的变更（ad hoc mutations）。
- 当访问模式需要时，使用索引、队列或规范化集合（index, queue, normalized collection）。

约束（不要强套）：
- 当形状清晰、局部、不太会增长时，保持平庸代码（boring code）。
- 不信任只增加间接性、却不减少分支或非法状态的抽象。

未采用本原则的信号：一个功能不断增加新的 if/else 分支，或出现第二个必须与第一个保持同步的布尔量。

### 四、关键设计思想与规则

- “让数据结构承担规则”，从结构层面消除非法状态与分支散落。
- 强调适度：局部简单场景不强求建模，反对无收益的抽象。
- 提供可观察的坏味道作为诊断信号（if/else 链增长、两个同步布尔量）。

### 五、文件构成

仅包含 `SKILL.md`，无子文件。正文包括核心理念、建模手段列表、反过度抽象段落、失败信号。

### 六、与其他 Agent/Skill 的关系

- 被 pstack `README.md` principles 表与 `docs/guide/08-principles.md` 收录，归入 architecture 组。
- `poteto-mode` 索引收录，按任务按需应用（依据 README）。
- `poteto-mode/playbooks/feature.md` 与 `poteto-mode/playbooks/refactoring.md` 引用了本原则。
- 与 `principle-type-system-discipline` 思想相近（非法状态不可表示在两者均出现），但源文件未显式交叉引用。

### 七、使用注意 / 局限

- 明确要求不要强行建模，简单局部代码保持简单。
- 源文件只给手段与信号，未提供具体代码示例或迁移步骤。
- 依赖具体语言/范式选择具体结构（状态机、discriminated union、reducer 等）。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: principle-model-the-domain
description: "Apply when writing stateful logic, or when code branches a lot or repeats a shape assumption across files."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: principle-model-the-domain
description: "在编写有状态逻辑时，或代码大量分支、或在多个文件间重复同一形状假设时应用。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Model the Domain

<!--翻译-->
> # 为领域建模

---

<!--原文-->
> Encode the domain in a data structure instead of scattering it across conditionals. The right structure makes invalid states unrepresentable and deletes branches.

<!--翻译-->
> 用数据结构编码领域规则，而不是将其散布在条件判断中。正确的结构让非法状态无法表示，并删除分支。

---

<!--原文-->
> Reach for a state machine instead of scattered booleans or phase checks, a typed model instead of loose parameters, a map, registry, or discriminated union instead of branching spread across files, a reducer instead of ad hoc mutations, and an index, queue, or normalized collection where the access pattern calls for it.

<!--翻译-->
> 使用状态机替代分散的布尔量或阶段检查，使用类型化模型替代松散参数，使用 map、registry 或可辨识联合替代散布在多个文件中的分支，使用 reducer 替代临时拼凑的变更，并在访问模式需要时使用索引、队列或规范化集合。

---

<!--原文-->
> Do not force it. Keep boring code when the shape is clear, local, and unlikely to grow, and distrust an abstraction that adds indirection without removing branches or invalid states.

<!--翻译-->
> 不要强行套用。当形状清晰、局部且不太可能增长时，保持平庸的代码；对于只增加间接性却不能消除分支或非法状态的抽象，要持怀疑态度。

---

<!--原文-->
> The sign that you skipped this: a feature that grows an if/else chain by one more branch, or a second boolean that must stay in sync with the first.

<!--翻译-->
> 跳过本原则的信号是：一个功能又给 if/else 链增加了一个分支，或者出现第二个必须与第一个保持同步的布尔量。
