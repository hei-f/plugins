# tdd -- 缺陷修复的测试先行流程

> 在有清晰且低成本测试路径的 bug 修复中，先写出能复现缺陷的失败测试，再做最小生产代码修复。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/tdd/SKILL.md](../../../skills/tdd/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

tdd 是缺陷修复场景的测试先行（TDD）流程 skill：当存在清晰、便宜的测试路径时，先把坏行为变成可执行的 failing test，再修改生产代码，最终得到一个修复前失败、修复后通过的聚焦回归测试。同时明确禁止在测试成本过高时硬造测试。

### 二、调用方式与触发场景

- frontmatter `disable-model-invocation: true`，只能用户显式调用。
- 适用条件（description）：只有当用户明确要求 TDD、失败测试或回归测试，或者该 bug 有显而易见的低成本本地测试目标时使用。
- 跳过条件：测试路径不清晰、昂贵、集成过重，或用户未要求时跳过。
- README 定位：`/tdd` 用于“修复 bug 且有便宜本地测试路径时，先写失败测试再修复”。

### 三、核心流程与机制

1. **何时用测试先行**
   - 修复有清晰、低成本测试路径的 bug 时，在改生产代码前让坏行为可执行。
   - 目标是 focused regression test：修前失败、修后通过。
2. **何时不强行测试**
   - 如果测试需要大量 harness 搭建、脆弱 mock、慢速端到端基础设施、仅生产才有的状态、模糊复现步骤或大量无关 fixture 变更，则跳过新增测试，改用最接近的有用验证。
3. **Workflow 六步**
   1. **Understand the bug**：确定预期行为、当前行为、受影响路径和最小可观察复现。
   2. **Choose the narrowest executable check**：优先复用该代码路径已有的最接近的单元/组件/集成/回归测试；没有明显实用测试路径时，不要为满足流程从零创建。
   3. **Write the failing test first**：添加能捕获 bug 的最小聚焦测试；测试应表达预期行为，而不是镜像当前实现。
   4. **Run the new test before fixing**：确认它因预期原因失败；若直接通过或因无关原因失败，先修正测试或复现再改实现。
   5. **Fix the bug**：做满足预期行为的最小生产代码改动，同时保持周边契约。
   6. **Rerun the regression test**：确认测试通过。
4. **若失败测试不实际（If a Failing Test Is Impractical）**
   - 改用最接近的可执行回归检查：定向脚本、手动复现命令、浏览器自动化、快照对比、日志断言或聚焦集成检查。
   - 宁可不加测试，也不要加坏测试。坏测试定义：主要测试 mock、编码当前实现细节、依赖时序或无关全局状态、为小修复需要昂贵基础设施、或证明修复后立刻会被删除。
5. **Guardrails 护栏**
   - 不要为了让测试匹配错误实现而修改测试。
   - 除非预期行为确实变化且原因清晰，不要弱化现有断言。
   - 回归测试聚焦该 bug；避免大范围 fixture 变动或无关覆盖率扩张。
   - 若 bug 是 flaky 的，尽可能让测试确定性，并记录被固定下来的信号。
   - 若 bug 暴露了更广泛的一类失败，先落地聚焦的回归路径，再考虑追加同类覆盖。
6. **Final Response 最终回复**
   - 报告证据，而不只是结果：
     - 写明失败先行的测试或可执行检查，以及它产生的失败。
     - 写明通过后的测试运行及任何附近验证。
     - 若无法展示失败先行证据，说明原因并描述改用的最接近回归检查。

### 四、关键设计思想与规则

- **测试表达行为，不镜像实现**：避免绑定当前实现细节。
- **窄检查优先**：优先复用已有测试层级，避免从零搭 harness。
- **失败原因验证**：运行失败测试时确认是预期原因失败。
- **最小生产改动**：保持周边契约。
- **宁缺毋滥**：明确列出“坏测试”特征，允许跳过测试并使用替代验证。
- **不弱化断言、不改测试迁就错误实现**。
- **证据化交付**：最终回复必须包含失败前/通过后证据；缺失需说明原因。
- **flaky 与更广问题处理**：确定性化并记录信号；先聚焦回归再扩展。

### 五、文件构成

仅 `SKILL.md`，无脚本或子文件。

### 六、与其他 Agent/Skill 的关系

源文件未点名其它具体 skill。pstack README 将 `/tdd` 列为可独立调用的 skill，并指出 `/poteto-mode` 在需要时会运行 `tdd`。概念上与 pstack 的 test-behavior-not-implementation 原则相近，但源文件未显式引用，不臆造链接。

### 七、使用注意 / 局限

- 仅用户显式调用。
- 不适用于测试路径不清晰、成本高、集成过重或用户未要求的场景。
- 不要求所有 bug 修复都配新测试；允许使用替代的可执行回归检查。
- 测试必须真正表达预期行为，避免测试 mock 或实现细节。
- 最终回复若无失败先行证据，必须说明原因，不能伪造。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: tdd
description: "Use only when the user explicitly asks for TDD, a failing test, or a regression test, OR when the bug has an obvious cheap local test target. Skip when the test path is unclear, expensive, integration-heavy, or not requested."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: tdd
description: "仅当用户明确要求 TDD、失败测试或回归测试，或者该缺陷有显而易见且低成本的本地测试目标时使用。当测试路径不清晰、成本高、集成过重或未被要求时跳过。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # TDD Bug Fix

<!--翻译-->
> # TDD 缺陷修复

---

<!--原文-->
> When fixing a bug with a clear, cheap test path, make the broken behavior executable before changing production code. The goal is a focused regression test that fails before the fix and passes after it.

<!--翻译-->
> 修复具有清晰、低成本测试路径的 bug 时，在修改生产代码之前先把坏行为变成可执行的。目标是得到一个聚焦的回归测试：修复前失败，修复后通过。

---

<!--原文-->
> Do not force a test when it would be impractical. If the available test would require broad harness setup, brittle mocks, slow end-to-end infrastructure, production-only state, vague reproduction steps, or large unrelated fixture churn, skip adding a new test and use the closest useful verification instead.

<!--翻译-->
> 如果测试不切实际，不要强行添加。如果可用的测试需要大量 harness 搭建、脆弱 mock、缓慢的端到端基础设施、仅生产环境才有的状态、模糊的复现步骤，或大量无关的 fixture 变动，就跳过新增测试，改用最接近的有用验证。

---

<!--原文-->
> ## Workflow

<!--翻译-->
> ## 工作流

---

<!--原文-->
> 1. **Understand the bug.** Identify the intended behavior, current behavior, affected path, and smallest observable reproduction.

<!--翻译-->
> 1. **理解 bug。** 确定预期行为、当前行为、受影响路径，以及最小可观察复现。

---

<!--原文-->
> 2. **Choose the narrowest executable check.** Prefer the closest unit, component, integration, or regression test already used for that codepath. If no practical test path is obvious, do not create one from scratch just to satisfy the workflow.

<!--翻译-->
> 2. **选择最窄的可执行检查。** 优先使用该代码路径已经在用的最接近的单元、组件、集成或回归测试。如果没有明显实用的测试路径，不要仅仅为了满足流程就从零创建一个。

---

<!--原文-->
> 3. **Write the failing test first.** Add the smallest focused test that would have caught the bug. The test should encode intended behavior, not mirror the current implementation.

<!--翻译-->
> 3. **先写失败测试。** 添加能捕获该 bug 的最小聚焦测试。测试应当编码预期行为，而不是镜像当前实现。

---

<!--原文-->
> 4. **Run the new test before fixing.** Confirm it fails for the intended reason. If it passes or fails for an unrelated reason, correct the test or reproduction before editing the implementation.

<!--翻译-->
> 4. **修复前运行新测试。** 确认它因预期原因失败。如果它通过了，或者因无关原因失败，那么在修改实现之前先修正测试或复现步骤。

---

<!--原文-->
> 5. **Fix the bug.** Make the smallest production change that satisfies the intended behavior while preserving nearby contracts.

<!--翻译-->
> 5. **修复 bug。** 做最小的生产代码改动，使其满足预期行为，同时保持周边的契约。

---

<!--原文-->
> 6. **Rerun the regression test.** Confirm the test now passes.

<!--翻译-->
> 6. **重新运行回归测试。** 确认该测试现在通过。

---

<!--原文-->
> ## If a Failing Test Is Impractical

<!--翻译-->
> ## 如果失败测试不切实际

---

<!--原文-->
> Use the closest executable regression check instead: a targeted script, manual reproduction command, browser automation, snapshot comparison, log assertion, or focused integration check.

<!--翻译-->
> 改用最接近的可执行回归检查：定向脚本、手动复现命令、浏览器自动化、快照比对、日志断言，或聚焦的集成检查。

---

<!--原文-->
> Prefer no new test over a bad test. A bad test is one that mostly tests mocks, encodes current implementation details, depends on timing or unrelated global state, needs expensive infrastructure for a small fix, or would be deleted immediately after proving the fix.

<!--翻译-->
> 宁可没有新测试，也不要坏测试。坏测试是指：主要在测试 mock、编码当前实现细节、依赖时序或无关的全局状态、为一个小的修复需要昂贵的基础设施，或者在证明修复后立刻会被删除。

---

<!--原文-->
> ## Guardrails

<!--翻译-->
> ## 护栏

---

<!--原文-->
> - Do not change tests merely to match a wrong implementation.

<!--翻译-->
> - 不要仅仅为了让测试匹配错误的实现而修改测试。

---

<!--原文-->
> - Do not weaken existing assertions unless the expected behavior has genuinely changed and the reason is clear.

<!--翻译-->
> - 除非预期行为确实发生了改变且原因清晰，否则不要弱化现有断言。

---

<!--原文-->
> - Keep the regression test focused on the bug. Avoid broad fixture churn or unrelated coverage expansion.

<!--翻译-->
> - 让回归测试聚焦在该 bug 上。避免大范围的 fixture 变动或无关的覆盖率扩张。

---

<!--原文-->
> - If the bug is flaky, make the test deterministic where possible and document the signal being locked down.

<!--翻译-->
> - 如果该 bug 是 flaky（不稳定复现）的，尽可能让测试确定化，并记录被固定下来的信号。

---

<!--原文-->
> - If the bug exposes a broader class of failures, first land the focused regression path, then consider additional sibling coverage.

<!--翻译-->
> - 如果该 bug 暴露了更广泛的一类失败，先落地聚焦的回归路径，然后才考虑补充同类（sibling）覆盖。

---

<!--原文-->
> ## Final Response

<!--翻译-->
> ## 最终回复

---

<!--原文-->
> Report the evidence, not just the outcome:

<!--翻译-->
> 报告证据，而不仅仅是结果：

---

<!--原文-->
> - Name the failing-before test or executable check and the failure it produced.

<!--翻译-->
> - 写明“修复前失败”的测试或可执行检查，以及它产生的失败。

---

<!--原文-->
> - Name the passing-after test run and any nearby validation performed.

<!--翻译-->
> - 写明“修复后通过”的测试运行以及所做的任何附近验证。

---

<!--原文-->
> - If failing-before evidence could not be demonstrated, state why and describe the closest regression check used instead.

<!--翻译-->
> - 如果无法展示修复前失败的证据，说明原因，并描述改用的最接近的回归检查。
