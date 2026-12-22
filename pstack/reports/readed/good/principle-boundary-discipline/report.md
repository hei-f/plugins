# principle-boundary-discipline -- 系统边界纪律

> 在系统边界集中做校验、类型收窄与错误处理，内部信任类型，业务逻辑保持为纯函数。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [skills/principle-boundary-discipline/SKILL.md](../../../skills/principle-boundary-discipline/SKILL.md) |
| 类型 | Principle Skill（architecture 组） |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本 skill 定义系统边界处的校验与类型纪律：只在数据跨越系统边界时进行校验、类型收窄和错误处理；内部信任类型、不重复校验；业务逻辑放在不依赖框架的纯函数中，调用它们的“壳（shell）”保持很薄。

### 二、调用方式与触发场景

- `disable-model-invocation: true`，用户显式调用 `/principle-boundary-discipline`；`poteto-mode` 内联索引引用该原则。
- 触发场景：接入校验、错误处理或框架适配器（adapter）时。
- 不适用：纯内部逻辑改动且没有新的数据边界时，不应伴随新校验。

### 三、核心流程与机制

1. 在数据跨系统边界处（CLI 参数、配置文件、外部 API、网络）做校验、类型收窄和错误处理。
2. 进入内部后信任类型：不做重复校验，不做多余的空值检查（nil checks）。
3. 在边界把原始数据解析（parse）为领域类型，避免传输类型与框架类型出现在公共接口表面。
4. 业务逻辑放在无框架依赖的纯函数中，调用它们的壳保持精简。
5. 两个自检问题：
   - 数据此刻是否真的在跨越边界？若不是，则该校验是多余的。
   - 这段逻辑能否成为壳只负责调用的纯函数？若能，就提取出来。

### 四、关键设计思想与规则

- 校验集中在边界，避免内部防御性代码扩散。
- 领域类型替代原始/传输类型，隔离外部表示。
- 纯函数承载业务逻辑，框架适配器保持薄壳。
- 两项自检把原则变成可当场判断的问题。

### 五、文件构成

仅 `SKILL.md`：frontmatter、标题、一段正文规则、一段“两个测试”自检。

### 六、与其他 Agent/Skill 的关系

- 依据 README，本 skill 属于 architecture 组；principle 由 `poteto-mode` 内联索引，独立文件供按名称引用。
- 源文件未提及其它 skill 或 agent。

### 七、使用注意 / 局限

- “信任内部类型”建立在边界处已完成解析和类型收窄的前提下。
- 需与 `type-system-discipline` 等原则配合理解（README 同组并列列出，源文件未直接引用）。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
> ---
> name: principle-boundary-discipline
> description: "Apply when wiring validation, error handling, or framework adapters. Concentrate guards at system boundaries (CLI, config, network, external APIs); trust internal types and keep business logic in pure functions."
> disable-model-invocation: true
> ---

<!--翻译-->
> ---
> name: principle-boundary-discipline
> description: "当接入校验、错误处理或框架适配器时应用。把守卫集中在系统边界（CLI、配置、网络、外部 API）；信任内部类型，并将业务逻辑保持在纯函数中。"
> disable-model-invocation: true
> ---

---

<!--原文-->
> # Boundary Discipline

<!--翻译-->
> # 边界纪律

---

<!--原文-->
> Validate, narrow types, and handle errors where data crosses a system boundary (CLI args, config files, external APIs, network).

<!--翻译-->
> 在数据跨越系统边界的地方（CLI 参数、配置文件、外部 API、网络）进行校验、收窄类型并处理错误。

---

<!--原文-->
> Inside, trust the types: no re-validation and no redundant nil checks.

<!--翻译-->
> 在内部，信任类型：不做重复校验，也不做多余的空值检查。

---

<!--原文-->
> Parse raw data into domain types at the boundary, and keep transport and framework types out of the public surface.

<!--翻译-->
> 在边界处将原始数据解析为领域类型，并将传输类型和框架类型排除在公共接口表面之外。

---

<!--原文-->
> Business logic lives in pure functions with no framework dependencies.

<!--翻译-->
> 业务逻辑存在于不依赖框架的纯函数中。

---

<!--原文-->
> The shell that calls them is thin.

<!--翻译-->
> 调用它们的壳保持精简。

---

<!--原文-->
> Two tests.

<!--翻译-->
> 两个测试。

---

<!--原文-->
> Is this data crossing a boundary right now?

<!--翻译-->
> 这份数据此刻是否正在跨越边界？

---

<!--原文-->
> If not, the validation is redundant.

<!--翻译-->
> 如果不是，则该校验是多余的。

---

<!--原文-->
> Can this be a pure function the shell just calls?

<!--翻译-->
> 这能否成为一个由壳直接调用的纯函数？

---

<!--原文-->
> If yes, extract it.

<!--翻译-->
> 如果可以，就将它提取出来。
