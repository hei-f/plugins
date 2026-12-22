# principle-type-system-discipline -- 类型系统纪律

> 让编译器拒绝非法状态、错配的原始类型与未处理的联合分支。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/principle-type-system-discipline/SKILL.md](../../../skills/principle-type-system-discipline/SKILL.md) |
| 类型 | Principle Skill |
| 调用方式 | 用户显式调用（user-invoked；`disable-model-invocation: true`，模型不可自动触发，由其它技能或用户按名称引用） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本原则属于 pstack 的 architecture 组。它要求让编译器拒绝不可能的状态、错配的原始类型（mismatched primitives）和未处理的变体（unhandled variants），把正确性约束提前到类型系统层面。

### 二、调用方式与触发场景

frontmatter 中 `disable-model-invocation: true`，由用户或其它技能按名称引用（`poteto-mode` 索引；`typescript-best-practices` 技能引用它）。

触发场景（`description`）：设计类型、审查函数签名，或在任何静态类型语言中编写代码时。

### 三、核心流程与机制

四条核心规则：
1. **为语义化原始类型打品牌（brand）**：如果两个参数共享同一原始类型但含义不同，给各自独立类型；在创建时校验一次（validate once at creation）。
2. **外部数据在被解析前是未类型化的**：JSON、RPC payloads、CLI 参数、配置、环境变量和数据库行都要经过边界处的 parse 函数，返回类型化模型。
3. **从权威 schema 派生类型**：当某个 schema 文件拥有某个形状（shape）时，从它派生类型，而不是手写一个平行的类型。
4. **穷尽变体**：标题句要求编译器拒绝未处理的 variant（由首句 “unhandled variants” 体现）。
5. **TypeScript 语法**：参考 **typescript-best-practices** 技能。

### 四、关键设计思想与规则

- 用品牌类型区分同底层类型不同语义的值，并在构造点一次性校验。
- 边界解析（parse at boundary）是外部未类型数据进入类型世界的唯一入口。
- 避免 schema 与手写类型双份维护（derive, don't hand-roll）。
- 与 `principle-boundary-discipline`（边界校验、内部信任类型）思想一致，但源文件未直接引用它。

### 五、文件构成

仅包含 `SKILL.md`，无子文件。正文由首句总纲、三条列项规则和一条指向 `typescript-best-practices` 的参考组成。

### 六、与其他 Agent/Skill 的关系

- 被 pstack `README.md` principles 表与 `docs/guide/08-principles.md` 收录，归入 architecture 组。
- 在 `skills/typescript-best-practices/SKILL.md` 与 `skills/typescript-best-practices/references/patterns.md` 中被引用；源文件显式指向该技能获取 TypeScript 语法细节。
- `poteto-mode` 索引收录；README 说明 `/typescript-best-practices` 将该原则落到语法层。
- 与 `principle-model-the-domain` 均有“非法状态不可表示”的思想，但源文件未显式交叉引用。

### 七、使用注意 / 局限

- 面向静态类型语言；对动态类型语言需要其它纪律或运行时校验替代。
- 源文件只给出规则名称，不包含具体语法示例（交给 `typescript-best-practices`）。
- 品牌类型与边界解析的落地方式因语言而异。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: principle-type-system-discipline
description: "Apply when designing types, reviewing a function signature, or writing code in any statically-typed language. Make illegal states unrepresentable, brand semantic primitives, parse external data at boundaries, exhaust variants, derive from authoritative schemas."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: principle-type-system-discipline
description: "在设计类型、审查函数签名，或在任何静态类型语言中编写代码时应用。让非法状态不可表示、为语义化原始类型打品牌、在边界解析外部数据、穷尽所有变体、从权威 schema 派生类型。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Type System Discipline

<!--翻译-->
> # 类型系统纪律

---

<!--原文-->
> Make the compiler reject impossible states, mismatched primitives, and unhandled variants.

<!--翻译-->
> 让编译器拒绝不可能的状态、错配的原始类型和未处理的变体。

---

<!--原文-->
> - **Brand semantic primitives.** If two arguments share a primitive type but mean different things, give each its own type. Validate once at creation.

<!--翻译-->
> - **为语义化原始类型打品牌。** 如果两个参数共享同一原始类型但含义不同，给各自独立的类型。在创建时校验一次。

---

<!--原文-->
> - **External data is untyped until parsed.** JSON, RPC payloads, CLI args, config, environment variables, and database rows go through a parse function at the boundary that returns the typed model.

<!--翻译-->
> - **外部数据在被解析前是未类型化的。** JSON、RPC payload、CLI 参数、配置、环境变量和数据库行都要经过边界处的 parse 函数，该函数返回类型化模型。

---

<!--原文-->
> - **Derive types from authoritative schemas.** When a schema file owns a shape, derive the type from it instead of hand-rolling a parallel one.

<!--翻译-->
> - **从权威 schema 派生类型。** 当某个 schema 文件拥有某个形状时，从它派生类型，而不是手工编写一个平行的类型。

---

<!--原文-->
> For TypeScript syntax, see the **typescript-best-practices** skill.

<!--翻译-->
> 关于 TypeScript 语法，参见 **typescript-best-practices** 技能。
