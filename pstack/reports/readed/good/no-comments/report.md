# no-comments -- 清除注释并处理约束性注释

> 派生 Comment Sicko 审查并清除无价值注释，修复被接受的发现，并对“存在约束”的注释提供代码化编码方案。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/no-comments/SKILL.md](../../../skills/no-comments/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

no-comments 用于在代码评审前清理注释：派生只读的 Comment Sicko 子代理审视注释并产出报告与 diff，skill 负责审查其报告、过滤误报或不合法改动、实施根因修复，并把“不要删除”等约束性注释转化为类型、运行时、测试或 CI lint 等可执行强制手段（或按规则删除并上报）。

### 二、调用方式与触发场景

- frontmatter `disable-model-invocation: true`，只能用户显式调用。
- description：派生 Comment Sicko，修复被接受的 findings，并为声称的约束提供编码方案。
- README：`/no-comments` 用于评审前剥离注释；通常通过 `/no-comments` 调用 Comment Sicko，而不是直接调用。
- 适用范围：调用者指定的文件或 diff，否则使用当前工作树相对 base 分支（默认 `main`）的 diff（含 working tree）。

### 三、核心流程与机制

1. **派生 Comment Sicko**
   - 用 `Task`、`subagent_type: "comment-sicko"` 派生，传入 scope。
   - 按 **poteto-mode** skill 的 Subagents 小节为该任务选择子代理推理等级。
   - 不要复述 Comment Sicko 自身的规则（避免重复/覆盖）。
   - 采用 Comment Sicko 的新鲜视角（defer to its fresh perspective）。
2. **审查报告与 diff（Reject / Accept 判定）**
   - 检查报告和 diff，拒绝以下情况：修改应用代码、范围越界（scope escapes）、删除被异常保护的注释、理由陈述错误的 `MUST KILL`、以及把有意保留的代码标记为有罪（guilty）的 flag。
   - 针对 “our-code surprises”（我们代码中的意外）的 reshape flag 仍可操作（stay actionable）；不要恢复这些注释。
   - 一条 keep 只有证明它针对的是“我们无法改变的东西”才成立。
   - 审计遗漏的作用域内 lint 与 TypeScript suppression；正确性或安全相关的 suppression 仍是可操作的 `MUST KILL`。
   - 只有给出确切异常（exact exceptions）和作用域证明（scoped proof）时，才恢复被删除注释。
   - 接受单薄的 `IMPORTANT` 或 `do not remove` 的 kill/keep 之前，追溯其符号或对其运行 `/why`。
   - kill 有歧义时不恢复；keep 被反驳或仍有歧义时删除。
   - 拒绝报告时：回退并以点名失败原因的方式重跑一次。第二次仍被拒绝则上报为 open，并判定 `/no-comments` 失败（fail）。
3. **简单修复与架构**
   - 简单的 accepted flag 直接修：删死路径、删参数、改用真实 API。
   - 若某修复需要设计形态，对 accepted 集合及周边代码运行一次 `/architect`，停在 sketch；架构只负责定形，Step 4 负责实现。
4. **实现最小根因修复**
   - 在 scope 内实施最小的根因修复，移除所有被点名的 workaround。
   - 若根因在 scope 外：落地 scope 内最小修复，其余上报为 open。
   - **principle-fix-root-causes** 和 **principle-redesign-from-first-principles** skill 只指导意图，不授权扩大边界或修复边界外的实例。
   - 绝不加装症状性守卫（symptom guards）。
5. **约束注释处理**
   - 约束注释包括 `do not remove`、`do not change wording`、`talk to X before changing`。
   - 对“我们无法改变的东西”的 keep 保留。
   - 提供最便宜的 scope 内编码方式：类型、运行时检查、测试或 CI lint。
   - 交互模式下等待用户批准；无人值守（unattended）和 eval 需要调用者预先批准。批准则先编码再删除注释；否则删除注释、上报约束为 open，并勾勒 scope 外需要做的工作。
6. **报告**
   - 汇报：删除数量、恢复的注释、重跑情况、architect sketch、修复内容、编码提议、已执行的编码、未强制执行的约束及其它 open 工作。

### 四、关键设计思想与规则

- **新鲜视角与反盲从**：派生独立只读 Comment Sicko 判断注释，主流程不直接复述其规则，但对结果有严格验收标准。
- **保护应用逻辑**：拒绝应用代码修改与范围越界；只处理注释及其编码。
- **证据门槛**：keep 需证明“无法改变”；删除恢复需 exact exceptions + scoped proof；单薄 kill/keep 需追溯符号或 `/why`。
- **有限重试**：仅允许回退重跑一次；二次拒绝即失败并上报。
- **根因与最小改动**：scope 内最小根因修复，不对症状加守卫，不因原则 skill 扩大范围。
- **约束编码化**：优先用类型/runtime/test/CI lint 替代文字约束，且需要批准流程；未批准则删注释并上报，不留下空口约束。
- **安全/正确性 suppression 例外**：这类 suppression 属于必须认真处理的 `MUST KILL` 范围。

### 五、文件构成

仅 `SKILL.md`。依赖外部 agent（`comment-sicko`）与多个 skill/命令（poteto-mode、/architect、/why、principle-fix-root-causes、principle-redesign-from-first-principles），本 skill 无子文件。

### 六、与其他 Agent/Skill 的关系

源文件明确提及：
- **Comment Sicko**（`subagent_type: "comment-sicko"`）：只读注释审查子代理，本 skill 的调用对象；README 说明通常经由 `/no-comments` 调用。
- **poteto-mode** skill：其 Subagents 小节用于选择子代理推理等级；README 指出 `/poteto-mode` 在需要时会运行 `no-comments`。
- **/architect**：当修复需要设计形态时运行一次，产出 sketch。
- **/why**：追溯 `IMPORTANT` / `do not remove` 相关符号历史。
- **principle-fix-root-causes**、**principle-redesign-from-first-principles** 原则 skill：仅指导修复意图，不扩大范围。
- pstack README 的 agent 小节说明 Comment Sicko 是只读评审者，通常通过 `/no-comments` 调用。

### 七、使用注意 / 局限

- 仅用户显式调用。
- 依赖 `comment-sicko` 子代理存在且可用；本 skill 自身不定义其规则。
- 约束编码需要批准：交互模式等待批准，无人值守/eval 需预批准；否则删除注释并上报 open，不做隐式编码。
- 二次拒绝报告即视为 `/no-comments` 失败，流程不允许无限重试。
- 只处理注释与相关最小修复，不授权扩大 scope 修改应用逻辑。
- 若根因在 scope 外，只落地 scope 内最小修复并上报剩余部分。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: no-comments
description: "Spawn Comment Sicko, fix accepted findings, and offer encodings for claimed constraints."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: no-comments
description: "派生 Comment Sicko，修复被接受的发现，并为声称的约束提供编码方案。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # No comments

<!--翻译-->
> # No comments（无注释）

---

<!--原文-->
> Spawn Comment Sicko. Act on accepted findings.

<!--翻译-->
> 派生 Comment Sicko。对已接受的发现采取行动。

---

<!--原文-->
> Defer to Comment Sicko's fresh perspective.

<!--翻译-->
> 尊重 Comment Sicko 的新鲜视角。

---

<!--原文-->
> ## Scope

<!--翻译-->
> ## 范围

---

<!--原文-->
> Use the caller's files or diff. Otherwise use the current diff against the base branch, default `main`, including the working tree.

<!--翻译-->
> 使用调用者指定的文件或 diff。否则使用当前相对 base 分支（默认 `main`）的 diff，包括 working tree。

---

<!--原文-->
> ## Steps

<!--翻译-->
> ## 步骤

---

<!--原文-->
> 1. Spawn `Task` with `subagent_type: "comment-sicko"`. Pass the scope. Pick each subagent's reasoning level for the job, per the Subagents section of the **poteto-mode** skill. Do not restate its rules.

<!--翻译-->
> 1. 用 `subagent_type: "comment-sicko"` 派生 `Task`。传入 scope。按照 **poteto-mode** skill 的 Subagents 小节为该任务选择子代理的推理等级。不要复述它的规则。

---

<!--原文-->
> 2. Inspect its report and diff. Reject application-code edits, scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, and flags that treat kept intentional code as guilty.

<!--翻译-->
> 2. 检查它的报告和 diff。拒绝以下情况：修改应用代码、范围越界（scope escapes）、删除受异常保护的注释、理由陈述错误的 `MUST KILL`，以及把有意保留的代码当作有罪（guilty）的 flag。

---

<!--原文-->
> Reshape flags on our-code surprises stay actionable. Do not restore those comments.

<!--翻译-->
> 针对 our-code surprises（我们代码中的意外）的 reshape flags 仍然可操作。不要恢复那些注释。

---

<!--原文-->
> A keep survives only with proof it is about something we cannot change.

<!--翻译-->
> 一个 keep 只有证明它所针对的是我们无法改变的东西，才能保留下来。

---

<!--原文-->
> Audit missed scoped lint and TypeScript suppressions.

<!--翻译-->
> 审计遗漏的、作用域内的 lint 与 TypeScript suppression。

---

<!--原文-->
> Correctness or safety suppressions stay actionable `MUST KILL`s.

<!--翻译-->
> 正确性或安全性相关的 suppression 仍然是可操作的 `MUST KILL`。

---

<!--原文-->
> Restore deletions only with exact exceptions and scoped proof.

<!--翻译-->
> 只有在给出确切的例外和作用域范围内的证明时，才恢复被删除的注释。

---

<!--原文-->
> Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace their symbol or run `/why` on it.

<!--翻译-->
> 在接受单薄的 `IMPORTANT` 或 `do not remove` 的 kill 或 keep 之前，先追溯其符号，或者对它运行 `/why`。

---

<!--原文-->
> If a kill is ambiguous, do not restore.

<!--翻译-->
> 如果 kill 存在歧义，不要恢复。

---

<!--原文-->
> If a keep is refuted or still ambiguous, delete it.

<!--翻译-->
> 如果 keep 被反驳或者仍有歧义，就删除它。

---

<!--原文-->
> Revert and rerun one rejected report with the failure named. Reject a second, report it open, and fail `/no-comments`.

<!--翻译-->
> 回退并以点名失败原因的方式重跑一次被拒绝的报告。第二次仍被拒绝，就将其作为 open 上报，并判定 `/no-comments` 失败。

---

<!--原文-->
> 3. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, or using the real API. If any fix needs a shape, run `/architect` once for the accepted set and surrounding code. Stop at the sketch. Architect shapes. Step 4 implements.

<!--翻译-->
> 3. 直接修复简单的已接受 flag：删除死路径、去掉参数，或使用真实的 API。如果任何修复需要确定形态，就对已接受集合和周边代码运行一次 `/architect`。停在 sketch（草图）。架构负责定形，Step 4 负责实现。

---

<!--原文-->
> 4. Implement the smallest root-cause fix in scope. Remove every named workaround. If the root cause is out of scope, land the smallest in-scope fix and report the rest open. The **principle-fix-root-causes** and **principle-redesign-from-first-principles** skills guide intent only. Neither authorizes widening the fence nor fixing instances outside it. Never bolt on symptom guards.

<!--翻译-->
> 4. 在 scope 内实施最小的根因修复。移除每一个被点名的 workaround。如果根因在 scope 之外，落地 scope 内最小的修复，并把其余部分作为 open 上报。**principle-fix-root-causes** 和 **principle-redesign-from-first-principles** skill 只指导意图，都不授权扩大边界，也不授权修复边界之外的实例。绝不要加装症状性守卫（symptom guards）。

---

<!--原文-->
> 5. Constraint comments say `do not remove`, `do not change wording`, or `talk to X before changing`. Leave keeps about things we cannot change. Offer the cheapest in-scope type, runtime, test, or CI lint. Wait for interactive approval. Unattended and eval require caller pre-approval. If approved, encode then delete. Otherwise delete, report the constraint open, and sketch out-of-scope work.

<!--翻译-->
> 5. 约束注释会写 `do not remove`、`do not change wording` 或 `talk to X before changing`。保留关于我们无法改变之事的 keep。提供最便宜的 scope 内方案：类型、运行时检查、测试或 CI lint。等待交互式批准。无人值守和 eval 场景需要调用者预先批准。如果批准，先编码再删除注释。否则删除注释，把该约束作为 open 上报，并勾勒 scope 外需要做的工作。

---

<!--原文-->
> 6. Report the deletion count, restored comments, reruns, architect sketch, fixes, encoding offers, encodings, unenforced constraints, and other open work.

<!--翻译-->
> 6. 报告删除数量、恢复的注释、重跑情况、architect sketch、修复、编码提议、已执行的编码、未强制执行的约束以及其它 open 工作。
