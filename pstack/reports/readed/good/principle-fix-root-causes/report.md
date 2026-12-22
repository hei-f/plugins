# principle-fix-root-causes -- 修复根因

> 追溯每个症状到系统第一次出错的位置并在那里修复；只有当状态合法时限流守卫才是修复。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [skills/principle-fix-root-causes/SKILL.md](../../../skills/principle-fix-root-causes/SKILL.md) |
| 类型 | Principle Skill（verification 组） |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本 skill 为调试设定根因原则：修复故障本身，而不是故障暴露的位置。根因是系统第一次做了不该做的事，或未处理本应处理的状态的位置。

### 二、调用方式与触发场景

- `disable-model-invocation: true`，用户显式调用 `/principle-fix-root-causes`；`poteto-mode` 内联索引引用该原则。
- 触发场景：调试（debugging）时。

### 三、核心流程与机制

1. 先复现（Reproduce first）。不断追问“why”，直到答案落到代码中的一个错误决策；卡住时加埋点（instrument）并读取实际状态。
2. 判断触发症状的状态是否合法：
   - 若合法，在代码出错处处理它。
   - 若该状态本不应存在，那里的检查只会掩盖 bug，必须找出产生它的原因。常见掩盖方式：guards、retries、吞掉的错误（swallowed errors）、clamped values、丢弃的状态（discarded state）。
3. 修模式（pattern）而非个例：找出所有存在同样故障的地方。
4. 若决定性的信息需要深挖，提出一种廉价、常开的信号，使其在第一时间就能暴露。

### 四、关键设计思想与规则

- 区分“合法异常状态”和“不可能状态”：前者可在断裂点处理，后者必须追溯生产者。
- 明确列举常见掩盖 bug 的手段，提醒不要用防御性兜底代替根因修复。
- 要求举一反三修模式，避免同类 bug 在别处复发。
- 用观测信号反哺可诊断性，减少下次深挖成本。

### 五、文件构成

仅 `SKILL.md`：frontmatter、标题、开头定义段、四条要点。

### 六、与其他 Agent/Skill 的关系

- 依据 README，本 skill 属 verification 组，principle 由 `poteto-mode` 内联索引，独立文件供按名称引用。
- 源文件未提及其它 skill/agent。

### 七、使用注意 / 局限

- 根因定位可能依赖复现与埋点，无法复现时需先补足观测。
- guards/retries 本身不总是错误；源文件限定“只有当状态合法时”守卫才算修复。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
> ---
> name: principle-fix-root-causes
> description: "Apply when debugging. Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate."
> disable-model-invocation: true
> ---

<!--翻译-->
> ---
> name: principle-fix-root-causes
> description: "调试时应用。将每个症状追溯到系统第一次出错的地方，并在那里修复。只有当守卫处理的状态是合法时才算是修复。"
> disable-model-invocation: true
> ---

---

<!--原文-->
> # Fix Root Causes

<!--翻译-->
> # 修复根因

---

<!--原文-->
> Fix the fault, not the place where it surfaced.

<!--翻译-->
> 修复故障本身，而不是它暴露出来的位置。

---

<!--原文-->
> The root cause is the first place the system did something it should not do, or failed to handle a state it should handle.

<!--翻译-->
> 根因是系统第一次做了它不该做的事、或未能处理它本应处理的状态的位置。

---

<!--原文-->
> - Reproduce first. Ask "why" until the answer is a wrong decision in the code. When stuck, instrument and read the actual state.

<!--翻译-->
> - 先复现。不断追问“为什么”，直到答案指向代码中的一个错误决策。卡住时，加埋点并读取实际状态。

---

<!--原文-->
> - Ask whether the state that triggered the symptom is legitimate. If it is, handle it where the code broke. If it should never exist, a check there hides the bug, so find what produced it. Guards, retries, swallowed errors, clamped values, and discarded state are the usual ways to hide a bug.

<!--翻译-->
> - 判断触发症状的状态是否合法。如果合法，在代码出错的地方处理它。如果它本不应存在，在那里加检查只会掩盖 bug，所以要找出是什么产生了它。守卫、重试、吞掉的错误、钳制值以及被丢弃的状态都是隐藏 bug 的常见方式。

---

<!--原文-->
> - Fix the pattern, not the instance. Find every place with the same fault.

<!--翻译-->
> - 修模式，而不是修实例。找出所有存在相同故障的地方。

---

<!--原文-->
> - If the deciding fact took a deep dig, propose the cheap, always-on signal that would have shown it at first look.

<!--翻译-->
> - 如果决定性的信息需要深挖才得到，就提出一种廉价、常开、本可在第一时间显示它的信号。
