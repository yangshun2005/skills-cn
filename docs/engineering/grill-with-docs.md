## 功能说明

`grill-with-docs` 会就一个方案或设计对你进行访谈，直到你和 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 对它有同一理解，并在过程中把词汇和关键决策写入你的仓库。它运行的是与 [grill-me](https://aihero.dev/skills-grill-me) 相同的访谈（一轮提问，然后等待，再下一轮），只是面向代码库。

它是**[有状态的](https://www.aihero.dev/ai-coding-dictionary/stateful)**。其他所有访谈技能都把[会话](https://www.aihero.dev/ai-coding-dictionary/session)留在你脑子里；这个技能会在磁盘上留下文件。一个术语确定后，技能立即写入 `GLOSSARY.md`，而不是最后批量写入。一个决策通过三道关卡后，技能将其写为 ADR。这就是全部区别，也正是这个技能大多数麻烦的来源。产物是真实仓库中的真实文件，所以它们可能在你期望时缺失，也可能在多人写入时发生漂移。

## 何时使用

你需要输入 `/grill-with-docs` 来调用它，agent 不会自行使用。

在变更开始时、在仓库中、当方案仍然模糊且事物的用词尚未确定时使用它。它是单会话工具。选择哪个访谈技能取决于你面对的情况：

| 你的情况 | 使用 |
| --- | --- |
| 你根本不在工作目录中工作 | [grill-me](https://aihero.dev/skills-grill-me) |
| 有一个仓库，以及一个可在单会话中确定的变更 | `grill-with-docs` |
| 工作量太大，无法在一个会话中完成（全新构建、大型功能） | [wayfinder](https://aihero.dev/skills-wayfinder) |
| 仓库完全没有领域文档，也没有特定功能想法 | `grill-with-docs`，面向仓库而非某个变更 |
| 决策受阻于他人头脑中的知识 | [to-questionnaire](https://aihero.dev/skills-to-questionnaire) |

wayfinder 的分界取决于会话数量：`/grill-with-docs` 用于单会话规划，`/wayfinder` 用于多会话规划。

## 前提条件

该技能会写入你的仓库，所以你需要在一个可以安全写入的位置。已确定的术语写入根目录的 `GLOSSARY.md` 词汇表，或者如果根目录的 `GLOSSARY-MAP.md` 将仓库标记为多上下文，则写入相关上下文的 `GLOSSARY.md`。决策写入 `docs/adr/`。技能只在需要时创建这两者。在第一个术语或决策确定之前，什么都不存在，所以你无需提前设置任何东西。

它还需要另外两个技能存在，因为它自己的 `SKILL.md` 只有一行，委托给它们。[grilling](https://aihero.dev/skills-grilling) 提供访谈，[domain-modeling](https://aihero.dev/skills-domain-modeling) 提供写入。只安装 `grill-with-docs` 会得到一个无法工作的技能。

## 书面记录

一次会话产生三样东西，它们并不等价。

| 确定了什么 | 落到哪里 |
| --- | --- |
| 一个术语：项目对某事物的自有词汇 | `GLOSSARY.md`，内联，确定的那一刻 |
| 一个难以逆转、脱离上下文令人意外、且是真正权衡的决策 | `docs/adr/` 下的一个 ADR |
| 你决定的其他一切 | 对话中，别处没有 |

第三行最容易让人踩坑。`GLOSSARY.md` 只是词汇表。它不包含实现细节、不包含 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)、不包含草稿笔记。ADR 需要同时满足三个条件，所以大多数决策不符合，大多数会话不产生任何 ADR。一次会话产出更清晰的词汇表和零个 ADR 是按设计工作的，但这意味着你达成的大部分内容只存在于你达成它的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)中。把同一段对话交给 [to-spec](https://aihero.dev/skills-to-spec)，而不是[清除](https://www.aihero.dev/ai-coding-dictionary/clearing)它。

词汇表是主要输出。这个技能构建领域语言：项目自己的词汇，一次达成一致，这样你、agent 和同事不必再重新推导。并非所有人都同意这能提升 agent 表现。最强的反对意见是：一个术语及其平实英文展开从[模型](https://www.aihero.dev/ai-coding-dictionary/model)得到相同结果，词汇主要缩短的是共享它的人类之间的沟通。按此观点，词汇表仍然有价值，但价值归于人类。

## 常见问题

**我应该用这个还是 `/wayfinder`？**
范围决定。凡能在单会话中确定的用这个；当工作量太大无法在一个会话中完成时用 [wayfinder](https://aihero.dev/skills-wayfinder)，它先把工作绘制成决策 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 地图。Wayfinder 更慢、更密集，在一个范围明确的功能上使用它是常见错误。它不替代这个技能，并且它可以为地图中适合单会话的部分启动一次访谈会话。

**它运行了，但没有出现 `GLOSSARY.md`，也没有 ADR。**
有两个已知原因。第一是没有东西符合条件。ADR 需要全部三道关卡，而一次关于没有新词汇的变更的会话没有东西可写。第二是真正的 bug。当技能在另一个编排层内运行（spec 驱动开发包装器、多 agent 框架、将技能作为他人流水线中一步调用的规则）时，用户报告文件写入那一半静默不发生，而访谈仍然运行。该 bug 已提交但未修复。如果你处于这种设置中，在信任会话输出之前检查工作目录。

**它一次性问了所有问题，没有建议，也从未提到 `GLOSSARY.md`。**
那是技能未能加载它的两个依赖。因为 `SKILL.md` 是一行委托，没有加载 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 的 agent 会猜测访谈的含义，你就得到一次性所有问题、没有结构。部分加载更令人困惑。`grilling` 加载了，`domain-modeling` 没有，你得到一次好的访谈但没有书面记录。发生频率取决于模型和 [effort](https://www.aihero.dev/ai-coding-dictionary/effort) 级别，这是关于此技能报告最多的问题。如果你怀疑如此，直接问 agent 它加载了哪些技能。

**我其他的决策都去哪了？**
只在对话中。这是关于此技能最严重的未解决投诉。词汇表不是 spec，大多数答案不值得一个 ADR，也没有记录将每个已确定的答案链接到 spec、ticket 和测试。后续步骤会把精确答案（排序保证、否定需求、数值默认值）软化成更弱的文字，结果可能看起来完整却缺失了你决定的东西。目前，保留会话并直接喂给 [to-spec](https://aihero.dev/skills-to-spec)。然后对照你自己的答案重新阅读 spec，而不是假设它捕获了它们。

**我可以把它指向一个完全没有文档的现有仓库吗？**
可以。这是适合没有 ADR、没有领域语言、没有设计原则的代码库的技能：调用它并说"帮我为我的仓库写文档"。用户常将其与 [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 搭配，用于构建或修复 `GLOSSARY.md`。预期需要引导它。它阅读代码并就发现的内容问你，你决定代码库中已有的哪些词是正确的。

**会话结束时我该做什么？**
技能的结束消息通常是开放式的，这是一个已知问题。在主流程中，答案是同一对话中的 [to-spec](https://aihero.dev/skills-to-spec)。如果变更小到可以立即构建，直接去 [implement](https://aihero.dev/skills-implement)。

**为什么叫这个名字？**
没人对这个名字满意。有一个开放建议将其重命名为 `grill-domain-model`，这更准确地描述了行为。此事没有进展。如果重命名落地，文档页面随之移动，URL 会改变。

## 工作正常的标志

- `GLOSSARY.md` 在会话*期间*逐术语变化，而不是最后一次性出现。
- 词汇表读起来是纯词汇（你项目的词及紧凑定义），不包含实现细节或类似 spec 的文字。
- 代码库能回答的问题通过阅读代码库来回答，而不是问你。
- 你得到很少或没有 ADR，得到的那些是你不想再争论的决策。
- 它挑战你使用的一个词，因为你现有的词汇表对它有不同的定义。

## 所在位置

`grill-with-docs` 是主构建链的头部：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

它在任何东西被写成 spec 之前。它产生共享理解和已确定的词汇，[to-spec](https://aihero.dev/skills-to-spec) 随后综合这些而无需再次访谈你。它的近邻是 [grill-me](https://aihero.dev/skills-grill-me)（相同访谈，但没有仓库和文件）和 [domain-modeling](https://aihero.dev/skills-domain-modeling)（它驱动的词汇表和 ADR 纪律）；两者都使用 [grilling](https://aihero.dev/skills-grilling) 原语进行访谈。在它上游，[wayfinder](https://aihero.dev/skills-wayfinder) 绘制对单会话来说太大的工作，并可将地图的部分交回给它。当你不确定哪个技能或流程适合时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。