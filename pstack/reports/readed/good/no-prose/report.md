# no-prose -- 面向 agent 的说明文本清理与盲法消融评估

> 审计面向 agent 的非结构化文本，把可强制执行的规则转成代码、类型、lint 和测试，再用盲法消融（blinded ablation）裁掉剩余文本。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/no-prose/SKILL.md](../../../skills/no-prose/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无（另引用外部文档 [../poteto-mode/playbooks/eval.md](../../../skills/poteto-mode/playbooks/eval.md)，已纳入第二部分） |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

no-prose 用于治理“给 agent 看的说明文本膨胀”问题。它先盘点并分类范围内的非结构化文档（AGENTS.md、CLAUDE.md、cursor 规则/技能、架构与规格文档等），把其中可由代码强制的规则转成类型、typed API、lint 或测试，删除重复/死文本，对剩下的文本运行带盲法的消融评估，只保留经证明有价值的 prose。

### 二、调用方式与触发场景

- frontmatter `disable-model-invocation: true`，只能用户显式调用。
- description 触发：`/no-prose`。
- 适用场景：清理 agent-facing markdown 膨胀、把可执行规则编码化、用盲法消融裁掉无效说明。
- 范围默认是仓库根，或调用者指定的目录和文件。

### 三、核心流程与机制

1. **Step 1：Inventory and classify（盘点与分类）**
   - 列出范围内每个非结构化、面向 agent 的文件，包括 `AGENTS.md`、`CLAUDE.md`、`.cursor/rules/**`、`.cursor/skills/**`、架构或规格文档。
   - 多文件审计时，编辑前后记录每个文件的字节数和总字节数。
   - 分类粒度是**每条声明**而非整个文件，类别为：
     - restates code or types（复述代码或类型）
     - mechanically enforceable（可机械强制）
     - irreducible judgment call（不可还原的判断）
2. **Step 2：Enforce first and delete dead prose（先强制化，再删死文本）**
   - 在消融任何 prose 之前，先应用 **principle-encode-lessons-in-structure** skill。
   - 具体规则：
     1. 删除复述代码、类型、package scripts 或已有 linter/编译器检查已强制规则的声明。
     2. 把范围内剩余的可机械强制声明转成类型、typed API、错误消息写明替代做法的 lint、或测试。验证每个新检查在真实违规上会失败，然后彻底删除被替代的 prose；绝不在检查旁边保留重复 prose。
     3. 绝不要基于对未检查/未编辑代码的猜测性草图删除运维、运行时或安全规则。保留运维、风险和政策护栏，直到存在真正的强制代码且通过验证。
     4. 把 `AGENTS.md`、`CLAUDE.md` 等常驻根文件收缩为检查抓不到的少数精简幸存条款。把任务特定的判断留在按需 skill 或路径作用域规则中，而不是移进常驻根文件。
   - 提前停止条件：
     - 如果 Step 2 后没有任何 prose 幸存，或者你审的是一个短文件，唯一幸存者是简洁但无法编码的运维/政策护栏，就此停止，简洁回复，不要加消融章节或字节数仪式。
     - 当调用者只要求审计并且已经跨多个文档裁剪了文件，结尾给一个简短的下一步指引，指向 Step 3 对幸存 prose 做评估，而不是用未执行的计划填充回复。
3. **Step 3：Run a blinded ablation eval on surviving prose（对幸存 prose 做盲法消融评估）**
   - 只要仍有幸存 prose 需要证明价值，就按 **poteto-mode** skill 的 [Eval playbook](../../../skills/poteto-mode/playbooks/eval.md) 的盲法与评分卫生规范执行。
   - 步骤：
     1. 从仓库选 1 或 2 个有代表性的真实任务，每个有客观 rubric 和自动化压力/探针测试。
     2. 运行任何实验组之前预注册裁剪规则。例如：除非较大文本集的中位数比小文本集至少高 2 分且无探针回归，否则弃用较大文本集。
     3. 每个条件跑 3 次全新的隔离重复，使用仅在测试文本上不同的干净 commit：
        - Condition A：完整的当前指令和 skills。
        - Condition B：仅领域（domain-only）指令。
        - Condition C：仅有最小的根指令，零 skills、零额外文档。
     4. 审计每次运行的原始 transcript，检查实际打开的文件和泄漏。区分 agent 真正打开的文件与仅存在于 system prompt 中的文件，并标记任何跨条件读取 git history、兄弟分支或其它运行的行为。
     5. 只对盲化后的 diff 和构建产物评分。评分前剥离分支名、commit SHA 和 agent notes。用自动化探针测试加另一个厂商的独立裁判模型评分，配对比较时做顺序平衡（counterbalancing）。
4. **Step 4：Report, prune by the rule, and encode failures（报告、按规则裁剪、编码失败模式）**
   1. 报告 Conditions A/B/C 的记分卡，包括中位数、重复间离散度、探针通过率、编辑前后字节大小。
   2. 列出每个从未被打开的文档和 skill、transcript 或产物中发现的每个泄漏/盲化缺陷、以及额外文本有用或有害的每种情况。
   3. 删除所有未通过预注册裁剪规则的 doc、rule 或 skill；绝不找理由保留未达标的 prose。
   4. 把每次重复中反复出现的失败模式转成测试、类型或 lint，而不是新增 prose。

### 四、关键设计思想与规则

- **先编码后删文**：能用类型/lint/测试强制的规则，不应以 prose 形式存在；检查必须先在真实违规上失败验证。
- **逐条声明分类**：避免整文件“感觉有用”的群体偏差。
- **安全护栏例外**：运维/运行时/安全规则不能凭未验证的假设删除。
- **根文件最小化**：always-on 文档只保留检查抓不到的判断；任务特定内容放按需 skill / path-scoped rule。
- **预注册裁剪规则**：防止事后合理化；统计门槛示例为 2 分差 + 无回归。
- **三轮条件与盲法**：A 完整、B 领域限定、C 最小根指令；3 个隔离重复、干净 commit、剥离标识、跨厂商裁判、顺序平衡。
- **审计 transcript**：真实打开 vs 仅在 system prompt，检测跨条件泄漏。
- **失败模式结构化**：反复出现的问题用代码编码解决，而非继续加 prose。

### 五、文件构成

仅 `SKILL.md`。此外引用外部 eval playbook 文件 `../poteto-mode/playbooks/eval.md`（不在本 skill 目录内），该文件是 Step 3 盲法消融评估所依赖的完整规程，本文档已将其纳入第二部分全文对照。

### 六、与其他 Agent/Skill 的关系

源文件明确提及：
- **principle-encode-lessons-in-structure** 原则 skill：在消融 prose 之前应用。
- **poteto-mode** skill 的 [Eval playbook](../../../skills/poteto-mode/playbooks/eval.md)：用于盲法与评分卫生。
- pstack README 将 `/no-prose` 列为“削减 agent-facing markdown 膨胀”的 skill；`/poteto-mode` 在步骤需要时会运行的相关 skill 列表中未明确列 no-prose（不臆造）。
- 涉及的配置目录 `.cursor/rules/**`、`.cursor/skills/**` 与 agent 规范文件 `AGENTS.md`、`CLAUDE.md`。

### 七、使用注意 / 局限

- 仅用户显式调用。
- 执行部分依赖目标仓库存在可运行代码、现有 linter/编译器与测试环境；对纯文档仓库仅能做盘点与消融评估。
- 盲法消融成本较高：需要 2 个任务 × 3 条件 × 3 重复 = 至少 18 次运行，外加独立裁判模型。
- 预注册裁剪规则需要统计判断（中位数、probe regression）。
- 存在明确的提前停止条件，避免对极短文件或零幸存场景过度流程化。
- 破坏性步骤（删除 doc/rule/skill）必须以预注册规则为准，不允许事后找理由保留。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: no-prose
description: "Audit unstructured agent-facing prose, replace enforceable rules with code, types, lints, and tests, and prune remaining text by blinded ablation. Use for /no-prose."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: no-prose
description: "审计非结构化的、面向 agent 的说明文本（prose），把可强制执行的规则替换为代码、类型、lint 和测试，并通过盲法消融裁剪剩余文本。用于 /no-prose。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # No prose

<!--翻译-->
> # No prose（无冗余说明）

---

<!--原文-->
> Audit unstructured agent-facing text in scope, replace enforceable rules with executable code, types, lints, or tests, and keep only prose that proves its value under blinded ablation.

<!--翻译-->
> 审计范围内非结构化的、面向 agent 的文本，把可强制执行的规则替换为可执行代码、类型、lint 或测试，只保留在盲法消融（blinded ablation）中证明自身价值的 prose。

---

<!--原文-->
> Scope defaults to the repository root, or to the directories and files the caller names.

<!--翻译-->
> 范围默认是仓库根目录，或调用者指定的目录和文件。

---

<!--原文-->
> ## 1. Inventory and classify

<!--翻译-->
> ## 1. 盘点与分类

---

<!--原文-->
> List every unstructured agent-facing file in scope, including `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/**`, `.cursor/skills/**`, and architecture or spec docs.

<!--翻译-->
> 列出范围内每个非结构化的、面向 agent 的文件，包括 `AGENTS.md`、`CLAUDE.md`、`.cursor/rules/**`、`.cursor/skills/**` 以及架构或规格文档。

---

<!--原文-->
> For multi-file audits, record each file's byte size and total bytes before and after edits.

<!--翻译-->
> 对多文件审计，在编辑前后记录每个文件的字节大小和总字节数。

---

<!--原文-->
> Classify each individual claim, not just whole files, into restates code or types, mechanically enforceable, or irreducible judgment call.

<!--翻译-->
> 对**每条单独的声明**（而不只是整个文件）分类：复述代码或类型（restates code or types）、可机械强制执行（mechanically enforceable），或不可还原的判断（irreducible judgment call）。

---

<!--原文-->
> ## 2. Enforce first and delete dead prose

<!--翻译-->
> ## 2. 先强制化，再删除死文本

---

<!--原文-->
> Apply the **principle-encode-lessons-in-structure** skill before ablating any prose.

<!--翻译-->
> 在消融任何 prose 之前，先应用 **principle-encode-lessons-in-structure** skill。

---

<!--原文-->
> 1. Delete claims that restate code, types, package scripts, or rules an existing linter or compiler check already enforces.

<!--翻译-->
> 1. 删除复述代码、类型、package scripts，或现有 linter/编译器检查已经强制执行的规则的声明。

---

<!--原文-->
> 2. Convert remaining mechanically enforceable claims in scope into types, typed APIs, lints whose error messages name the replacement, or tests. Verify each new check fails on a real violation, then delete the replaced prose completely. Never leave duplicate prose beside the check.

<!--翻译-->
> 2. 把范围内剩余的可机械强制声明转换成类型、typed API、错误消息中写明替代做法的 lint，或测试。验证每个新检查在真实违规上会失败，然后彻底删除被替代的 prose。绝不要在检查旁边保留重复的 prose。

---

<!--原文-->
> 3. Never delete an operational, runtime, or security rule based on a speculative sketch for code you did not inspect or edit. Keep operational, risk, and policy guardrails until real enforcing code exists and passes verification.

<!--翻译-->
> 3. 绝不要根据对未检查或未编辑代码的推测性草图来删除运维、运行时或安全规则。保留运维、风险和政策护栏，直到存在真正的强制代码并通过验证。

---

<!--原文-->
> 4. Shrink always-on root files such as `AGENTS.md` and `CLAUDE.md` to concise survivors that checks cannot catch. Keep task-specific judgment calls in on-demand skills or path-scoped rules instead of moving them into always-on root files.

<!--翻译-->
> 4. 把 `AGENTS.md`、`CLAUDE.md` 等常驻（always-on）根文件收缩为检查无法捕获的简洁幸存条款。把任务特定的判断留在按需 skill 或路径作用域规则中，而不是移进常驻根文件。

---

<!--原文-->
> If zero prose survives Step 2, or if you are reviewing a single short file whose only survivors are concise unencodable operational or policy guardrails, stop here and reply concisely without adding an ablation section or byte-count ceremony.

<!--翻译-->
> 如果 Step 2 后没有任何 prose 幸存，或者你审查的是单个短文件且其唯一幸存者是无法编码的简洁运维或政策护栏，就在这里停止，简洁回复，不要增加消融章节或字节数仪式。

---

<!--原文-->
> When the caller only asked for an audit and pruned files across multiple docs, close with a brief next-step pointer to Step 3 for the surviving prose instead of padding the reply with an unrun plan.

<!--翻译-->
> 当调用者只要求审计、并且已经跨多个文档裁剪了文件时，结尾用简短的下一步指引指向 Step 3 以处理幸存 prose，而不要用未执行的计划来填充回复。

---

<!--原文-->
> ## 3. Run a blinded ablation eval on surviving prose

<!--翻译-->
> ## 3. 对幸存 prose 运行盲法消融评估

---

<!--原文-->
> Follow the [Eval playbook](../poteto-mode/playbooks/eval.md) of the **poteto-mode** skill for blinding and grading hygiene whenever surviving prose remains to justify.

<!--翻译-->
> 只要仍有幸存 prose 需要证明价值，就遵循 **poteto-mode** skill 的 [Eval playbook](../poteto-mode/playbooks/eval.md) 中的盲法与评分卫生规范。

---

<!--原文-->
> 1. Pick 1 or 2 representative real tasks from the repository, each with an objective rubric and automated stress or probe tests.

<!--翻译-->
> 1. 从仓库中选 1 或 2 个有代表性的真实任务，每个任务都有客观 rubric 和自动化压力测试或探针测试。

---

<!--原文-->
> 2. Pre-register the prune rule before running any arm. For example, drop the larger text set unless its median beats the smaller set by at least 2 points with no probe regressions.

<!--翻译-->
> 2. 在运行任何实验组（arm）之前预注册裁剪规则。例如：除非较大文本集的中位数比小文本集至少高 2 分且没有探针回归，否则弃用较大文本集。

---

<!--原文-->
> 3. Run 3 fresh isolated replicates per condition on clean commits that differ only in the text under test:

<!--翻译-->
> 3. 每个条件运行 3 次全新的隔离重复（replicate），使用仅在被测文本上不同的干净 commit：

---

<!--原文-->
>    - Condition A has the full current instructions and skills.

<!--翻译-->
>    - Condition A：拥有完整的当前指令和 skills。

---

<!--原文-->
>    - Condition B has domain-only instructions.

<!--翻译-->
>    - Condition B：只有领域（domain-only）指令。

---

<!--原文-->
>    - Condition C has minimal root instructions only, with zero skills and zero extra docs.

<!--翻译-->
>    - Condition C：只有最小根指令，零 skills、零额外文档。

---

<!--原文-->
> 4. Audit every run's raw transcript for actual file opens and leaks. Distinguish files the agent actually opened from files merely sitting in the system prompt, and flag any cross-condition read of git history, sibling branches, or other runs.

<!--翻译-->
> 4. 审计每次运行的原始 transcript，检查实际打开的文件和泄漏。区分 agent 真正打开的文件与仅仅存在于 system prompt 中的文件，并标记任何跨条件读取 git history、兄弟分支或其它运行的行为。

---

<!--原文-->
> 5. Grade blinded diffs and built artifacts only. Strip branch names, commit SHAs, and agent notes before grading. Score with automated probe tests plus a separate judge model from another vendor, counterbalancing order for pairwise comparisons.

<!--翻译-->
> 5. 只对盲化后的 diff 和构建产物评分。评分前剥离分支名、commit SHA 和 agent notes。用自动化探针测试加另一个厂商的独立裁判模型评分，配对比较时对顺序做平衡（counterbalancing）。

---

<!--原文-->
> ## 4. Report, prune by the rule, and encode failures

<!--翻译-->
> ## 4. 报告、按规则裁剪并编码失败模式

---

<!--原文-->
> 1. Report the scorecard across Conditions A, B, and C with medians, replicate spreads, probe pass rates, and byte sizes before and after.

<!--翻译-->
> 1. 报告 Conditions A、B、C 的记分卡，包含中位数、重复间离散度、探针通过率，以及编辑前后的字节大小。

---

<!--原文-->
> 2. List every doc and skill that was never opened, every leak or blinding defect found in transcripts or artifacts, and every case where extra text helped or hurt.

<!--翻译-->
> 2. 列出每个从未被打开的 doc 和 skill、在 transcript 或产物中发现的每个泄漏或盲化缺陷，以及额外文本有帮助或有损害的每种情况。

---

<!--原文-->
> 3. Delete every doc, rule, or skill that fails the pre-registered prune rule. Never rationalize keeping prose that missed the bar.

<!--翻译-->
> 3. 删除每个未通过预注册裁剪规则的 doc、rule 或 skill。绝不要为保留未达标的 prose 找理由。

---

<!--原文-->
> 4. Convert every recurring failure mode seen across replicates into a test, type, or lint instead of adding new prose.

<!--翻译-->
> 4. 把跨重复中反复出现的每种失败模式转成测试、类型或 lint，而不是新增 prose。

---

### ../poteto-mode/playbooks/eval.md

---

<!--原文-->
> ### Eval

<!--翻译-->
> ### 评估（Eval）

---

<!--原文-->
> **You own the experiment design. Plan, blind, run, synthesize.** Scale the design to the change: skip full evals for mechanical fixes, and use only the controls that can change the merge decision.

<!--翻译-->
> **实验设计由你负责。规划、盲化、运行、综合。** 设计规模与改动大小相称：机械性修复跳过完整评估，只使用能改变合并决策的对照。

---

<!--原文-->
> **Non-negotiables for blinding:**

<!--翻译-->
> **盲化的不可协商要求：**

---

<!--原文-->
> - No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, or `arena` in any directory, file, or prompt the candidate sees.

<!--翻译-->
> - 候选者能看到的任何目录、文件或提示词中，都不得出现 `eval`、`test`、`judge`、`experiment`、`rubric`、`score`、`compare`、`benchmark`、`candidate` 或 `arena`。

---

<!--原文-->
> - The candidate prompt looks like an organic user request. State the goal, not the meta.

<!--翻译-->
> - 候选提示词要像真实的用户请求。陈述目标，而非元信息。

---

<!--原文-->
> - No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.

<!--翻译-->
> - 不要有诱导思维链的线索。不要让候选者列出它应用了哪些 skill、原则或文件。只泛泛要求设计说明，并从代码形态而非自述来评判规则遵循情况。

---

<!--原文-->
> - Sanitize directory and slug names. Use project-shaped names a user might pick.

<!--翻译-->
> - 清理目录名和 slug 名。使用用户可能选择的项目风格名称。

---

<!--原文-->
> - Don't tell the candidate other candidates exist.

<!--翻译-->
> - 不要告诉候选者还有其他候选者存在。

---

<!--原文-->
> - The judge can know it's judging but sees outputs by sanitized label only, never by model name.

<!--翻译-->
> - 裁判可以知道自己正在评判，但只能看到用脱敏标签标识的输出，绝不能看到模型名。

---

<!--原文-->
> - Comparing two variants: one judge scores both sets in a single pass on one scale, blind to which set each output came from. For pairwise judging, swap A/B order across two passes (count order flips as ties) to cancel position bias, and check whether winners are simply longer (verbosity bias).

<!--翻译-->
> - 比较两个变体时：由一名裁判在单次评分中、用同一尺度为两组输出打分，且不知道每份输出来自哪一组。做配对评判时，在两轮中交换 A/B 顺序（顺序翻转计为平手）以抵消位置偏见，并检查胜出者是否只是更长（冗长偏见）。

---

<!--原文-->
> **Steps:**

<!--翻译-->
> **步骤：**

---

<!--原文-->
> 1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule, and promote threshold before running. Pair the variant against an unmodified control arm on identical `(task, model)` cells. Add a negative-control task when the edit could over-trigger or bloat unrelated work. For multi-part edits, run an ablation (minimal subset or leave-one-out) so dead clauses do not ride along. Define deterministic behavioral checks first; write a 3-6 criterion rubric only for subjective dimensions a judge must score, and hold both back from candidates.

<!--翻译-->
> 1. **框定并预注册。** 运行前冻结变体、任务、评分检查、排除规则和提升阈值。在相同的 `(task, model)` 单元上把变体与未修改的对照组配对。编辑可能过度触发或使无关工作膨胀时，加入负向对照任务。对于多部分编辑，做消融（最小子集或留一法），以免无效条款搭便车。先定义确定性行为检查；只为裁判必须打分的主观维度编写 3-6 条标准的 rubric，并将两者都对候选者保密。

---

<!--原文-->
> 2. **Set up sanitized environments.** Per-candidate working dir with the variant in place. Plant any context an organic task would have: a project skeleton, the skills the candidate would naturally read.

<!--翻译-->
> 2. **搭建脱敏环境。** 每个候选者一个工作目录，并放入对应变体。预置真实任务应有的上下文：项目骨架、候选者自然会阅读的 skills。

---

<!--原文-->
> 3. **Author organic prompts.** Use what a user would type. No leakage of what's being measured. Pilot baseline once to rule out ceiling or floor effects before scaling up.

<!--翻译-->
> 3. **编写自然的提示词。** 使用用户会输入的内容。不得泄漏正在测量的指标。扩大规模前先试运行基线一次，排除天花板效应或地板效应。

---

<!--原文-->
> 4. **Spawn N parallel candidates** on different models per the **arena** skill's Phase B. Each works in its own sanitized dir with the same prompt per `(task, model)` cell. Run `k >= 2` independent trials per cell when stochastic variance could flip the verdict (report spread or `pass^k`, and call gaps inside noise inconclusive). Pick each subagent's reasoning level for the job, per the Subagents section. An agent that only dispatches, polls, or packs results runs on `claude-opus-5-5-medium-fast`.

<!--翻译-->
> 4. **并行派生 N 个候选者**，按 **arena** skill 的 Phase B 使用不同模型。每个候选者在自己独立的脱敏目录中工作，每个 `(task, model)` 单元使用相同提示词。当随机方差可能改变结论时，每个单元运行 `k >= 2` 次独立试验（报告离散度或 `pass^k`，并判定噪声范围内的差距为不确定）。按照 Subagents 小节为每个子代理选择适合该任务的推理等级。只做派发、轮询或打包结果的代理使用 `claude-opus-5-5-medium-fast`。

---

<!--原文-->
> 5. **Grade deterministically first, then spawn one blinded judge** from a vendor other than yours, per the **arena** skill's Phase C (skip the judge when deterministic checks decide the outcome). Judge sees outputs by sanitized label and the subjective rubric only. Never a model name.

<!--翻译-->
> 5. **先做确定性评分，再派生一名盲化裁判**，裁判来自你所在厂商之外的厂商，按 **arena** skill 的 Phase C 执行（确定性检查已决定结果时跳过裁判）。裁判只能看到脱敏标签标识的输出和主观 rubric，绝不能看到模型名。

---

<!--原文-->
> 6. **Verify manipulation adherence and zero contamination from transcripts, not self-report.** Read each candidate's local transcript under the active workspace's `agent-transcripts/` directory (the system prompt names this path). Do not glob across `~/.cursor/projects/*/`. That crosses workspace boundaries and reads private chats from unrelated projects. Confirm treatment opened the variant and control never read sibling variants, git history, or other runs. Grade chain-following from the files really read plus output shape, never self-report. When dropouts or non-adherence occur, report intention-to-treat totals over all assigned runs before any per-protocol slice.

<!--翻译-->
> 6. **通过 transcript 而非自述，验证操作依从性与零污染。** 读取每个候选者在当前工作区 `agent-transcripts/` 目录下的本地 transcript（系统提示词会给出该路径）。不要用通配符遍历 `~/.cursor/projects/*/`，这会跨越工作区边界并读取无关项目的私人会话。确认实验组打开了变体，对照组从未读取兄弟变体、git history 或其它运行。根据实际读取的文件加上输出形态来评判规则遵循情况，绝不依据自述。出现退出或未依从时，先报告所有已分配运行的整体治疗意图（intention-to-treat）总数，再给出任何符合方案（per-protocol）的切片。

---

<!--原文-->
> 7. **Read every candidate output yourself** end to end. Compare to the judge's verdict. Disagreement means a model is biased or the rubric is ambiguous. When output quality is human-read prose or judgment, include blinded baseline-vs-variant pairs so the operator can judge quality directly. Synthesize.

<!--翻译-->
> 7. **自己从头到尾阅读每份候选输出。** 与裁判结论对比。出现分歧意味着某个模型有偏见，或 rubric 有歧义。当输出质量是供人阅读的 prose 或判断时，附上盲化的基线与变体配对，让操作者直接判断质量。最后综合。

---

<!--原文-->
> **Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation for whether to promote, trim, or reject the variant.

<!--翻译-->
> **回复内容：** 被测变体、检查项与 rubric、每个候选者的说明、裁判结论（若已运行）、盲化配对（当 prose 或判断重要时）、你的综合结论，以及提升、裁剪或拒绝该变体的建议。
