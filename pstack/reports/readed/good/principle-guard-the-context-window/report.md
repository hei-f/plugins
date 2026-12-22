# principle-guard-the-context-window -- 守护上下文窗口

> 把批量内容交给子代理，主线程只保留摘要而不是原始载荷。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [skills/principle-guard-the-context-window/SKILL.md](../../../skills/principle-guard-the-context-window/SKILL.md) |
| 类型 | Principle Skill（delegation 组） |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本 skill 关注上下文窗口管理：上下文溢出会降低推理质量、产生压缩伪影并中断进展。核心模式是规划阶段规模并限制范围，把批量工作路由给子代理，主线程保留摘要而非原始载荷。

### 二、调用方式与触发场景

- `disable-model-invocation: true`，用户显式调用 `/principle-guard-the-context-window`；`poteto-mode` 内联索引引用该原则。
- 触发场景：上下文正在被填满时，例如大输出、长文件、重复读取、扇出规划。

### 三、核心流程与机制

1. 说明原因（Why）：上下文溢出会劣化推理质量、造成压缩伪影、使进展停滞。
2. Pattern 中列出一条规则：**规划阶段规模并限制范围**——限制每阶段文件数、设置轮次预算（turn budgets）、计入机制开销（mechanism costs）。
3. frontmatter 的 description 补充总体模式：批量路由给子代理，主线程保留摘要而非原始载荷。

### 四、关键设计思想与规则

- 明确把上下文窗口当作需要主动管理的有限资源。
- 通过阶段划分、文件数上限、turn 预算与机制开销核算控制占用。
- 主线程与子代理分工：原始大块信息留在子代理，主线程只消费摘要。

### 五、文件构成

仅 `SKILL.md`：frontmatter、标题、Why 段落、Pattern 标题与一条规则要点。源文件此处只有一条要点，正文较简短。

### 六、与其他 Agent/Skill 的关系

- 依据 README，本 skill 属 delegation 组，principle 由 `poteto-mode` 内联索引，独立文件供按名称引用。
- 源文件未点名具体子代理或其它 skill。

### 七、使用注意 / 局限

- 源文件正文仅列出一条 Pattern 要点，关于“路由给子代理”的完整表述位于 description 中。
- 未给出具体阈值（文件数、token 预算等），需按任务设定。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
> ---
> name: principle-guard-the-context-window
> description: "Apply when context is filling up: large outputs, long files, repeated reads, fan-out planning. Route bulk to subagents; keep summaries in the main thread, not raw payloads."
> disable-model-invocation: true
> ---

<!--翻译-->
> ---
> name: principle-guard-the-context-window
> description: "当上下文正在被填满时应用：大输出、长文件、重复读取、扇出规划。把批量内容路由给子代理；主线程保留摘要，而不是原始载荷。"
> disable-model-invocation: true
> ---

---

<!--原文-->
> # Guard the Context Window

<!--翻译-->
> # 守护上下文窗口

---

<!--原文-->
> **Why:** Context overflow degrades reasoning quality, creates compression artifacts, and halts progress.

<!--翻译-->
> **原因：** 上下文溢出会降低推理质量、产生压缩伪影，并使进展停滞。

---

<!--原文-->
> **Pattern:**

<!--翻译-->
> **模式：**

---

<!--原文-->
> - **Size phases and cap scope.** Limit files per phase, set turn budgets, account for mechanism costs.

<!--翻译-->
> - **规划阶段规模并限制范围。** 限制每阶段的文件数量，设置轮次预算，并计入机制开销。
