# unslop -- 去除 AI 写作痕迹的改写规则

> 扫描并改写文本中的 AI 套路模式，在保留原意和语气的前提下让文字更直接、具体、去腔调。

| 项目 | 内容 |
| --- | --- |
| 源文件 | [../../../skills/unslop/SKILL.md](../../../skills/unslop/SKILL.md) |
| 类型 | Skill |
| 调用方式 | 用户显式调用（user-invoked，`disable-model-invocation: true`） |
| 含子文件 | 无 |

## 目录

- [第一部分：中文详细总结](#第一部分中文详细总结)
- [第二部分：原文与翻译](#第二部分原文与翻译)

## 第一部分：中文详细总结

### 一、概述

unslop 是文本清理改写 skill，用于从任何写作中去除“AI 味”。工作方式是先扫描一组明确的模式规则，再改写文本，同时保留原意并匹配目标语气。规则带稳定编号，供其它 skill 引用。

### 二、调用方式与触发场景

- frontmatter `disable-model-invocation: true`，只能用户显式调用。
- description：从任何写作中剪除 AI 痕迹（Cut AI tells from any writing）。
- README：`/unslop` 用于清理写作中的 AI 痕迹，并指出 `/poteto-mode` 会在需要时调用 unslop；blast-radius 也要求写回时经过 `unslop`。

### 三、核心流程与机制

- **流程**：编辑文本以去除 AI 模式；扫描下列模式，然后改写；保留含义、匹配预期语气。
- **编号稳定性**：规则编号是稳定 ID，其它 skill 会引用。被删除的规则会留下空号（因此编号不连续：3, 5, 7-20, 22-33）。
- **规则类别**（按编号）：
  - 3：不加无事实信息的结尾 -ing 短语（"highlighting...", "ensuring..."）。
  - 5：不用模糊归因（"experts believe"），点名来源或删除。
  - 7：禁用 AI 词汇：additionally、crucial、delve、enhance、foster、landscape、pivotal、showcase、testament、underscore、vibrant。
  - 8：用 "is" / "has"，不用 "serves as"、"stands as"、"boasts"、"features"。
  - 9：不用 "not just X, but Y"，直接陈述要点。
  - 10：不要强行凑三样。
  - 11：同一事物只用一个名字并重复使用。
  - 12：除非 X、Y 处在真实尺度上，否则不用 "from X to Y"。
  - 13：不用 em dash / en dash / 充当破折号的连字符，也不用括号替代；用句号或逗号。
  - 14：冒号只用于列表或例子之前，不用于句中作连接词。
  - 15：不要给每个专有名词或缩写加粗。
  - 16：不用加粗标签加冒号复述本行（"**Performance:** Performance improved..."）；以句号结尾并补充新细节的加粗开头可以。
  - 17：标题用 sentence case（句首大写）。
  - 18：不用装饰性 emoji。
  - 19：用直引号（straight quotes）。
  - 20：不用 chatbot 套话（"I hope this helps!"、"Let me know if..."）。
  - 22：不用赞美或同意式开场白，直接回应。
  - 23：删填充词："In order to" 改 "to"，删 "it is important to note that"。
  - 24：最多一个 hedge（模糊限定），例如 "may"。
  - 25：不用泛泛的结尾，陈述具体计划或事实。
  - 26：不用抽象隐喻名词：substrate、wedge、vector、nexus、primitive、harness、surface、scaffolding、paradigm、ratchet、north star、flywheel；使用具体的词。
  - 27：说它做什么，不说感觉如何；点名机制或数字；删掉可原样出现在其它项目文档里的句子。
  - 28：一句话一个想法；读者需要重读的句子拆开。
  - 29：主动语态；点名行动者，除非未知或不重要。
  - 30：删副词或换更强动词；给出数字。
  - 31：用平实词："use" 而非 "utilize" 或 "leverage"。
  - 32：不用隐喻、格言、拟人化代码；有字面表达时不用比喻性动词。
  - 33：写完整句子，保留冠词和动词；把箭头和缩写展开。

### 四、关键设计思想与规则

- **稳定 ID 设计**：编号是供其他 skill 引用的契约，删除规则留空号而非重排，保证外部引用不漂移。
- **保留语义与语气**：改写前提是 preserve meaning、match intended tone。
- **正反例兼具**：规则中给出禁用词列表与反例示例，可直接作为检查清单。
- **强调具体性**：机制、数字、行动者、平实词、完整句子、具体结论，反对抽象隐喻和模糊归因。
- **排版规范绑定**：标题大小写、引号形态、加粗、emoji、破折号、冒号等格式问题也纳入“slop”治理。
- **面向 AI 语料特征**：针对 LLM 常见套话（chatbot 短语、三段式、填充词、hedge、加粗标签、泛化结论）。

### 五、文件构成

仅 `SKILL.md`，无脚本或子文件。规则编号存在空缺（缺失 1、2、4、6、21 等），原文明确说明是已删除规则留下的空号。

### 六、与其他 Agent/Skill 的关系

源文件明确提及：
- 规则的稳定编号会被其它 skill 引用（未点名具体 skill）。
- pstack README：`/poteto-mode` 在需要时会运行 `unslop`；`/unslop` 可独立调用。
- **blast-radius** skill 要求其交接文档（writeup）通过 `unslop` 处理。
- 本 skill 本身未点名其它 skill。

### 七、使用注意 / 局限

- 仅用户显式调用。
- 规则列表存在空号是设计使然，不是遗漏。
- 规则偏向英文写作（词汇、单复数、sentence case、straight quotes 等），对非英文文本的适用性需按语气调整。
- 改写必须保留含义与语气，不应为去 slop 改变事实内容。
- 编号引用需谨慎，因为部分编号已废弃。

## 第二部分：原文与翻译

### SKILL.md

---

<!--原文-->
```yaml
---
name: unslop
description: Cut AI tells from any writing.
disable-model-invocation: true
---
```

<!--翻译-->
```yaml
---
name: unslop
description: 从任何写作中去除 AI 的痕迹（AI tells）。
disable-model-invocation: true
---
```

---

<!--原文-->
> # Unslop

<!--翻译-->
> # Unslop（去 AI 味）

---

<!--原文-->
> Edit text to remove AI patterns. Scan for the patterns below, then rewrite. Preserve meaning and match the intended tone.

<!--翻译-->
> 编辑文本以去除 AI 模式。扫描下面列出的模式，然后改写。保留原意，并匹配预期的语气。

---

<!--原文-->
> Rule numbers are stable ids that other skills cite. A removed rule leaves a gap.

<!--翻译-->
> 规则编号是其它 skill 引用的稳定 ID。被删除的规则会留下空号。

---

<!--原文-->
> 3. No trailing "-ing" phrases that add no fact ("highlighting...", "ensuring...").

<!--翻译-->
> 3. 不要使用不增加任何事实信息的结尾 "-ing" 短语（"highlighting..."、"ensuring..."）。

---

<!--原文-->
> 5. No vague attributions ("experts believe"). Name the source or delete.

<!--翻译-->
> 5. 不要模糊归因（"experts believe"）。点名来源，或者删除。

---

<!--原文-->
> 7. No AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.

<!--翻译-->
> 7. 不要使用 AI 词汇：additionally、crucial、delve、enhance、foster、landscape、pivotal、showcase、testament、underscore、vibrant。

---

<!--原文-->
> 8. Say "is" or "has", not "serves as", "stands as", "boasts", "features".

<!--翻译-->
> 8. 说 "is" 或 "has"，不要说 "serves as"、"stands as"、"boasts"、"features"。

---

<!--原文-->
> 9. No "not just X, but Y". State the point.

<!--翻译-->
> 9. 不要用 "not just X, but Y"。直接陈述要点。

---

<!--原文-->
> 10. Don't force ideas into threes.

<!--翻译-->
> 10. 不要强行把想法凑成三样。

---

<!--原文-->
> 11. One name per thing. Repeat it.

<!--翻译-->
> 11. 每个事物只用一种名称。重复使用它。

---

<!--原文-->
> 12. No "from X to Y" unless X and Y sit on a real scale.

<!--翻译-->
> 12. 除非 X 和 Y 处在真实存在的尺度上，否则不要用 "from X to Y"。

---

<!--原文-->
> 13. No em dashes, en dashes, or hyphens used as dashes, and no parentheses in their place. Use a period or a comma.

<!--翻译-->
> 13. 不要使用 em dash、en dash 或充当破折号的连字符，也不要用括号来代替它们。用句号或逗号。

---

<!--原文-->
> 14. A colon goes before a list or an example, never mid-sentence as a connector.

<!--翻译-->
> 14. 冒号只放在列表或例子之前，绝不要在句子中间当作连接词。

---

<!--原文-->
> 15. Don't bold every proper noun or acronym.

<!--翻译-->
> 15. 不要给每个专有名词或缩写加粗。

---

<!--原文-->
> 16. No bold label and colon that restates its line ("**Performance:** Performance improved..."). A bold lead-in that ends in a period and adds new detail is fine.

<!--翻译-->
> 16. 不要用“加粗标签加冒号”来复述本行内容（"**Performance:** Performance improved..."）。以句号结尾并补充新细节的加粗开头是可以的。

---

<!--原文-->
> 17. Sentence case headings.

<!--翻译-->
> 17. 标题使用 sentence case（仅句首大写）。

---

<!--原文-->
> 18. No decorative emojis.

<!--翻译-->
> 18. 不要使用装饰性 emoji。

---

<!--原文-->
> 19. Straight quotes.

<!--翻译-->
> 19. 使用直引号（straight quotes）。

---

<!--原文-->
> 20. No chatbot phrases ("I hope this helps!", "Let me know if...").

<!--翻译-->
> 20. 不要使用聊天机器人套话（"I hope this helps!"、"Let me know if..."）。

---

<!--原文-->
> 22. No praise or agreement openers. Respond directly.

<!--翻译-->
> 22. 不要用赞美或表示同意的话作为开场。直接回应。

---

<!--原文-->
> 23. Cut filler. "In order to" becomes "to". Delete "it is important to note that".

<!--翻译-->
> 23. 删掉填充词。"In order to" 改成 "to"。删掉 "it is important to note that"。

---

<!--原文-->
> 24. One hedge at most: "may".

<!--翻译-->
> 24. 最多使用一个模糊限定（hedge），例如 "may"。

---

<!--原文-->
> 25. No generic conclusions. State specific plans or facts.

<!--翻译-->
> 25. 不要泛泛的结论。陈述具体的计划或事实。

---

<!--原文-->
> 26. No abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel. Use the concrete word.

<!--翻译-->
> 26. 不要使用抽象隐喻名词：substrate、wedge、vector、nexus、primitive、harness、surface、scaffolding、paradigm、ratchet、north star、flywheel。使用具体的词。

---

<!--原文-->
> 27. Say what it does, not how it feels. Name the mechanism or the number. Cut a sentence that could appear unchanged in another project's docs.

<!--翻译-->
> 27. 说它做什么，而不是它给人什么感觉。点名机制或数字。删掉一句可以原封不动出现在另一个项目文档里的句子。

---

<!--原文-->
> 28. One idea per sentence. Split a sentence the reader has to reread.

<!--翻译-->
> 28. 一句话只表达一个想法。把读者需要重读的句子拆开。

---

<!--原文-->
> 29. Active voice. Name the actor unless it is unknown or doesn't matter.

<!--翻译-->
> 29. 使用主动语态。点名行动者，除非它未知或不重要。

---

<!--原文-->
> 30. Cut adverbs or use a stronger verb. Give the number.

<!--翻译-->
> 30. 删掉副词或换用更强的动词。给出数字。

---

<!--原文-->
> 31. Use the plain word: "use", not "utilize" or "leverage".

<!--翻译-->
> 31. 使用平实的词：用 "use"，不用 "utilize" 或 "leverage"。

---

<!--原文-->
> 32. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.

<!--翻译-->
> 32. 在有字面表达可用时，不要使用隐喻、格言、拟人化的代码或比喻性动词。

---

<!--原文-->
> 33. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations.

<!--翻译-->
> 33. 写出包含冠词和动词的完整句子。把箭头和缩写展开写出来。
