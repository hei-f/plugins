# ketchup -- 会话进展口语化同步与待决策清单

> 用平实语言和小图示向用户同步上一次发言以来的所有变化，并列出所有等待用户决定的事项及其决策依据。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/ketchup/SKILL.md](../../../skills/ketchup/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

ketchup 用于“补齐上下文”：从用户上一条消息（在 `/ketchup` 之前）到现在，把聊天中发生的所有变化用口语化语言和小图示讲清楚，并帮助用户理解每项变化。重点是列出所有只有用户能做的 call（决定/操作），并让用户仅凭这条回复就能做出决定。它区分“用户消息”与“通知/子代理结果”，假定用户只记得自己上一条消息。

### 二、调用方式与触发场景

- frontmatter `disable-model-invocation: true`，只能用户显式调用。
- description 触发方式：`/ketchup`；列举等待用户的事项及仅凭回复即可决策所需信息。
- README 描述：想要上一次消息以来聊天里的变化，用平实语言和小图表示，等待你的事项全部列出且仅凭回复可决定，即使这会让回复变长。

### 三、核心流程与机制

1. **语气与表达（voice）**
   - 借用 `/bro` 的语气而不是它的任务：plain words、短句、无行话，像一个人给另一个人补进度。
   - 说对用户而言什么变了，而不是你如何做的；说 "the tests pass"，不说 "CI is green"。
   - 省略 hash、文件路径、命令、构建号、测试数量，除非用户需要它来行动。
   - 每个 PR/分支/agent 用用户认识的名字，不用你发明的标签。
   - 一个事实需要背景才能理解时，补上背景或删掉该事实。
2. **Gather what changed（收集变化）**
   - 本轮保持 read-only（只读）。视觉材料只能用已有的：不改代码、不启动应用/任务、不发布任何东西。
   - 收集：自用户上一条消息后的自己的工作、子代理报告、聊天中其他人的消息。
   - 检查聊天涉及的每个 PR、CI run、agent 的当前状态。
   - 展示的每个数字都要和事实来源核对；更正时要说明。
   - **action item（待办事项）定义**：只有用户能做的 call 或步骤，例如产品选择、批准、不可逆操作、你缺少的访问权限。包括在上一条消息之前提出但仍等待用户的事项。你自己还能做的工作不算 action item。不要为了填充回复编造 call。用户没要求且工作不需要的步骤不算 action item，除非它不可逆且等待用户：此时给一行且不加视觉图。
   - 一个 call 可覆盖多个 item（如一组 PR 等待合并）。每个 item 收集：链接、对用户的变化、你推荐选择的证据、风险、你的 pick（选择）。不知道但 call 需要的事实写 "unknown"。没有的链接就不写。
3. **Write the reply（写回复）**
   - 把篇幅花在 call 上而不是故事上；"what happened" 不超过 100 词（不计图片），事件少则更短；省略对用户无影响的中间工作。
   - 每个 item 约 30 词。回复随 item 数量增长：两个 item 总计远低于 150 词（不计图片），三十个可以多得多。绝不能为字数砍掉或压缩 item：不能用计数代替列表，不能用链接代替 item。链接可补充深度，但仅凭回复本身必须足以决策。
   - 开头一句话点明等待用户什么，或说明没有等待事项。细节放到 action items。
   - 若什么都没发生且无等待事项，说明并结束。
   - 然后展示发生了什么，**图片优先**：内嵌工作产出的截图和视频，再放解释变化的图表。
   - 然后对每个用户要求的事给一条短 bullet：结果如何，以及 done / still running / failed / not checked。每条像口语一样写，例如 "Search was slow from a missing index"，而不是 "Search review: done" 或 "Slow search: missing index"。点出顺带发现并修复的 bug。每条单读也要为真。仍等待用户的事绝不能标 done，也不要重复 action items 里的内容。
   - 摘要下方最多给三行短句，说明改变用户认知或必须行动的信息；再用一行说明你还能自行完成的剩余工作。
   - 然后列 action items：提出用户拥有的 call（如 merge、approve、pick）并给出你的 pick。你会先做的步骤、必须先生做的事、以及无法撤销的事都放进 pick。给出 call 涉及的 PR、issue 或 agent 的编号或链接（选项之间的 call 也要给）。
   - 适配形状：
     - 单 item 的 call 用一个 bullet：call、你的 pick、对用户的变化、支持 pick 的证据、风险；item 只点名一次。
     - 多 item 共享一个 call：call 和 pick 写一次，然后每个 item 一条 bullet，按风险从高到低：链接和名称、对用户的变化、支持 pick 的证据、风险。item 的 pick 只在不同于 call 的 pick 时写出。
     - 每个 item 都要写风险，即使很低（如 "Low risk: only the colors change."）。只有在等待成本超过单纯延迟（如截止时间或数据丢失）时才写等待代价。
   - 选项之间的 call：列出工作权衡过的每个选项，给出每个选项给用户带来什么、成本是什么，以及当前状态（若有）。这些成本就是 call 的风险，因此不另加风险行。截图在展示选项时，把每个选项的收益与成本写在对应截图下方。
4. **Visuals（视觉材料）**
   - 视觉材料是图片：截图、视频、Mermaid 图、来自 `/visualize` 的图/图表，或生成图像。Markdown 表格不是视觉材料，即使有 before/after 列。
   - 图比句子更容易理解时再画：设计/系统如何工作、带各 PR 状态的 PR stack 或依赖链、修复前后、并排选项。绝不画状态列表、action item 列表、或没有连线的方框。同一个事实不要在文字或视觉中重复出现。
   - 每张图要一眼可读：最多 6 个框，每框最多 8 个词。标签用日常口语，不用 "Tests: pass" 这类标签。需要整句才能表达的事实放文字里，或不写。
   - 可见变化要内嵌截图/视频，而不只是链接。可见变化没有截图时，摘要行标 "No screenshot yet," 并说明屏幕上变了什么。图和图表只基于已有事实：连接关系用 Mermaid，数字用 `/visualize`。绝不编造数字，绝不画/生成未捕获过的屏幕图像。只链接实际存在的 artifact。

### 四、关键设计思想与规则

- **以用户为视角**：说对用户的影响，不报告过程细节；用用户能理解的名字。
- **决策 completeness 优先于简洁**：绝不为字数牺牲 item；回复长也要让用户仅凭回复就能决策。
- **严格区分 action item 与可自办工作**：只列用户能做的 call；不编造 call。
- **只读收集**：本轮不改代码、不启动任务、不发帖；视觉只来自已有产物。
- **事实核对**：数字核对来源，未知写 unknown，不编造数字/屏幕/链接。
- **视觉规范**：最多 6 框、每框 ≤8 词、标签口语化；不用表格冒充视觉；不重复事实；不画无连接方框、状态列表或 action item 列表。
- **图片优先**：摘要前先内嵌截图/视频，并附简短 bullet 摘要，每条独立成立。

### 五、文件构成

仅 `SKILL.md`。通过相对链接引用 `../bro/SKILL.md`（语气来源）和 `/visualize`（图表工具，非本 skill 内文件）。

### 六、与其他 Agent/Skill 的关系

源文件明确提及：
- **/bro**（`../bro/SKILL.md`）：借用其语气，不借用其任务。
- **/visualize**：用于数字类图表。
- **ketchup-video**：基于本 skill 的变体（README 和 ketchup-video 源文件均引用）。
- pstack README 将 `/ketchup` 列为“上一次消息以来发生什么、等待你什么”的直接调用 skill；`/poteto-mode` 会按需使用相关 skill（README 列表中包含 unslop 等，但未明确列 ketchup，不臆造）。

### 七、使用注意 / 局限

- 仅用户显式调用。
- 本轮只读；若用户需要执行操作，应使用其它 skill。
- 对“action item”的判定带主观性，但源文件给出了明确边界和例外。
- 摘要、item 字数指导为软约束，但“不能省略 item 或把列表压成计数”为硬规则。
- 需要访问 PR/CI/agent 当前状态；无访问时应写 unknown 或省略链接，不能编造。
- 视觉规范是强制性的设计约束，Markdown 表格不被接受为视觉材料。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: ketchup
description: "Catch the user up on what changed in this chat since their last message, in plain words and small visuals. List every item waiting on them with what they need to decide it from the reply alone. Use for /ketchup."
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: ketchup
description: "用平实语言和小图示，让用户了解自上次发言以来这个聊天中发生了什么变化。列出每一个等待用户的事项，并给出让他们仅凭这条回复就能决定所需的信息。用于 /ketchup。"
disable-model-invocation: true
---
```

---

<!--原文-->
> # Ketchup

<!--翻译-->
> # Ketchup（补进度）

---

<!--原文-->
> Catch the user up on what changed in this chat since the last message they wrote before `/ketchup`, and help them understand each change, not only where it stands.

<!--翻译-->
> 让用户了解自他们在 `/ketchup` 之前写下的最后一条消息以来、这个聊天中发生了什么变化，并帮助他们理解每项变化，而不仅仅知道它目前的状态。

---

<!--原文-->
> Then lay out every call waiting on them so they can make it from your reply alone.

<!--翻译-->
> 然后列出每一个等待用户做出的决定（call），使他们仅凭你的回复就能做出决定。

---

<!--原文-->
> Notifications and subagent results are not their messages.

<!--翻译-->
> 通知和子代理结果不算用户的消息。

---

<!--原文-->
> Assume the user remembers their last message and nothing after it.

<!--翻译-->
> 假定用户记得自己最后一条消息，但之后的任何内容都不记得。

---

<!--原文-->
> Use [`/bro`](../bro/SKILL.md)'s voice, not its task: plain words, short sentences, no jargon, like one person catching up another.

<!--翻译-->
> 使用 [`/bro`](../bro/SKILL.md) 的语气，而不是它的任务：用平实的词、短句、不要行话，像一个人给另一个人补进度那样。

---

<!--原文-->
> Say what changed for the user, not how you did it.

<!--翻译-->
> 说对用户而言什么变了，而不是你是怎么做的。

---

<!--原文-->
> Say "the tests pass", not "CI is green".

<!--翻译-->
> 说 "the tests pass"，而不是 "CI is green"。

---

<!--原文-->
> Leave out hashes, file paths, commands, build numbers, and test counts unless the user needs one to act.

<!--翻译-->
> 省略 hash、文件路径、命令、构建号和测试数量，除非用户需要其中某项来行动。

---

<!--原文-->
> Call each PR, branch, or agent by a name the user would know, not by a label you invented.

<!--翻译-->
> 用用户会认识的名字称呼每个 PR、分支或 agent，而不是用你发明的标签。

---

<!--原文-->
> If a fact needs context to make sense, give the context or leave the fact out.

<!--翻译-->
> 如果一个事实需要背景才能理解，就补上背景，或者删掉这个事实。

---

<!--原文-->
> ## Gather what changed

<!--翻译-->
> ## 收集变化

---

<!--原文-->
> Keep this turn read-only.

<!--翻译-->
> 本轮保持只读（read-only）。

---

<!--原文-->
> Make visuals only from what you already have: do not change code, start an app or a job, or post anything.

<!--翻译-->
> 只根据你已经拥有的内容制作视觉材料：不要修改代码、启动应用或任务，也不要发布任何东西。

---

<!--原文-->
> Collect your own work since that message, reports from subagents, and messages from anyone else in this chat.

<!--翻译-->
> 收集自那条消息以来你自己的工作、来自子代理的报告，以及这个聊天中其他任何人的消息。

---

<!--原文-->
> Check the current state of each PR, CI run, or agent this chat touched.

<!--翻译-->
> 检查这个聊天涉及的每个 PR、CI run 或 agent 的当前状态。

---

<!--原文-->
> Check each number you will show against the facts it comes from, and say so when you correct one.

<!--翻译-->
> 将你要展示的每个数字与其来源事实核对，并在更正某个数字时说明这一点。

---

<!--原文-->
> An action item is a call or step only the user can take, such as a product choice, an approval, an irreversible action, or access you lack.

<!--翻译-->
> action item（待办事项）是只有用户才能做的决定或步骤，例如产品选择、批准、不可逆操作，或你缺少的访问权限。

---

<!--原文-->
> Include any still waiting on the user, even one raised before their last message.

<!--翻译-->
> 包括任何仍在等待用户的事项，即使它是在用户最后一条消息之前提出的。

---

<!--原文-->
> Work you can still do yourself is not an action item.

<!--翻译-->
> 你自己仍能完成的工作不算 action item。

---

<!--原文-->
> Never make up a call to fill the reply.

<!--翻译-->
> 绝不要为了填充回复而编造一个 call。

---

<!--原文-->
> A step the user did not ask for and the work does not need is not an action item, unless it is irreversible and waiting on the user: give it one line and no visual.

<!--翻译-->
> 用户没有要求、工作也不需要的一步不算 action item，除非它不可逆且正等待用户：此时给一行文字，不加视觉材料。

---

<!--原文-->
> One call can cover many items, such as each PR in a set awaiting merge.

<!--翻译-->
> 一个 call 可以覆盖多个 item，例如一组等待合并的 PR 中的每一个。

---

<!--原文-->
> For each item, collect its link, what it changes for users, the evidence behind your pick, its risk, and your pick.

<!--翻译-->
> 对每个 item，收集它的链接、它对用户的变化、支持你选择（pick）的证据、它的风险，以及你的 pick。

---

<!--原文-->
> Write "unknown" for a fact the call needs that you do not know.

<!--翻译-->
> 对于一个 call 需要但你不知道的事实，写 "unknown"。

---

<!--原文-->
> Leave out a link you do not have.

<!--翻译-->
> 你没有的链接就省略。

---

<!--原文-->
> ## Write the reply

<!--翻译-->
> ## 撰写回复

---

<!--原文-->
> Spend words on the calls, not on the story.

<!--翻译-->
> 把文字花在 call 上，而不是花在故事上。

---

<!--原文-->
> Keep what happened under 100 words, not counting pictures, and shorter when less happened.

<!--翻译-->
> 把“发生了什么”控制在 100 词以内（不计图片），发生的事情较少时更短。

---

<!--原文-->
> Leave out work that changed nothing for the user.

<!--翻译-->
> 省略对用户没有任何改变的工作。

---

<!--原文-->
> Give each item about 30 words.

<!--翻译-->
> 每个 item 大约给 30 词。

---

<!--原文-->
> The reply grows with the number of items: two items need well under 150 words in all, not counting pictures, and thirty need far more.

<!--翻译-->
> 回复长度随 item 数量增长：两个 item 总计需要远低于 150 词（不计图片），三十个则需要多得多。

---

<!--原文-->
> Never cut items or shrink them to stay under a word count: no count in place of a list, and no link in place of an item.

<!--翻译-->
> 绝不要为了不超过字数限制而砍掉 item 或压缩它们：不能用计数代替列表，不能用链接代替 item。

---

<!--原文-->
> A link can add depth, but the reply alone must be enough to decide.

<!--翻译-->
> 链接可以增加深度，但仅凭回复本身必须足够做出决定。

---

<!--原文-->
> Open with one short sentence that names what waits on the user, or says nothing does.

<!--翻译-->
> 开头用一句简短的话点明等待用户的是什么，或者说明没有等待事项。

---

<!--原文-->
> The action items give the detail.

<!--翻译-->
> 细节由 action items 给出。

---

<!--原文-->
> If nothing happened and nothing waits on the user, say so and stop.

<!--翻译-->
> 如果什么都没发生，也没有任何等待用户的事项，就说明这一点并结束。

---

<!--原文-->
> Then show what happened, pictures first.

<!--翻译-->
> 然后展示发生了什么，图片优先。

---

<!--原文-->
> Embed inline the screenshots and videos the work produced, then any diagram that explains a change.

<!--翻译-->
> 内嵌工作产出的截图和视频，然后放任何能解释变化的图表。

---

<!--原文-->
> Then sum up in one short bullet per thing the user asked for: what came of it, and whether it is done, still running, failed, or not checked.

<!--翻译-->
> 然后用每个用户要求的事项一条短 bullet 来总结：结果是什么，以及它是 done（完成）、still running（仍在运行）、failed（失败）还是 not checked（未检查）。

---

<!--原文-->
> Write each line the way you would say it out loud: "Search was slow from a missing index", not "Search review: done" or "Slow search: missing index".

<!--翻译-->
> 每一行都按你会当面说出来的方式写："Search was slow from a missing index"，而不是 "Search review: done" 或 "Slow search: missing index"。

---

<!--原文-->
> Name any bug found and fixed on the way.

<!--翻译-->
> 点出过程中发现并修复的 bug。

---

<!--原文-->
> Each line must stay true when read alone.

<!--翻译-->
> 每一行在单独阅读时也必须成立。

---

<!--原文-->
> Never mark something done that still waits on the user, and leave out anything the action items say.

<!--翻译-->
> 仍等待用户的事情绝不能标为 done，并且不要重复 action items 已说的内容。

---

<!--原文-->
> Under the summary, give at most three short lines that change what the user knows or must do.

<!--翻译-->
> 在摘要下面，最多给三行短句，内容是会改变用户认知或用户必须采取行动的信息。

---

<!--原文-->
> Then name in one line any work left that you can do yourself.

<!--翻译-->
> 然后用一行写明任何你还可以自己完成的剩余工作。

---

<!--原文-->
> Then list the action items.

<!--翻译-->
> 然后列出 action items。

---

<!--原文-->
> Ask the call the user owns, such as merge, approve, or pick, and give your pick.

<!--翻译-->
> 提出由用户拥有的 call，例如 merge、approve 或 pick，并给出你的 pick。

---

<!--原文-->
> A step you would take first goes in your pick.

<!--翻译-->
> 你会首先采取的步骤写在 pick 里。

---

<!--原文-->
> So does anything that must happen first, and anything that cannot be undone.

<!--翻译-->
> 任何必须先行发生的事，以及任何不可撤销的事，也都写在 pick 里。

---

<!--原文-->
> Give the number or link of each PR, issue, or agent a call is about, also in a call between options.

<!--翻译-->
> 给出 call 涉及的每个 PR、issue 或 agent 的编号或链接；选项之间的 call 也要给出。

---

<!--原文-->
> Fit the shape to the call.

<!--翻译-->
> 让形式适配 call 本身。

---

<!--原文-->
> A call about one item is one bullet: the call, your pick, what it changes for users, the evidence behind your pick, and its risk, with the item named once.

<!--翻译-->
> 关于单个 item 的 call 写成一条 bullet：call、你的 pick、它对用户的变化、支持 pick 的证据，以及风险；item 只点名一次。

---

<!--原文-->
> When items share a call, write the call and your pick once, then give each item its own bullet, riskiest first: its link and name, what it changes for users, the evidence behind your pick, and its risk.

<!--翻译-->
> 当多个 item 共享一个 call 时，把 call 和你的 pick 写一次，然后给每个 item 一条自己的 bullet，按风险从高到低排列：它的链接和名称、它对用户的变化、支持你 pick 的证据，以及它的风险。

---

<!--原文-->
> Name an item's pick only where it differs from the call's.

<!--翻译-->
> 仅当某个 item 的 pick 与 call 的 pick 不同时，才写出该 item 的 pick。

---

<!--原文-->
> Give each item's risk even when it is low, such as "Low risk: only the colors change."

<!--翻译-->
> 每个 item 都要给出风险，即使风险很低，例如 "Low risk: only the colors change."

---

<!--原文-->
> Say what waiting costs only when it is more than a delay, such as a deadline or lost data.

<!--翻译-->
> 只有当等待的代价超过单纯延迟（例如截止时间或数据丢失）时，才说明等待的代价。

---

<!--原文-->
> For a call between options, give every option the work weighed, each with what it gets the user and what it costs, and the current state when there is one.

<!--翻译-->
> 对于选项之间的 call，给出工作权衡过的每个选项，每个都说明它给用户带来什么、成本是什么，以及存在时的当前状态。

---

<!--原文-->
> Those costs are the call's risk, so add no separate risk line.

<!--翻译-->
> 这些成本就是该 call 的风险，因此不要另加一行风险。

---

<!--原文-->
> When the screenshots above show the options, write each option's gain and cost under its screenshot.

<!--翻译-->
> 当上面的截图展示了各个选项时，把每个选项的收益和成本写在它对应的截图下面。

---

<!--原文-->
> ## Visuals

<!--翻译-->
> ## 视觉材料

---

<!--原文-->
> A visual is a picture: a screenshot, a video, a Mermaid diagram, a chart or diagram from `/visualize`, or a generated image.

<!--翻译-->
> 视觉材料就是一张图片：截图、视频、Mermaid 图、来自 `/visualize` 的图表或图片，或者生成的图像。

---

<!--原文-->
> A Markdown table is not a visual, even with before and after columns.

<!--翻译-->
> Markdown 表格不算视觉材料，即使带有 before 和 after 列也不行。

---

<!--原文-->
> When something is easier to grasp as a picture than as sentences, draw it: how a design or system works, a PR stack or dependency chain with each PR's state, a before and after of a fix, or options side by side.

<!--翻译-->
> 当某件事用图比用句子更容易理解时，就画出来：设计或系统如何工作、带有每个 PR 状态的 PR 栈或依赖链、一次修复的前后对比，或并排展示的选项。

---

<!--原文-->
> Never draw a status list, a list of action items, or boxes with nothing connecting them.

<!--翻译-->
> 绝不画状态列表、action item 列表，或没有任何连线的方框。

---

<!--原文-->
> Never give a fact twice, in text or across visuals.

<!--翻译-->
> 绝不要重复给出同一个事实，无论是文字中还是多个视觉材料之间。

---

<!--原文-->
> Keep each visual small enough to read at a glance: at most six boxes, with at most eight words in each.

<!--翻译-->
> 每个视觉材料都要小到一眼可读：最多 6 个方框，每个方框最多 8 个词。

---

<!--原文-->
> Write labels as plain words a person would say, not tags like "Tests: pass".

<!--翻译-->
> 标签用人们会说的平实词语，不要用 "Tests: pass" 这样的标签。

---

<!--原文-->
> A fact that needs a sentence belongs in the text, or nowhere.

<!--翻译-->
> 需要一整句话才能表达的事实应放在文字里，或者不出现。

---

<!--原文-->
> Embed screenshots and videos inline when the change is visible, not only as links.

<!--翻译-->
> 当变化可见时，把截图和视频内嵌，而不只是给链接。

---

<!--原文-->
> If a visible change has none, mark its summary line "No screenshot yet," and say there what changed on screen.

<!--翻译-->
> 如果某个可见变化没有截图/视频，就在它的摘要行标注 "No screenshot yet,"，并在那里说明屏幕上发生了什么变化。

---

<!--原文-->
> Draw diagrams and charts from facts you have: a Mermaid diagram for how things connect and a `/visualize` chart for numbers.

<!--翻译-->
> 用你已有的事实来画图和图表：连接关系用 Mermaid 图，数字用 `/visualize` 图表。

---

<!--原文-->
> Never invent a number, and never draw or generate a picture of a screen you did not capture.

<!--翻译-->
> 绝不编造数字，绝不绘制或生成一张你没有捕获过的屏幕图片。

---

<!--原文-->
> Link only artifacts that exist.

<!--翻译-->
> 只链接实际存在的 artifact。
