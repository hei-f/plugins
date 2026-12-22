# principle-exhaust-the-design-space -- 穷尽设计空间

> 面对没有先例的新交互或架构决策时，先做 2-3 个竞争原型并排比较，再提交方案。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [skills/principle-exhaust-the-design-space/SKILL.md](../../../skills/principle-exhaust-the-design-space/SKILL.md) |
| 类型 | Principle Skill（core 组） |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本 skill 要求在设计决策前穷尽设计空间：构建 2-3 个竞争原型并排比较后再确定方案。核心规则写在 frontmatter 的 description 中，正文补充说明它对“依赖感觉而非逻辑”的产品设计决策同样适用。

### 二、调用方式与触发场景

- `disable-model-invocation: true`，用户显式调用 `/principle-exhaust-the-design-space`；`poteto-mode` 内联索引引用该原则。
- 触发场景：面对代码库中没有先例的新 UI 交互或架构决策；以及用户体验依赖“感觉”而非逻辑的产品设计决策。
- 不适用：已有明确先例、可直接沿用现有模式的问题。

### 三、核心流程与机制

1. 识别无先例的新交互/架构决策。
2. 构建 2-3 个竞争原型。
3. 并排比较，再提交选择。
4. 产品设计决策同样适用，即便其质量取决于体验感觉而非逻辑论证。

### 四、关键设计思想与规则

- 用并行原型代替在单一方案上过早投入。
- 把“体验感觉类”产品决策也纳入设计空间探索范围。
- 源文件非常精简，规则集中于 description，正文只有一条扩展适用范围。

### 五、文件构成

仅 `SKILL.md`：frontmatter、标题、一句补充正文。

### 六、与其他 Agent/Skill 的关系

- 依据 README，本 skill 属 core 组，principle 由 `poteto-mode` 内联索引，独立文件供按名称引用。
- 源文件未提及其它 skill/agent。

### 七、使用注意 / 局限

- 正文未重复“2-3 个原型”规则，阅读时需结合 description。
- 原型数量为一个指导范围（2-3 个），未给具体实现工具或验收标准。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
> ---
> name: principle-exhaust-the-design-space
> description: "Apply when facing a novel UI interaction or architectural decision with no precedent in the codebase. Build 2-3 competing prototypes and compare side by side before committing."
> disable-model-invocation: true
> ---

<!--翻译-->
> ---
> name: principle-exhaust-the-design-space
> description: "当面对代码库中没有先例的新 UI 交互或架构决策时应用。在提交之前构建 2-3 个竞争原型并并排比较。"
> disable-model-invocation: true
> ---

---

<!--原文-->
> # Exhaust the Design Space

<!--翻译-->
> # 穷尽设计空间

---

<!--原文-->
> It also applies to product design decisions where user experience depends on feel, not logic.

<!--翻译-->
> 它也适用于用户体验取决于感觉而非逻辑的产品设计决策。
