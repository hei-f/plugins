# reframe -- 用领域术语重构用户的问题与描述

> 从用户自己的文件和描述出发，教给用户所在领域的专家术语，借用相邻领域的词汇，再用新词重写其描述。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/reframe/SKILL.md](../../../skills/reframe/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

`reframe` 帮助用户找到准确的专业词汇来描述自己正在构建的东西。它从用户自己的文件、代码和描述出发（而非摘要），在用户无法清楚命名时先列出可能的问题形态，再教授专家术语、引入相邻领域术语，最后用新词重写用户的描述。

### 二、调用方式与触发场景

`disable-model-invocation: true`，通过 `/reframe` 显式调用。README 说明其适用场景：用户说不出自己在构建什么、因而无法清晰地向 agent 提出需求时。

### 三、核心流程与机制

1. **从原始材料出发**：从用户自己的文件、代码和描述开始，不用摘要。
2. **歧义处理**：如果描述可能指多个问题，先列出 2 到 3 个候选问题，每个配一个命名术语和可区分彼此的征兆（sign），然后教最可能的那一个并说明选择理由。
3. **四步教学**
   - 给出 8 到 12 个术语，按"对最终要构建什么的影响程度"排序。每个术语包括：词与一句平白定义、它对应描述中的哪部分、一个真实使用该术语的项目/论文/系统及链接、以及它让用户能向 agent 提出什么请求。
   - 挑 2 到 3 个用其他名称解决同类问题的相邻领域：说明哪些可迁移、类比在何处失效、哪些术语可以带回来。
   - 说出用户没提到但应该关心的事项。
   - 用这些新词重写用户的描述。
4. **链接核验**：打开每个链接，确认其确实以该含义使用该术语；无法确认的引用删掉。不写填充内容。

### 四、关键设计思想与规则

- **基于用户真实材料**：避免对摘要做二次抽象而失真。
- **术语按影响力排序**：优先那些会改变实现方向的词，而非泛泛的概念。
- **跨领域类比要标注失效点**：说明类比边界，防止误用。
- **每个术语给可读请求**：术语最终服务于让用户能更好地点拨 agent。
- **链接必须打开核验**：可证伪的引用，不能确认就删。
- **反填充**：明确 "No padding"。

### 五、文件构成

仅 `SKILL.md` 一个文件，包含 frontmatter 与四条流程规则。

### 六、与其他 Agent/Skill 的关系

- README 将 `/reframe` 列为用户显式调用的描述辅助 skill；源文件未显式引用其他 skill。
- 与 `sharpen` 类似都是提示词优化类 skill，但 `sharpen` 重写任务提示词，`reframe` 侧重术语与问题框架。

### 七、使用注意 / 局限

- 需要用户提供自身文件或描述作为输入。
- 术语与引用质量依赖模型检索与核验能力，链接必须实际打开确认。
- 只显式调用，不会自动触发。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: reframe
description: "Teach the expert words for what the operator is building, borrow words from neighboring fields that solved the same problem, then rewrite their description with them. Use for /reframe."
disable-model-invocation: true
---
```
<!--翻译-->
```yaml
---
name: reframe
description: "教给操作者描述其正在构建之物的专家词汇，借用解决过同类问题的相邻领域的词汇，然后用这些词重写他们的描述。用于 /reframe。"
disable-model-invocation: true
---
```

---

<!--原文-->
> Teach the operator the expert words for what they are building.
<!--翻译-->
> 教给操作者描述其正在构建之物的专家词汇。

---

<!--原文-->
> Start from their own files, code and description, not a summary.
<!--翻译-->
> 从他们自己的文件、代码和描述开始，而不是从摘要开始。

---

<!--原文-->
> If their description could name more than one problem, first list the two or three problems it could be, each with the one term that names it and the sign that would tell it apart from the others.
<!--翻译-->
> 如果他们的描述可能指代不止一个问题，先列出它可能是的两三个问题，每个配一个命名它的术语，以及能把它与其他问题区分开的征兆。

---

<!--原文-->
> Then teach the words for the most likely one and say why you picked it.
<!--翻译-->
> 然后教授最可能那个问题对应的词汇，并说明你为何选择它。

---

<!--原文-->
> 1. Give 8 to 12 terms, ranked by how much each would change what gets built. For each, give the word and its meaning in one plain sentence, the part of their description it names, one real project, paper or system that uses it that way, with a link, and what it lets them ask an agent for.
<!--翻译-->
> 1. 给出 8 到 12 个术语，按每个术语对最终构建产物的改变程度排序。对每个术语给出：词与用一句平白的话表述的含义、它命名了他们描述中的哪一部分、一个以该方式使用它的真实项目/论文/系统（带链接）、以及它让用户能向 agent 请求什么。

---

<!--原文-->
> 2. Pick 2 or 3 neighboring fields that solved the same shape of problem under other names. For each, say what carries over, where the analogy breaks, and which terms come back.
<!--翻译-->
> 2. 挑选 2 或 3 个以其他名称解决过同形问题的相邻领域。对每个领域，说明什么可以迁移、类比在哪里失效、以及哪些术语可以带回来。

---

<!--原文-->
> 3. Name what they didn't mention but should care about.
<!--翻译-->
> 3. 指出他们没提到但应该关心的事项。

---

<!--原文-->
> 4. Rewrite their description with the new words.
<!--翻译-->
> 4. 用新词重写他们的描述。

---

<!--原文-->
> Open every link and confirm it uses the term that way.
<!--翻译-->
> 打开每个链接，确认它确实以该方式使用该术语。

---

<!--原文-->
> Cut any citation you can't confirm.
<!--翻译-->
> 删掉任何你无法确认的引用。

---

<!--原文-->
> No padding.
<!--翻译-->
> 不写填充内容。
