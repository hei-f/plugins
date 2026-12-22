# in-your-own-words -- 复述用户目标与要解决的问题

> 用自己的话复述你所理解的用户目标和其试图解决的问题。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/in-your-own-words/SKILL.md](../../../skills/in-your-own-words/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

`in-your-own-words` 要求模型复述其对用户目标和用户试图解决问题的理解。它是一个用于对齐意图的极简 skill。

### 二、调用方式与触发场景

`disable-model-invocation: true`，通过 `/in-your-own-words` 显式调用。README 描述：你希望在 agent 开始前，先让它回放你的目标与问题（play back your goal and the problem）。

### 三、核心流程与机制

仅一条指令：用自己的话复述你认为用户的目标是什么、以及用户试图解决什么问题。

### 四、关键设计思想与规则

- **意图对齐**：在动手前暴露理解偏差，让用户纠正。
- **极简**：不规定输出模板，只规定复述对象（goal + problem）。
- **被其他 skill 复用**：用于表达/确认意图。

### 五、文件构成

仅 `SKILL.md`，共 7 行（frontmatter 加一行正文）。

### 六、与其他 Agent/Skill 的关系

- 被 **interrogate** skill 引用：在其 Frame 阶段用本 skill 陈述意图（intent）。
- README 说明 `/in-your-own-words` 让 agent 在开始前回放目标与问题。

### 七、使用注意 / 局限

- 输出仅为复述，不执行后续任务。
- 没有格式约束，可能因模型自由发挥而不一致。
- 显式调用，不自动触发。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: in-your-own-words
description: "Restate in your own words what you think the user's goals are and what problem they're trying to solve. Use for /in-your-own-words."
disable-model-invocation: true
---
```
<!--翻译-->
```yaml
---
name: in-your-own-words
description: "用你自己的话复述你认为用户的目标是什么、以及他们试图解决什么问题。用于 /in-your-own-words。"
disable-model-invocation: true
---
```

---

<!--原文-->
> Restate in your own words what you think the user's goals are and what problem they're trying to solve.
<!--翻译-->
> 用你自己的话复述你认为用户的目标是什么，以及他们试图解决什么问题。
