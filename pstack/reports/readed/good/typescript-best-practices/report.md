# typescript-best-practices -- TypeScript 类型系统实践速查

> 把 type-system-discipline 原则落到 TypeScript 语法层的一组规则与代码示例。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [SKILL.md](../../../skills/typescript-best-practices/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | `references/patterns.md` |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

`typescript-best-practices` 是 pstack 的规则速查型 skill。它以一张规则表列出 16 条 TypeScript 编码规则，并用 `references/patterns.md` 为其中 14 条规则提供对照示例（Real tests 与 Structured telemetry 两条暂无示例）。核心定位是把 `type-system-discipline` 原则（让非法状态不可表示、在边界解析外部数据、穷尽变体、从权威 schema 派生）ground 到 TypeScript 的具体语法上。

### 二、调用方式与触发场景

- frontmatter 声明 `name: typescript-best-practices`。
- `description`: "TypeScript best practices. Use when reading or editing any .ts or .tsx file."
- `paths: ["**/*.ts", "**/*.tsx"]`：声明适用路径为 TypeScript/TSX 文件。
- `disable-model-invocation: true`：模型不能自动调用，属于用户显式调用（README 中列为 `/typescript-best-practices`）。pstack README 描述其用途：正在阅读或编辑 TypeScript 时使用，用语法层面支撑 `type-system-discipline` 原则。
- 正文开头要求先应用 `type-system-discipline` 原则 skill。

### 三、核心流程与机制

SKILL.md 无分步流程，主体为 17 行（含表头）的规则表，每行给出一条规则的简要规则（Summary）：

1. **Discriminated unions（可辨识联合）**：用 `kind` 字面量判别字段建模变体，使不可能状态无法表示；不用可选字段大杂烩（optional-field bags）。
2. **Branded types（品牌类型）**：用 `& { readonly __brand: "X" }` 标记基础类型防止混用；在边界校验一次；品牌只能来自可验证的类型守卫（`input is AgentId`），不能来自 `as`。
3. **Constructive modeling（构造式建模）**：构造类型形状使非法值无法被构造，如非空用 `[T, ...T[]]`、偶数长度用 `[T, T][]`、范围用 `start` + `duration`；不是运行时守卫，也不是对 refinement types 的期待。
4. **Simplest total type（最简单的全定义类型）**：只要对 `T[]` 的所有操作都是全定义的（total），就保持 `T[]`；只有当宽松类型强制出现 `!`、类型断言或“不应发生”抛错时，才加强为 `NonEmpty<T>`。
5. **`unknown` over `any`**：外部数据一律视为 `unknown`。
6. **Schemas before guards（先 schema 后守卫）**：手写逐属性类型守卫之前，优先使用仓库已有的运行时 schema 库并从 schema 推断类型（如 `z.infer`）。
7. **No `as` casts**：每个 `as` 都是潜在运行时崩溃；只在验证之后断言。
8. **Narrowing hierarchy（收窄层级）**：判别式 switch > `in` 运算符 > `typeof`/`instanceof` > 用户自定义类型守卫 > `as`。
9. **Type guards（类型守卫）**：必须真的验证其声明；撒谎的守卫比 `as` 更糟，因为缺陷藏在声称安全的名称后面；命名用 `isX` 或 `hasX`。
10. **Exhaustiveness（穷尽性）**：在 default 分支内联 `const _exhaustive: never = x;`，这样新增变体时编译器报错。
11. **`satisfies` over `as`**：`satisfies` 校验值但不拓宽字面量类型。
12. **Boundary validation（边界校验）**：数据进入时解析为命名的领域类型，`Record<string, unknown>`（无论怎么写）止步于解析处，内部信任类型；参见 `boundary-discipline` 原则 skill。
13. **Schema-derived types（schema 派生类型）**：声明新 interface 之前先用 `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof`。
14. **Object args（对象参数）**：传对象而非位置参数，使参数顺序自文档化；热路径（每帧渲染、分词器、解析器）可跳过。
15. **Real tests（真实测试）**：能运行就不要 mock；优先用框架真实测试原语并做泄漏/可释放检查，在运行中的构建里验证 UI；只 mock 本地无法运行的部分。
16. **Structured telemetry（结构化遥测）**：优先使用带足够上下文的结构化日志诊断（可从某个 id 排查）；发布代码中不用 `console.log`。

文末指向 `references/patterns.md` 获取示例。

### 四、关键设计思想与规则

- **让非法状态不可表示**：可辨识联合、构造式建模（元组/start+duration）、品牌类型共同体现；优先用类型形状而不是运行时检查。
- **类型收窄的优先级**：明确从编译器自动收窄到最危险的 `as` 排成层级，`as` 仅作为验证后的最后手段。
- **边界唯一校验**：外部数据是 `unknown`，在边界通过 schema 解析一次，内部信任类型；与 `boundary-discipline` 原则一致。
- **务实主义**：Simplest total type 反对过度强化类型；Object args 在热路径可豁免；不增加新的 schema 依赖；不要刻意给 duration 加品牌——按需而非反射式。
- **反模式示例**：`loading: boolean; diff?: GitDiff; error?: string` 这种布尔 + 可选字段状态、`sessions.at(0)!`、`data as User`、手写 `isUser` 守卫、`console.log`、逐属性守卫与 schema/interface 漂移、重复定义 `CheckSummary` 等。
- **测试与观测**：强调真实测试原语与结构化日志，与 pstack 的 `prove-it-works` 精神一致。

### 五、文件构成

- `SKILL.md`：frontmatter、17 行规则摘要表、指向 `references/patterns.md` 的一行。
- `references/patterns.md`：按规则分节的 14 个代码示例小节（品牌类型、可辨识联合、构造式建模、最简单全定义类型、`unknown` 替代 `any`、schema 优先、禁 `as`、收窄层级、类型守卫、穷尽性、`satisfies`、边界校验、schema 派生类型、对象参数）；规则表中 Real tests 与 Structured telemetry 两条在源文件的 `patterns.md` 中没有对应示例小节（缺口来自源文件自身）。文首提到其底层原则与语言无关，并引用 `type-system-discipline` 与 `boundary-discipline` 两个原则 skill。

### 六、与其他 Agent/Skill 的关系

- 明确引用原则 skill `type-system-discipline`（SKILL.md 要求先应用）和 `boundary-discipline`（SKILL.md 的 Boundary validation 行及 patterns.md 开头、Boundary validation 小节）。
- pstack README 将其与 `type-system-discipline` 关联，称其“grounds the type-system-discipline principle in syntax”；并说明其他 skill 可按名称引用原则，因此该规则 skill 可被需要 TypeScript 语法约束的流程使用。
- 源文件未提及其他 Agent 或 skill 的直接协作，不臆造。

### 七、使用注意 / 局限

- `disable-model-invocation: true` 意味着模型不会自动触发，需要用户显式调用（或由上游流程显式加载）。
- 规则覆盖语言无关原则在 TS 语法上的落地；代码示例中使用 zod，但文中说明使用仓库已有的 schema 库及其等价推断辅助即可，不要为一个守卫新增依赖。
- `paths` 仅声明匹配 `**/*.ts`、`**/*.tsx`，未列入其他 TypeScript 文件扩展（如 `.mts`/`.cts`）。
- 要求“先应用 type-system-discipline 原则 skill”，独立使用时应理解该背景原则。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```
---
name: typescript-best-practices
description: TypeScript best practices. Use when reading or editing any .ts or .tsx file.
paths: ["**/*.ts", "**/*.tsx"]
disable-model-invocation: true
---
```

<!--翻译-->
```
---
name: typescript-best-practices
description: TypeScript 最佳实践。在阅读或编辑任何 .ts 或 .tsx 文件时使用。
paths: ["**/*.ts", "**/*.tsx"]
disable-model-invocation: true
---
```

---

<!--原文-->
> # TypeScript best practices

<!--翻译-->
> # TypeScript 最佳实践

---

<!--原文-->
> Apply the **type-system-discipline** principle skill first.

<!--翻译-->
> 先应用 **type-system-discipline** 原则 skill。

---

<!--原文-->
> | Rule | Summary |
> |------|---------|
> | Discriminated unions | Model variants with a `kind` literal discriminant so impossible states can't be represented. No optional-field bags. |
> | Branded types | Brand primitives with `& { readonly __brand: "X" }` so they can't be mixed up. Validate once at the boundary. A brand comes from a verifying type guard (`input is AgentId`), never from `as`. |
> | Constructive modeling | Build the shape so the illegal value can't be constructed. `[T, ...T[]]` for non-empty, `[T, T][]` for even length, `start` plus `duration` for a range. Not a runtime guard, not a wish for refinement types. |
> | Simplest total type | Keep `T[]` while every operation on it stays total. Strengthen to `NonEmpty<T>` only where the loose type forces `!`, a cast, or a "should never happen" throw. |
> | `unknown` over `any` | External data is `unknown`. |
> | Schemas before guards | Before hand-writing a property-by-property type guard, use the repository's runtime schema library and infer the type from the schema, such as `z.infer`. |
> | No `as` casts | Every `as` is a runtime crash waiting. Cast only after validation. |
> | Narrowing hierarchy | Discriminant switch > `in` operator > `typeof`/`instanceof` > user-defined type guard > `as`. |
> | Type guards | Must verify the claim. A lying guard is worse than `as` because the bug hides behind a name that says it's safe. Name them `isX` or `hasX`. |
> | Exhaustiveness | Inline `const _exhaustive: never = x;` in default arms so the compiler errors when a new variant is added. |
> | `satisfies` over `as` | Validates the value without widening literal types. |
> | Boundary validation | Parse where data crosses in, into a named domain type. `Record<string, unknown>` (however spelled) stops at that parse. Trust types inside. See the **boundary-discipline** principle skill. |
> | Schema-derived types | Reach for `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof` before declaring a new interface. |
> | Object args | Pass objects, not positional, so argument order is self-documenting. Skip on hot paths (per-frame render, tokenizers, parsers). |
> | Real tests | Don't mock what you can run. Prefer the framework's real test primitives with leak/disposable checks, and verify UI in a running build. Mock only what you can't run locally. |
> | Structured telemetry | Prefer structured logger diagnostics with enough context to debug from an id. No `console.log` in shipped code. |

<!--翻译-->
> | 规则 | 摘要 |
> |------|---------|
> | 可辨识联合（Discriminated unions） | 用 `kind` 字面量判别字段建模变体，使不可能的状态无法被表示。不要用可选字段大杂烩。 |
> | 品牌类型（Branded types） | 用 `& { readonly __brand: "X" }` 标记基础类型，使它们无法被混用。在边界处校验一次。品牌来自可验证的类型守卫（`input is AgentId`），绝不来自 `as`。 |
> | 构造式建模（Constructive modeling） | 构造类型形状，使非法值无法被构造。非空用 `[T, ...T[]]`，偶数长度用 `[T, T][]`，范围用 `start` 加 `duration`。这不是运行时守卫，也不是对 refinement types 的一厢情愿。 |
> | 最简单的全定义类型（Simplest total type） | 只要对 `T[]` 的每个操作都保持全定义（total），就保持 `T[]`。只有当宽松类型迫使出现 `!`、类型断言或“不应发生”的抛错时，才加强为 `NonEmpty<T>`。 |
> | `unknown` 优于 `any` | 外部数据是 `unknown`。 |
> | Schema 先于守卫（Schemas before guards） | 在手工编写逐属性类型守卫之前，使用仓库的运行时 schema 库并从 schema 推断类型，例如 `z.infer`。 |
> | 禁止 `as` 断言 | 每个 `as` 都是一个等待发生的运行时崩溃。只在验证之后才做类型断言。 |
> | 收窄层级（Narrowing hierarchy） | 判别式 switch > `in` 运算符 > `typeof`/`instanceof` > 用户自定义类型守卫 > `as`。 |
> | 类型守卫（Type guards） | 必须验证其声明。撒谎的守卫比 `as` 更糟，因为缺陷藏在一个声称安全的名称后面。把它们命名为 `isX` 或 `hasX`。 |
> | 穷尽性（Exhaustiveness） | 在 default 分支内联 `const _exhaustive: never = x;`，这样新增变体时编译器会报错。 |
> | `satisfies` 优于 `as` | 校验值而不拓宽字面量类型。 |
> | 边界校验（Boundary validation） | 在数据进入的地方将其解析为命名的领域类型。`Record<string, unknown>`（无论怎么写）在该解析处终止。内部信任类型。参见 **boundary-discipline** 原则 skill。 |
> | Schema 派生类型（Schema-derived types） | 在声明新 interface 之前，先用 `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof`。 |
> | 对象参数（Object args） | 传对象而不是位置参数，使参数顺序自文档化。热路径（每帧渲染、分词器、解析器）上可跳过。 |
> | 真实测试（Real tests） | 能运行的就不要 mock。优先使用框架的真实测试原语并配合泄漏/可释放检查，在运行中的构建里验证 UI。只 mock 本地无法运行的部分。 |
> | 结构化遥测（Structured telemetry） | 优先使用带足够上下文（能从某个 id 开始排查）的结构化日志诊断。发布代码中不要使用 `console.log`。 |

---

<!--原文-->
> Examples: `references/patterns.md`.

<!--翻译-->
> 示例见：`references/patterns.md`。

---

### references/patterns.md

---

<!--原文-->
> # TypeScript patterns

<!--翻译-->
> # TypeScript 模式

---

<!--原文-->
> Code examples for each rule in `SKILL.md`. The underlying principles are language-agnostic. See the **type-system-discipline** and **boundary-discipline** principle skills.

<!--翻译-->
> 对应 `SKILL.md` 中每条规则的代码示例。底层原则与语言无关。参见 **type-system-discipline** 和 **boundary-discipline** 原则 skill。

---

<!--原文-->
> ## Branded types

<!--翻译-->
> ## 品牌类型

---

<!--原文-->
> Brand primitives so they can't be mixed up. Validate once at the boundary. Downstream code trusts the type.

<!--翻译-->
> 标记基础类型使其无法被混用。在边界处校验一次。下游代码信任该类型。

---

<!--原文-->
```ts
type AgentId = string & { readonly __brand: "AgentId" };

function isAgentId(input: string): input is AgentId {
  return isUUID(input);
}

function parseAgentId(input: string): AgentId {
  if (!isAgentId(input)) throw new Error(`Invalid agent id: ${input}`);
  return input;
}

function focusAgent(id: AgentId): void {
  /* input is trusted */
}
```

<!--翻译-->
```ts
type AgentId = string & { readonly __brand: "AgentId" };

function isAgentId(input: string): input is AgentId {
  return isUUID(input);
}

function parseAgentId(input: string): AgentId {
  if (!isAgentId(input)) throw new Error(`Invalid agent id: ${input}`);
  return input;
}

function focusAgent(id: AgentId): void {
  /* 输入已被信任 */
}
```

---

<!--原文-->
> Match the `readonly __brand: 'X'` shape. Don't invent a new convention.

<!--翻译-->
> 遵循 `readonly __brand: 'X'` 的形状。不要发明新的约定。

---

<!--原文-->
> ## Discriminated unions

<!--翻译-->
> ## 可辨识联合

---

<!--原文-->
> Model variants with a literal discriminant. Every variant shares the field name and each variant's value is unique, so impossible combos can't be represented.

<!--翻译-->
> 用字面量判别字段建模变体。每个变体共享字段名，且各变体的值唯一，因此不可能的组合无法被表示。

---

<!--原文-->
```ts
// Don't. Boolean + optionals lets contradictory states exist.
type DiffState = { loading: boolean; diff?: GitDiff; error?: string };

// Do. Only valid states exist.
type DiffState =
  | { kind: "loading" }
  | { kind: "ready"; diff: GitDiff }
  | { kind: "error"; error: string };
```

<!--翻译-->
```ts
// 不要。布尔 + 可选字段会让矛盾状态存在。
type DiffState = { loading: boolean; diff?: GitDiff; error?: string };

// 要。只存在合法状态。
type DiffState =
  | { kind: "loading" }
  | { kind: "ready"; diff: GitDiff }
  | { kind: "error"; error: string };
```

---

<!--原文-->
> Pick one discriminant name (`kind`, `type`, `tag`) and stick to it.

<!--翻译-->
> 选定一个判别字段名（`kind`、`type`、`tag`）并坚持使用它。

---

<!--原文-->
> ## Constructive modeling

<!--翻译-->
> ## 构造式建模

---

<!--原文-->
> Build the type from parts that are all legal instead of restricting a loose type with runtime checks.

<!--翻译-->
> 用全部合法的部件构造类型，而不是用运行时检查去限制一个宽松类型。

---

<!--原文-->
> Non-empty, via a variadic tuple:

<!--翻译-->
> 通过可变参数元组表示非空：

---

<!--原文-->
```ts
type NonEmpty<T> = [T, ...T[]];

// Don't: T[] plus a length check every caller must repeat
function pickWinner(entries: string[]): string {
  if (entries.length === 0) throw new Error("no entries");
  return entries[Math.floor(Math.random() * entries.length)];
}

// Do: an empty value of the type can't exist
function pickWinner(entries: NonEmpty<string>): string {
  return entries[Math.floor(Math.random() * entries.length)];
}
```

<!--翻译-->
```ts
type NonEmpty<T> = [T, ...T[]];

// 不要：T[] 加上每个调用方都必须重复的长度检查
function pickWinner(entries: string[]): string {
  if (entries.length === 0) throw new Error("no entries");
  return entries[Math.floor(Math.random() * entries.length)];
}

// 要：该类型的空值不可能存在
function pickWinner(entries: NonEmpty<string>): string {
  return entries[Math.floor(Math.random() * entries.length)];
}
```

---

<!--原文-->
> Where a plain `T[]` arrives, narrow once with a guard. The fact then travels in the type:

<!--翻译-->
> 当普通的 `T[]` 传入时，用守卫收窄一次。事实随后随类型传播：

---

<!--原文-->
```ts
const isNonEmpty = <T>(arr: T[]): arr is NonEmpty<T> => arr.length > 0;
```

<!--翻译-->
```ts
const isNonEmpty = <T>(arr: T[]): arr is NonEmpty<T> => arr.length > 0;
```

---

<!--原文-->
> Even length, as pairs:

<!--翻译-->
> 偶数长度，用成对表示：

---

<!--原文-->
```ts
type Pairs<T> = [T, T][];
```

<!--翻译-->
```ts
type Pairs<T> = [T, T][];
```

---

<!--原文-->
> A time range, as start plus duration:

<!--翻译-->
> 时间范围，用起点加时长表示：

---

<!--原文-->
```ts
// Don't: a comment holds the invariant
type TimeRange = { start: Date; end: Date }; // start <= end

// Do: a negative range can't be written; derive end when needed
type TimeRange = { start: Date; durationMs: number };
```

<!--翻译-->
```ts
// 不要：用注释承载不变量
type TimeRange = { start: Date; end: Date }; // start <= end

// 要：无法写出负范围；需要时再推导终点
type TimeRange = { start: Date; durationMs: number };
```

---

<!--原文-->
> Keep `durationMs` a plain number. Brand it (per Branded types) only if a raw number could be passed where a duration is expected, not by reflex. Pick the representation that makes the bad state unconstructable, then expose the reading you need on top (`pairs.flat()`, a `rangeEnd()` helper).

<!--翻译-->
> 让 `durationMs` 保持普通数字。仅当裸数字确实可能被传到期望时长的地方时才给它加品牌（按 Branded types），不要条件反射式地加。选择让坏状态无法构造的表示，然后在其上暴露你需要的读取方式（`pairs.flat()`、`rangeEnd()` 辅助函数）。

---

<!--原文-->
> ## Simplest total type

<!--翻译-->
> ## 最简单的全定义类型

---

<!--原文-->
> Don't strengthen everything. Keep `T[]` when every operation on it is total:

<!--翻译-->
> 不要强化一切。当对 `T[]` 的每个操作都是全定义时，保持 `T[]`：

---

<!--原文-->
```ts
const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0); // [] is 0, fine
```

<!--翻译-->
```ts
const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0); // [] 结果为 0，没问题
```

---

<!--原文-->
> Strengthen when the loose type forces a lie at a use site. The tells are `!`, `arr[0] as T`, and a "should never happen" throw:

<!--翻译-->
> 当宽松类型在使用点迫使你撒谎时才强化。迹象包括 `!`、`arr[0] as T` 以及“不应发生”的抛错：

---

<!--原文-->
```ts
// Don't: partiality smuggled past the compiler
function newestSession(sessions: Session[]): Session {
  return sessions.at(0)!;
}

// Do: strengthen the input; the assertion disappears
function newestSession(sessions: NonEmpty<Session>): Session {
  return sessions[0];
}
```

<!--翻译-->
```ts
// 不要：把部分性偷渡过编译器
function newestSession(sessions: Session[]): Session {
  return sessions.at(0)!;
}

// 要：强化输入；断言消失
function newestSession(sessions: NonEmpty<Session>): Session {
  return sessions[0];
}
```

---

<!--原文-->
> Weakening the result to `Session | undefined` is the other total signature.

<!--翻译-->
> 将结果弱化为 `Session | undefined` 是另一种全定义签名。

---

<!--原文-->
> ## `unknown` over `any`

<!--翻译-->
> ## `unknown` 优于 `any`

---

<!--原文-->
> External data is always `unknown`. Narrow before use.

<!--翻译-->
> 外部数据永远是 `unknown`。使用前先收窄。

---

<!--原文-->
```ts
// Don't
function handle(input: any) {
  return input.foo.bar;
}

// Do
function handle(input: unknown) {
  if (typeof input === "object" && input !== null && "foo" in input) {
    // narrowed; compiler verifies access
  }
}
```

<!--翻译-->
```ts
// 不要
function handle(input: any) {
  return input.foo.bar;
}

// 要
function handle(input: unknown) {
  if (typeof input === "object" && input !== null && "foo" in input) {
    // 已收窄；编译器验证访问
  }
}
```

---

<!--原文-->
> External sources include RPC payloads, `JSON.parse`, `postMessage`, IPC, file contents, environment variables, database results.

<!--翻译-->
> 外部来源包括 RPC 载荷、`JSON.parse`、`postMessage`、IPC、文件内容、环境变量、数据库结果。

---

<!--原文-->
> ## Schemas before hand-rolled guards

<!--翻译-->
> ## Schema 先于手写守卫

---

<!--原文-->
> Before writing a property-by-property type guard for external data, look for the repository's runtime schema library and existing schemas. Let one schema own validation and derive the TypeScript type from it. Do not maintain a schema, a duplicate interface, and a guard that can drift apart.

<!--翻译-->
> 在为外部数据编写逐属性类型守卫之前，先找仓库的运行时 schema 库和已有 schema。让一个 schema 负责校验，并从它派生 TypeScript 类型。不要同时维护一个 schema、一个重复的 interface 和一个可能彼此漂移的守卫。

---

<!--原文-->
```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  role: z.enum(["admin", "member"]),
});

type User = z.infer<typeof UserSchema>;

function parseUser(input: unknown): User {
  return UserSchema.parse(input);
}
```

<!--翻译-->
```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  role: z.enum(["admin", "member"]),
});

type User = z.infer<typeof UserSchema>;

function parseUser(input: unknown): User {
  return UserSchema.parse(input);
}
```

---

<!--原文-->
> Use `safeParse` when failure is an expected branch. Use the equivalent inference helper when the repository uses another schema library. Do not add a new schema dependency for one guard. This rule prefers the schema system the codebase already trusts.

<!--翻译-->
> 当失败是预期分支时使用 `safeParse`。当仓库使用其他 schema 库时使用等价的推断辅助。不要为一个守卫新增 schema 依赖。本规则优先使用代码库已信任的 schema 体系。

---

<!--原文-->
> ## No `as` casts

<!--翻译-->
> ## 禁止 `as` 断言

---

<!--原文-->
> Every `as` is a potential runtime crash. Cast only after the type system has verified the claim.

<!--翻译-->
> 每个 `as` 都是潜在运行时崩溃。只在类型系统已经验证该声明之后才断言。

---

<!--原文-->
```ts
import { z } from "zod";

// Don't
const user = data as User;

// Don't
function isUser(data: unknown): data is User {
  return typeof data === "object" && data !== null && "id" in data;
}

// Do
const userSchema = z.object({ id: z.string(), name: z.string() });
type User = z.infer<typeof userSchema>;

function parseUser(data: unknown): User {
  return userSchema.parse(data);
}
```

<!--翻译-->
```ts
import { z } from "zod";

// 不要
const user = data as User;

// 不要
function isUser(data: unknown): data is User {
  return typeof data === "object" && data !== null && "id" in data;
}

// 要
const userSchema = z.object({ id: z.string(), name: z.string() });
type User = z.infer<typeof userSchema>;

function parseUser(data: unknown): User {
  return userSchema.parse(data);
}
```

---

<!--原文-->
> When the type comes first, annotate the validator with the type it proves. The compiler then rejects a validator that proves less than the type. Remove `name` from the object below and the assignment fails to compile.

<!--翻译-->
> 当类型先行时，用校验器所证明的类型标注它。这样编译器会拒绝证明力度低于类型的校验器。把下面对象中的 `name` 移除，赋值就会编译失败。

---

<!--原文-->
```ts
type User = { id: string; name: string };

const userSchema: z.ZodType<User> = z.object({ id: z.string(), name: z.string() });
```

<!--翻译-->
```ts
type User = { id: string; name: string };

const userSchema: z.ZodType<User> = z.object({ id: z.string(), name: z.string() });
```

---

<!--原文-->
> When refactoring an `as` out of existing code, identify why TypeScript can't infer:

<!--翻译-->
> 从既有代码中重构去掉 `as` 时，先找出 TypeScript 为什么无法推断：

---

<!--原文-->
> - Missing discriminant: add one, switch to a discriminated union.
> - Overly wide source type (e.g. `Record<string, unknown>`): narrow it.
> - Untyped boundary: parse with the schema that owns the shape. Add a schema only where none exists.
> - Genuinely inexpressible: use a branded type or `satisfies`.

<!--翻译-->
> - 缺少判别字段：添加一个，切换到可辨识联合。
> - 源类型过宽（例如 `Record<string, unknown>`）：收窄它。
> - 无类型的边界：用拥有该形状的 schema 解析。只在不存在 schema 的地方新增 schema。
> - 确实无法表达：使用品牌类型或 `satisfies`。

---

<!--原文-->
> ## Narrowing hierarchy

<!--翻译-->
> ## 收窄层级

---

<!--原文-->
> From best to last-resort:

<!--翻译-->
> 从最佳到最后一招：

---

<!--原文-->
> 1. **Discriminated union switch / if.** Compiler narrows automatically.
> 2. **`in` operator.** `"key" in obj` narrows to variants containing that key.
> 3. **`typeof` / `instanceof`.** For primitives and class instances.
> 4. **User-defined type guard.** When the above aren't enough.
> 5. **`as` cast.** Only after validation.

<!--翻译-->
> 1. **可辨识联合 switch / if。** 编译器自动收窄。
> 2. **`in` 运算符。** `"key" in obj` 收窄为包含该键的变体。
> 3. **`typeof` / `instanceof`。** 用于基础类型和类实例。
> 4. **用户自定义类型守卫。** 当以上都不够时。
> 5. **`as` 断言。** 只在验证之后。

---

<!--原文-->
```ts
function area(s: Shape): number {
  if ("radius" in s) return Math.PI * s.radius ** 2; // narrowed to circle
  return s.width * s.height; // narrowed to rect
}
```

<!--翻译-->
```ts
function area(s: Shape): number {
  if ("radius" in s) return Math.PI * s.radius ** 2; // 已收窄为 circle
  return s.width * s.height; // 已收窄为 rect
}
```

---

<!--原文-->
> ## Type guards

<!--翻译-->
> ## 类型守卫

---

<!--原文-->
> A guard must actually verify the claim. A lying guard is worse than `as`.

<!--翻译-->
> 守卫必须真正验证其声明。撒谎的守卫比 `as` 更糟。

---

<!--原文-->
```ts
function isCircle(s: Shape): s is Shape & { kind: "circle" } {
  return s.kind === "circle";
}
```

<!--翻译-->
```ts
function isCircle(s: Shape): s is Shape & { kind: "circle" } {
  return s.kind === "circle";
}
```

---

<!--原文-->
> Prefer discriminant narrowing when possible.

<!--翻译-->
> 尽可能优先使用判别字段收窄。

---

<!--原文-->
> ## Exhaustiveness

<!--翻译-->
> ## 穷尽性

---

<!--原文-->
> In default arms, assign the discriminant to a `never`-typed local.

<!--翻译-->
> 在 default 分支中，把判别值赋给一个 `never` 类型的局部变量。

---

<!--原文-->
```ts
// Value-returning switch
function area(s: Shape): number {
  switch (s.kind) {
    case "circle":
      return Math.PI * s.radius ** 2;
    case "rect":
      return s.width * s.height;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}

// Void switch
function handle(s: Shape): void {
  switch (s.kind) {
    case "circle":
      drawCircle(s);
      break;
    case "rect":
      drawRect(s);
      break;
    default: {
      const _exhaustive: never = s;
      void _exhaustive;
    }
  }
}
```

<!--翻译-->
```ts
// 有返回值的 switch
function area(s: Shape): number {
  switch (s.kind) {
    case "circle":
      return Math.PI * s.radius ** 2;
    case "rect":
      return s.width * s.height;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}

// 无返回值的 switch
function handle(s: Shape): void {
  switch (s.kind) {
    case "circle":
      drawCircle(s);
      break;
    case "rect":
      drawRect(s);
      break;
    default: {
      const _exhaustive: never = s;
      void _exhaustive;
    }
  }
}
```

---

<!--原文-->
> Return-style in value-returning switches, void-style in statement switches.

<!--翻译-->
> 有返回值的 switch 用 return 风格，语句式 switch 用 void 风格。

---

<!--原文-->
> ## `satisfies` over `as`

<!--翻译-->
> ## `satisfies` 优于 `as`

---

<!--原文-->
> `satisfies` validates without widening literal types.

<!--翻译-->
> `satisfies` 校验而不拓宽字面量类型。

---

<!--原文-->
```ts
// Don't. Widens, loses literal types.
const config = { theme: "dark", cols: 3 } as Config;

// Do. Validates AND preserves literal types.
const config = { theme: "dark", cols: 3 } satisfies Config;
// config.theme is "dark" (literal), not string
```

<!--翻译-->
```ts
// 不要。拓宽，丢失字面量类型。
const config = { theme: "dark", cols: 3 } as Config;

// 要。既校验又保留字面量类型。
const config = { theme: "dark", cols: 3 } satisfies Config;
// config.theme 是 "dark"（字面量），不是 string
```

---

<!--原文-->
> ## Boundary validation

<!--翻译-->
> ## 边界校验

---

<!--原文-->
> Validate once where data crosses in. Trust types inside. See the **boundary-discipline** principle skill.

<!--翻译-->
> 在数据进入的地方校验一次。内部信任类型。参见 **boundary-discipline** 原则 skill。

---

<!--原文-->
> - **Wire formats** (proto, JSON-RPC): parse with `ignoreUnknownFields` so forward-compatible changes don't break old clients.
> - **Persisted JSON:** versioned blob with a try/catch around the parse.
> - **Don't re-validate** deep in call chains.

<!--翻译-->
> - **传输格式**（proto、JSON-RPC）：用 `ignoreUnknownFields` 解析，使向前兼容的变更不会破坏旧客户端。
> - **持久化 JSON：** 带版本的 blob，在解析处包 try/catch。
> - **不要**在调用链深处**重复校验**。

---

<!--原文-->
> ## Schema-derived types

<!--翻译-->
> ## Schema 派生类型

---

<!--原文-->
> When a `.proto`, OpenAPI spec, GraphQL schema, or database migration already defines a shape, derive from the generated types instead of duplicating them.

<!--翻译-->
> 当 `.proto`、OpenAPI spec、GraphQL schema 或数据库迁移已经定义了形状时，从生成的类型派生，而不是重复定义。

---

<!--原文-->
```ts
// Don't. Duplicate shape, drifts when the schema changes.
type CheckSummary = {
  totalCount: number;
  checks: { name: string; status: string }[];
};
function renderChecks(s: CheckSummary) {
  /* ... */
}

// Do. Derive from the generated schema type.
import type { ChecksMessage } from "<generated module>";
function renderChecks(s: Pick<ChecksMessage, "totalCount" | "checks">) {
  /* ... */
}
```

<!--翻译-->
```ts
// 不要。重复形状，schema 改变时会漂移。
type CheckSummary = {
  totalCount: number;
  checks: { name: string; status: string }[];
};
function renderChecks(s: CheckSummary) {
  /* ... */
}

// 要。从生成的 schema 类型派生。
import type { ChecksMessage } from "<generated module>";
function renderChecks(s: Pick<ChecksMessage, "totalCount" | "checks">) {
  /* ... */
}
```

---

<!--原文-->
> Reach for `Pick`, `Omit`, `Parameters`, `ReturnType`, `Awaited`, `typeof` before writing a new interface.

<!--翻译-->
> 在编写新 interface 之前，先使用 `Pick`、`Omit`、`Parameters`、`ReturnType`、`Awaited`、`typeof`。

---

<!--原文-->
> ## Object args

<!--翻译-->
> ## 对象参数

---

<!--原文-->
```ts
// Don't. Swap two args, still compiles.
openFile(uri, {
  startLineNumber: 10,
  startColumn: 1,
  endLineNumber: 10,
  endColumn: 1,
});

// Do. Order-independent, self-documenting.
openFile({
  uri,
  selection: {
    startLineNumber: 10,
    startColumn: 1,
    endLineNumber: 10,
    endColumn: 1,
  },
});
```

<!--翻译-->
```ts
// 不要。交换两个参数，仍然能编译。
openFile(uri, {
  startLineNumber: 10,
  startColumn: 1,
  endLineNumber: 10,
  endColumn: 1,
});

// 要。与顺序无关、自文档化。
openFile({
  uri,
  selection: {
    startLineNumber: 10,
    startColumn: 1,
    endLineNumber: 10,
    endColumn: 1,
  },
});
```

---

<!--原文-->
> Skip on hot paths: per-frame render, tokenizers, parsers, anything in a tight loop where the allocation cost matters.

<!--翻译-->
> 热路径跳过：每帧渲染、分词器、解析器，以及任何分配成本敏感的紧密循环。
