# sharpen -- 把任务变深而非变大，并重写提示词

> 先回答四个让任务更深入的问题，再把用户的提示词重写为要求这些内容的新版本。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/sharpen/SKILL.md](../../../skills/sharpen/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

`sharpen` 在不扩大任务范围的前提下让任务更深入：在重写提示词之前，先思考领域顶级专家会怎么做用户没要求的事、他们会从什么原始材料出发、会使用哪些方法和工具、以及除用户和模型之外还有什么能证明结果正确，然后把用户的 prompt 重写为要求这些内容。

### 二、调用方式与触发场景

`disable-model-invocation: true`，通过 `/sharpen` 显式调用。README 说明：它不执行任务，只返回重写后的 prompt；要求 agent 对任何可由实验决定的选择做原型，并基于观察推荐选项，把产品/偏好类选择留给用户。

### 三、核心流程与机制

在重写任务前做四件事：
1. 说出该领域顶级专业人士在此会做、但用户未要求的事。
2. 指出他们会从什么最原始的材料出发，而不是用户已消化好的材料。
3. 指出他们会使用的具体方法和工具。
4. 说出除模型与用户之外，什么能证明结果正确。

然后按上述要求重写用户提示词。重写后的 prompt 必须要求：
- agent 对任何可由实验裁决的选择做原型，并基于观察到的结果推荐选项；
- 产品偏好或偏好类选择（实验无法裁决的）留给用户决定。

### 四、关键设计思想与规则

- **deeper not bigger**：强调深度而非范围膨胀。
- **四条抓手**：专家额外行动、原始材料、方法工具、外部正确性证明。
- **实验可裁决 vs 偏好选择**：可实验验证的让 agent 原型并推荐，不可实验的产品偏好交还用户。
- **只改写提示词，不执行任务**：职责严格限定。

### 五、文件构成

仅 `SKILL.md` 一个文件，包含 frontmatter 与四步流程及重写要求。

### 六、与其他 Agent/Skill 的关系

- README 说明 `/sharpen` 只返回重写后的 prompt，不执行任务。
- 源文件未显式引用其他 skill；与 `reframe` 同属提示词/描述增强类。

### 七、使用注意 / 局限

- 输出是改写后的提示词而非任务成果。
- 依赖用户原提示词；若原任务本身模糊，先可能需要 reframe。
- 显式调用，不自动触发。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: sharpen
description: "Make a task deeper, not bigger, then rewrite the prompt. Use for /sharpen."
disable-model-invocation: true
---
```
<!--翻译-->
```yaml
---
name: sharpen
description: "让任务更深，而不是更大，然后重写提示词。用于 /sharpen。"
disable-model-invocation: true
---
```

---

<!--原文-->
> I want a deeper version of this task, not a bigger one.
<!--翻译-->
> 我要的是这个任务更深的版本，而不是更大的版本。

---

<!--原文-->
> Before rewriting it, do four things:
<!--翻译-->
> 在重写它之前，先做四件事：

---

<!--原文-->
> 1. Say what a top professional in this field would do here that I'm not asking for.
<!--翻译-->
> 1. 说出该领域的顶级专业人士在这里会做、而我没有要求的事。

---

<!--原文-->
> 2. Name the rawest material they would start from instead of what has already been digested for me.
<!--翻译-->
> 2. 指出他们会从什么最原始的材料开始，而不是我已被消化好的材料。

---

<!--原文-->
> 3. Name the specific methods and tools they would use.
<!--翻译-->
> 3. 指出他们会使用的具体方法和工具。

---

<!--原文-->
> 4. Say what, other than you or me, would show the result is right.
<!--翻译-->
> 4. 说出除了你或我之外，什么能表明结果是正确的。

---

<!--原文-->
> Then rewrite my prompt to ask for exactly that.
<!--翻译-->
> 然后重写我的提示词，要求恰好就是这些。

---

<!--原文-->
> Have the rewritten prompt ask the agent to prototype any choice an experiment can settle and recommend an option based on what it observed.
<!--翻译-->
> 让重写后的提示词要求 agent 对任何可由实验裁决的选择做原型，并基于其观察结果推荐选项。

---

<!--原文-->
> Leave product or preference choices that no experiment can settle for me to make.
<!--翻译-->
> 把任何实验都无法裁决的产品或偏好选择留给我来决定。
