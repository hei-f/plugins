# principle-sequence-verifiable-units -- 将工作编排为可验证单元

> 把多步工作拆成每个都以可验证状态结束的小单元，逐个检查通过后再推进，并按能让审查者看清的顺序交付。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/principle-sequence-verifiable-units/SKILL.md](../../../skills/principle-sequence-verifiable-units/SKILL.md) |
| 类型 | Principle Skill |
| 调用方式 | 用户显式调用（user-invoked；`disable-model-invocation: true`，模型不可自动触发，由其它技能或用户按名称引用） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本原则属于 pstack 的 verification 组。它适用于多步工作（批量扫改 sweeps、迁移 migrations、一系列相似编辑）以及提交（commit）与 PR 的堆叠方式。核心是把工作编排成每个都以可检查状态结束的小单元，当前单元未通过（绿色）前不推进。

### 二、调用方式与触发场景

frontmatter 中 `disable-model-invocation: true`，由用户或其它技能按名称引用（被 `poteto-mode` 多个 playbook、`figure-it-out`、benny 自动化等引用）。

触发场景（`description`）：多步工作（sweeps、migrations、一组相似编辑），以及如何堆叠 commits 和 PRs。

### 三、核心流程与机制

- **单元即括号结构**：在 sweep、迁移或相似编辑序列中，每个单元是一个“括号”：已知良好状态（known-good state）→ 一次变更 → 运行检查 → 再推进。
- **工具改了也要检查**：即使由工具完成编辑，也要运行每单元检查（per-unit check）。
- **按能证明工作的顺序交付**：
  - 先失败的测试（failing test first），再修复。
  - 先减法（subtraction），再重塑（reshape）。
  - 先基线（baseline），再处理（treatment）。
- **每个 commit 独立落地**：Each commit lands on its own.

### 四、关键设计思想与规则

- 将粒度控制与验证结合：小单元 + 每单元检查 + 门禁式推进。
- 交付顺序本身是证据链，让审查者能看懂每一步为什么存在。
- 不信任自动化工具而省略检查。
- 强调 commit 粒度与单元一致，便于审查和回滚。

### 五、文件构成

仅包含 `SKILL.md`，无子文件。正文由两段组成：单元定义与检查要求、交付顺序规则。

### 六、与其他 Agent/Skill 的关系

- 被 pstack `README.md` principles 表与 `docs/guide/08-principles.md` 收录，归入 verification 组。
- `poteto-mode` 索引收录。
- 被 `poteto-mode/playbooks/` 的 `bug-fix.md`、`multi-phase-plan.md`、`autonomous-run.md`、`hillclimb.md`、`feature.md`、`perf-issue.md`、`refactoring.md` 引用；`skills/figure-it-out/SKILL.md` 与 benny 自动化技能也引用了它。
- 与 `principle-test-behavior-not-implementation` 同属 verification 组，且“先失败的测试”与 TDD 方法相关，但源文件未显式交叉引用。

### 七、使用注意 / 局限

- 源文件未定义“检查”的具体命令或通过标准。
- 对小规模单步任务可能过度拆分，未给出何时不合用的边界。
- 要求每个 commit 独立落地，但未说明 squash/merge 策略。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: principle-sequence-verifiable-units
description: "Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs. Break work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself to a reviewer."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: principle-sequence-verifiable-units
description: "适用于多步工作（批量扫改、迁移、一系列相似编辑），以及你如何堆叠提交和 PR。把工作拆成每个都以可验证状态结束的小单元，推进下一个前先检查当前的，并安排交付顺序，使整个序列本身能向审查者证明工作。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Sequence work into verifiable units

<!--翻译-->
> # 将工作编排为可验证单元

---

<!--原文-->
> Order work as small units that each end in a state you can check, and do not advance until the current one is green.

<!--翻译-->
> 将工作编排为小单元，每个单元都以可检查的状态结束；在当前单元变绿之前不要推进。

---

<!--原文-->
> In a sweep, migration, or run of similar edits, each unit is a bracket: known-good state, one change, run the check, proceed. Run the per-unit check even when a tool does the edits.

<!--翻译-->
> 在批量扫改、迁移或一系列相似编辑中，每个单元都是一个括号：已知良好状态、一次变更、运行检查、继续推进。即使编辑由工具完成，也要运行每单元检查。

---

<!--原文-->
> Deliver in the order that proves the work: the failing test first, then the fix. The subtraction before the reshape. The baseline before the treatment. Each commit lands on its own.

<!--翻译-->
> 按照能证明工作的顺序交付：先失败的测试，再修复。先减法，再重塑。先基线，再处理。每个提交独立落地。
