# principle-build-the-lever -- 构建杠杆工具

> 对任何非琐碎工作，构建能完成或证明它的工具，而不是手工操作。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [skills/principle-build-the-lever/SKILL.md](../../../skills/principle-build-the-lever/SKILL.md) |
| 类型 | Principle Skill（core 组） |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本 skill 要求把非琐碎工作转化为可重跑的工具产物（codemod、脚本、生成器或交给子代理遵循的 skill），而不是手工完成。判定标准是“是否琐碎（triviality）”，不是“是否重复”。工具本身是评审者可以重新运行的产物。

### 二、调用方式与触发场景

- `disable-model-invocation: true`，用户显式调用 `/principle-build-the-lever`；`poteto-mode` 内联索引引用该原则。
- 触发场景：任何非同琐碎的工作，不仅是大批量工作，还包括编辑、迁移、分析、检查。
- 仅适用于简单的一两处明显编辑时可跳过工具。

### 三、核心流程与机制

1. 手工完成第一个单元，然后构建工具并在该单元上重跑以证明工具正确；工具必须可安全重跑。
2. 确定性工具优于扇出（fan-out）；若必须扇出，把做法（recipe）、验证契约（verification contract）与围栏（fences）写成一个委托者只读、不可编辑的 skill。
3. 应用该原则必然产生文件：diff 中没有脚本、codemod、生成器或委托 skill 就说明没应用。工作生命周期超过会话时提交该工具。
4. 构建能完成或证明该工作的最小脚本，绝不构建框架。

### 四、关键设计思想与规则

- 门槛是琐碎程度而非重复次数，防止以“只做一次”为由跳过工具化。
- 先手工做首单元再构建工具并重跑验证，保证工具与原结果一致。
- 扇出时用不可变 skill 固定配方和验证约定，减少漂移。
- 强调产物落盘与可提交，避免口头宣称“已应用”。
- 反对过度工程：最小脚本而不是框架。

### 五、文件构成

仅 `SKILL.md`：frontmatter、标题、一段规则与四条要点。

### 六、与其他 Agent/Skill 的关系

- 依据 README，本 skill 属 core 组，principle 由 `poteto-mode` 内联索引，独立文件供按名称引用。
- 源文件提到子代理（delegates）与 delegate skill，但未点名具体 agent/skill。

### 七、使用注意 / 局限

- 明确列出例外：只有少量明显的编辑时跳过工具。
- 工具应安全可重跑，否则验证结论不可信。
- 构建最小脚本，不要把工具做成框架。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
> ---
> name: principle-build-the-lever
> description: "Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks. Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand. The tool is the artifact a reviewer can rerun."
> disable-model-invocation: true
> ---

<!--翻译-->
> ---
> name: principle-build-the-lever
> description: "适用于任何非同琐碎的工作，而不只是批量工作：编辑、迁移、分析、检查。构建完成或证明该工作的工具（codemod、脚本、生成器或你的子代理遵循的 skill），而不是手工操作。工具是评审者可以重新运行的产物。"
> disable-model-invocation: true
> ---

---

<!--原文-->
> # Build the Lever

<!--翻译-->
> # 构建杠杆

---

<!--原文-->
> When the work isn't trivial, build the tool that does it (a codemod, script, generator, or rerunnable check) instead of doing it by hand.

<!--翻译-->
> 当工作并非琐碎时，构建完成它的工具（codemod、脚本、生成器或可重跑的检查），而不是手工去做。

---

<!--原文-->
> The bar is triviality, not repetition.

<!--翻译-->
> 门槛是琐碎程度，而不是重复次数。

---

<!--原文-->
> Skip the tool only for a couple of obvious edits.

<!--翻译-->
> 只有少数几处明显的编辑才跳过工具。

---

<!--原文-->
> - Do the first unit by hand, then build the tool and prove it by rerunning it on that unit. Make it safe to rerun.

<!--翻译-->
> - 手工完成第一个单元，然后构建工具，并在该单元上重跑以证明它。让它可安全重跑。

---

<!--原文-->
> - A deterministic tool beats fan-out. When you do fan out, write the recipe, the verification contract, and the fences as one skill the delegates read and cannot edit.

<!--翻译-->
> - 确定性工具优于扇出。当你确实要扇出时，把做法、验证契约和围栏写成一个委托者只能读取、不能编辑的 skill。

---

<!--原文-->
> - Applying this produces a file. No script, codemod, generator, or delegate skill in the diff means you didn't apply it. Commit it when the work outlives the session.

<!--翻译-->
> - 应用本原则会产生一个文件。diff 中没有脚本、codemod、生成器或委托 skill，就意味着你没有应用它。当工作生命周期超过本次会话时，提交它。

---

<!--原文-->
> - Build the smallest script that does or proves the job, never a framework.

<!--翻译-->
> - 构建能完成或证明该工作的最小脚本，绝不要构建框架。
