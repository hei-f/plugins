# principle-test-behavior-not-implementation -- 测试行为而非实现

> 测试只断言代码使用者可从接口观察到的行为，使行为破坏时测试失败、仅内部实现变化时测试继续通过。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/principle-test-behavior-not-implementation/SKILL.md](../../../skills/principle-test-behavior-not-implementation/SKILL.md) |
| 类型 | Principle Skill |
| 调用方式 | 用户显式调用（user-invoked；`disable-model-invocation: true`，模型不可自动触发，由其它技能或用户按名称引用） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

本原则属于 pstack 的 verification 组。它把测试定义为“关于代码使用者能通过接口观察到什么的声明”：返回值、错误、可读回的状态、对外部系统的效果。私有辅助函数、内部调用顺序、中间数据属于实现（implementation）。

### 二、调用方式与触发场景

frontmatter 中 `disable-model-invocation: true`，由用户或其它技能按名称引用（`poteto-mode` 索引与文档收录）。

触发场景（`description`）：当你编写、修改或保留一个测试时。

### 三、核心流程与机制

用两个假想的改动评判每个测试：
1. **破坏行为**（错误值、跳过或重复的效果）：若测试仍通过，则它什么也没证明。常见原因：断言过松（loose assertion）、期望值由被测代码自己计算、断言由测试自己构造的数据。
2. **改变内部实现**但保持所有可观察结果不变：若测试失败，说明它被钉死在了实现上（pinned to the implementation）。

保留能捕获第一种改动、且能在第二种改动下存活的测试；其余改写或删除。

其他具体要求：
- 通过公共接口、用具体输入驱动代码，从需求推导期望值（derive the expected value from the requirement）。
- 外部服务收到的内容是行为；对内部 helper 的调用不是。
- “this never happens”要与“it does happen”的用例配对。
- 断言调用方会据以分支的 error type，而不是错误消息（message）。

### 四、关键设计思想与规则

- 提供可执行的双向判据（break behavior / change internals），比抽象定义更易操作。
- 指认三种让测试失真的常见错误：松散断言、用被测代码算期望值、断言自造数据。
- 以公共接口 + 需求推导期望值为测试来源。
- 细节规则：错误类型而非消息、否定用例需正向配对、外部副作用属于行为。

### 五、文件构成

仅包含 `SKILL.md`，无子文件。正文包括行为/实现的定义、两个假想编辑判据、以及具体断言指导。

### 六、与其他 Agent/Skill 的关系

- 被 pstack `README.md` principles 表与 `docs/guide/08-principles.md` 收录，归入 verification 组。
- `poteto-mode` 索引收录，按任务按需应用（依据 README）。
- 除 README/指南外，grep 未发现其它技能文件直接引用该名称；与 `tdd` 技能和 `principle-sequence-verifiable-units`（先写失败测试）相关，但源文件未显式交叉引用。

### 七、使用注意 / 局限

- 严格来说是测试设计原则，未给具体语言/框架断言写法。
- 对纯函数以外、可观察性较弱的场景（如内部性能细节）未给扩展指导。
- 源文件未处理与现有依赖实现的测试的迁移策略。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: principle-test-behavior-not-implementation
description: "Apply when you write, change, or keep a test. Assert what the code's users can observe, so that the test fails when that behavior breaks and keeps passing when only the internals change."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: principle-test-behavior-not-implementation
description: "在你编写、修改或保留测试时应用。断言代码使用者能够观察到的内容，使测试在该行为破坏时失败，并仅在内部实现变化时继续通过。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Test Behavior, Not Implementation

<!--翻译-->
> # 测试行为，而非实现

---

<!--原文-->
> A test is a claim about what users of the code can observe through its interface: return values, errors, state they can read back, and effects on outside systems. Private helpers, internal call order, and intermediate data are implementation.

<!--翻译-->
> 测试是关于代码使用者能通过其接口观察到什么的声明：返回值、错误、他们能读回的状态，以及对系统外部的效果。私有辅助函数、内部调用顺序和中间数据属于实现。

---

<!--原文-->
> Judge each test against two imagined edits:

<!--翻译-->
> 用两个假想的编辑来评判每个测试：

---

<!--原文-->
> - **Break the behavior** (a wrong value, a skipped or doubled effect). If the test still passes, it proves nothing. The usual causes are a loose assertion, an expected value computed by the code under test, and an assertion on data the test built itself.

<!--翻译-->
> - **破坏行为**（错误的值、被跳过或被重复的效果）。如果测试仍然通过，它什么也没有证明。常见原因包括断言过松、期望值由被测代码计算，以及对测试自己构造的数据进行断言。

---

<!--原文-->
> - **Change the internals** and keep every observable result. If the test fails, it is pinned to the implementation.

<!--翻译-->
> - **改变内部实现**并保持所有可观察结果不变。如果测试失败，说明它被钉在了实现上。

---

<!--原文-->
> Keep a test that catches the first edit and survives the second. Rewrite or delete the rest. Drive the code through its public interface with a concrete input, and derive the expected value from the requirement. What an external service receives is behavior. A call to an internal helper is not. Pair "this never happens" with a case where it does happen. Assert the error type that callers branch on, not the message.

<!--翻译-->
> 保留能捕获第一种编辑、并能在第二种编辑下存活的测试。其余的重写或删除。用具体的输入通过公共接口驱动代码，并从需求推导期望值。外部服务收到的内容是行为。对内部 helper 的调用则不是。为“这从不发生”配对提供一个确实发生的用例。断言调用方据以分支的 error type，而不是消息。
