# principle-migrate-callers-then-delete-legacy-apis -- 迁移调用方后删除旧 API

> 引入新内部 API 时，在同一波改动中迁移所有调用方并删除旧 API，不保留兼容层。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md](../../../skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) |
| 类型 | Principle Skill |
| 调用方式 | 用户显式调用（user-invoked；`disable-model-invocation: true`，模型不可自动触发，由其它技能或用户按名称引用） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本原则属于 pstack 的 architecture 组。它解决的是内部 API 演进时的兼容层遗留问题：当引入新内部 API 而旧调用方仍然存在时，应当一次性完成调用方迁移和旧 API 删除，而不是维护一层向后兼容层。其核心定位是“同一波迁移调用方并删除旧 API”。

### 二、调用方式与触发场景

frontmatter 中 `disable-model-invocation: true`，属于 principle skill，由用户或其它技能（如 `poteto-mode` 索引、`refactoring` 剧本）按名称引用；pstack 文档说明 principles 不是直接调用的，而是用名称来引导 agent。

适用触发场景（`description` 与 “When this applies”）：引入新的内部 API、且旧调用方仍存在时。

明确适用条件：
- 没有外部用户依赖向后兼容。
- 项目可以承受协调一致的破坏性变更（coordinated breaking changes）。
- 新 API 属于某次简化或重构（simplification or refactor）计划的一部分。

不适用时（如存在外部兼容承诺）该原则未覆盖替代方案，需结合项目实际判断。

### 三、核心流程与机制

源文件给出两条规则性要求：

1. **在同一波中迁移后删除**：迁移调用方并删除旧 API 发生在同一波改动中，而不是保留兼容层（compatibility layers）。对应 README 表中的规则描述：“Migrate callers and delete the old API in the same wave instead of preserving compatibility layers.”
2. **更新测试契约**：更新测试以断言新的契约（new contract），并删除那些只保护重构前实现细节的测试。

### 四、关键设计思想与规则

- 反对长期存在的遗留 API 与兼容层，避免临时兼容代码固化为长期债务。
- 强调测试跟随新契约，而非继续保护旧实现的细节。
- 以“无外部兼容约束 + 可协调破坏性变更”为前提，避免在真正有外部消费者时误用。

### 五、文件构成

仅包含 `SKILL.md`，无子文件、脚本或引用文件。正文极短，由 frontmatter、标题、一条测试规则和 “When this applies” 三条适用条件组成。

### 六、与其他 Agent/Skill 的关系

- 被 `poteto-mode` 的 principles 索引收录，在任务开始时按需应用（依据 pstack `README.md` 与 `docs/guide/08-principles.md`）。
- 在 `poteto-mode` 的 `playbooks/refactoring.md` 中被引用。
- 与同组 architecture 原则（如 `principle-outcome-oriented-execution`、`principle-separate-before-serializing-shared-state`）并列，但源文件未显式交叉引用其它原则。
- 依据 `README.md`，独立文件存在是为了便于其它技能按名称引用某个原则。

### 七、使用注意 / 局限

- 严格依赖“没有外部用户依赖向后兼容”的前提；有外部 API 消费者时不能直接套用。
- 需要项目能承受同一波内的协调破坏性改动。
- 源文件未提供具体迁移步骤、回滚策略或兼容窗口的设计指南，仅给出原则与适用条件。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: principle-migrate-callers-then-delete-legacy-apis
description: "Apply when introducing a new internal API while old callers still exist. Migrate callers and delete the old API in the same wave instead of preserving compatibility layers."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: principle-migrate-callers-then-delete-legacy-apis
description: "在引入新的内部 API 而旧调用方仍然存在时应用。在同一波改动中迁移调用方并删除旧 API，而不是保留兼容层。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Migrate Callers Then Delete Legacy APIs

<!--翻译-->
> # 迁移调用方后删除旧 API

---

<!--原文-->
> - Update tests to assert the new contract, and delete tests that only protect pre-refactor implementation details

<!--翻译-->
> - 更新测试以断言新契约，并删除仅保护重构前实现细节的测试

---

<!--原文-->
> **When this applies:**

<!--翻译-->
> **适用情况：**

---

<!--原文-->
> - No external users depend on backward compatibility

<!--翻译-->
> - 没有外部用户依赖向后兼容

---

<!--原文-->
> - The project can absorb coordinated breaking changes

<!--翻译-->
> - 项目可以承受协调一致的破坏性变更

---

<!--原文-->
> - The new API is part of a simplification or refactor initiative

<!--翻译-->
> - 新 API 属于某项简化或重构计划的一部分
