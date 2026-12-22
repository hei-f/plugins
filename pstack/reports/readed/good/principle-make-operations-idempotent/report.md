# principle-make-operations-idempotent -- 让操作幂等

> 让每个改状态的操作无论执行多少次、上次停在哪里，都收敛到同一个正确最终状态。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [skills/principle-make-operations-idempotent/SKILL.md](../../../skills/principle-make-operations-idempotent/SKILL.md) |
| 类型 | Principle Skill（architecture 组） |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本 skill 要求把操作设计成幂等与可恢复：在崩溃、重启、重试环境中运行的命令、生命周期步骤或处理循环，无论重复执行或上次运行停在任何位置，都应收敛到正确状态。每个步骤基于当前存在状态推导，而不是基于上次运行“打算做什么”。

### 二、调用方式与触发场景

- `disable-model-invocation: true`，用户显式调用 `/principle-make-operations-idempotent`；`poteto-mode` 内联索引引用该原则。
- 触发场景：设计会在崩溃、重启与重试中运行的命令、生命周期步骤（lifecycle steps）或处理循环。

### 三、核心流程与机制

1. 设计每个改状态操作，使其不论运行多少次、上次停在哪里都收敛到正确状态。
2. 从当前状态推导每一步：读取当前状态、与目标比较、只应用差异（difference）。
3. 上次运行留下的任何东西（锁、临时文件、半写入记录、已认领任务）必须能被下一次运行识别为过期（stale），依据是在上次可能停下的任何位置都成立的证据；写入临时路径再重命名原子放入。
4. 测试方法：跑两次会怎样？上次运行在每个可能点崩溃会怎样？如果答案依赖于残留物，就增加对账/调和步骤（reconciliation step）。

### 四、关键设计思想与规则

- 状态收敛（converge）与基于现状的差分执行，而非重放意图。
- 明确列举运行残留物类型，要求对任何中断点都可辨识为 stale。
- 推荐临时路径 + rename 的原子写入模式。
- 用双重问题（复跑、任意点崩溃）作为验证测试，必要时加 reconciliation。

### 五、文件构成

仅 `SKILL.md`：frontmatter、标题、三段规则正文与一段测试问题。

### 六、与其他 Agent/Skill 的关系

- 依据 README，本 skill 属 architecture 组，principle 由 `poteto-mode` 内联索引，独立文件供按名称引用。
- 源文件未提及其它 skill/agent。

### 七、使用注意 / 局限

- 幂等不等于无副作用；需区分合法状态变化与重复执行。
- 无法从现状判断中断点残留时，必须设计对账步骤，否则不能声称幂等。
- 临时写入 + rename 只解决文件原子性，跨资源一致仍需 reconciliation。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
> ---
> name: principle-make-operations-idempotent
> description: "Apply when designing commands, lifecycle steps, or processing loops that run amid crashes, restarts, and retries. Converge to the same end state regardless of partial prior runs."
> disable-model-invocation: true
> ---

<!--翻译-->
> ---
> name: principle-make-operations-idempotent
> description: "当设计在崩溃、重启和重试中运行的命令、生命周期步骤或处理循环时应用。无论此前运行到何种部分状态，都收敛到相同的最终状态。"
> disable-model-invocation: true
> ---

---

<!--原文-->
> # Make Operations Idempotent

<!--翻译-->
> # 让操作幂等

---

<!--原文-->
> Design every state-changing operation to converge to the correct state however many times it runs and wherever the previous run stopped.

<!--翻译-->
> 设计每个改变状态的操作，使其无论运行多少次、上次运行停在哪里，都收敛到正确状态。

---

<!--原文-->
> Derive each step from the state that exists, not from what the previous run meant to do.

<!--翻译-->
> 每个步骤都从当前存在的状态推导，而不是从上次运行打算做什么推导。

---

<!--原文-->
> Read the current state, compare it to the goal, and apply only the difference.

<!--翻译-->
> 读取当前状态，将其与目标比较，只应用差异部分。

---

<!--原文-->
> Anything a run leaves behind (a lock, a temporary file, a half-written record, a claimed job) must be recognizable as stale by the next run, by evidence that holds wherever the previous run could have stopped.

<!--翻译-->
> 一次运行留下的任何东西（锁、临时文件、写了一半的记录、已被认领的任务）都必须能被下一次运行识别为过期，且依据的证据必须在上次运行可能停下的任何位置都成立。

---

<!--原文-->
> Write to a temporary path and rename it into place.

<!--翻译-->
> 写入临时路径，再重命名到目标位置。

---

<!--原文-->
> The test: what happens if this runs twice?

<!--翻译-->
> 测试：如果它运行两次会怎样？

---

<!--原文-->
> What if the previous run crashed at every possible point?

<!--翻译-->
> 如果上次运行在每个可能的位置崩溃会怎样？

---

<!--原文-->
> If the answer depends on what was left behind, add a reconciliation step.

<!--翻译-->
> 如果答案取决于残留了什么，就添加一个对账步骤。
