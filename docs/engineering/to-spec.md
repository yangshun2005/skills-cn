## 功能说明

`to-spec` 把你刚完成的对话转成一份 **[spec](https://www.aihero.dev/ai-coding-dictionary/spec)**，并作为单个 Issue 发布到你的 Issue 跟踪器。

它不会采访你。当你调用它时，决策已经做完。所以它综合已知信息（来自对话线程、代码库、你的 `GLOSSARY.md` 和 ADR），不会开启新一轮提问。spec 记录你已经做出的决策，不是做新决策的地方。

## 何时使用

你需要输入 `/to-spec` 来调用；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行使用它。

当构建工作太大、一个 agent [会话](https://www.aihero.dev/ai-coding-dictionary/session)装不下、必须拆到多个会话时使用。这就是全部触发条件：

| 你的状态 | 该运行什么 |
| --- | --- |
| 还没做任何决策 | 先运行 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 已决策，工作能装进一个[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window) | [implement](https://aihero.dev/skills-implement)：跳过 spec |
| 已决策，工作跨多个会话 | `/to-spec`，然后 [to-tickets](https://aihero.dev/skills-to-tickets) |
| [wayfinder](https://aihero.dev/skills-wayfinder) 地图已澄清 | `/to-spec #<map_issue>` |

## 前置条件

`to-spec` 把 spec 作为 Issue 发布，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先为此仓库配置跟踪器和分诊标签词汇。两种跟踪器都行：GitHub 这样的真实跟踪器，或 `.scratch/` 下的本地 Markdown 文件（无需额外配置）。

## spec 是决策记录

spec 存在是因为上下文窗口会结束。你在[追问](https://www.aihero.dev/ai-coding-dictionary/grilling)过程中敲定了许多事：解决方案的形态、你论证过的选择、你刻意拒绝的东西。这些都在一段你即将清空的对话里。spec 把它们保留下来。

所以 spec 不验证也不决定任何事。它用你项目自己的词汇记录你的决策，让新会话无需你重新解释就能接手。如果 spec 写了你从未说过的东西，那就是缺陷。

## 先定接缝，再写正文

动笔之前，`to-spec` 先勾勒功能将被测试的**接缝**，并与你确认。它优先用已有接缝而非新接缝，并选它能选的最高接缝。一个变更的理想接缝数是一个。

其他技能之后会使用这些商定的接缝。[tdd](https://aihero.dev/skills-tdd) 只在事先商定的接缝上工作。[code-review](https://aihero.dev/skills-code-review) 对照 spec 审查 diff，所以没人商定的接缝会变成审查发现。两个连接都经过本文档。这就是为什么你要在这里认真对待接缝讨论，不要留到实现阶段。

## 常见问题

**`/to-prd` 去哪了？**
就是这个技能，在 v1.1 中改名了。"Spec" 现在是贯穿始终的唯一术语，旧的 `to-prd` slug 不再可用，请用新名字重新安装。旧词汇被 *spec* 和 *tickets* 这对词取代。spec 是目的地和固定它的决策。[tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) 是到达那里的步骤。如果改变方向，删除未完成的 ticket，保留 spec。

**为什么 spec 会得到 `ready-for-agent` 标签？我不想让 agent 据此实现。**
该标签意思是"无需进一步分诊"：文档足够完整，agent 可以据此工作。它标记的是输入，不是工单。但轮询 `ready-for-agent` 的 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) agent 看不出这个区别。它们会试图一次构建整个 spec，而不是拾取 ticket 切片。这是该技能被报告最多的问题。在改变之前，请在 AFK agent 的提示中明确排除父 spec，或在 `/to-tickets` 运行后移除该标签。

**为什么不直接从追问到 `/to-tickets`，跳过 spec？**
通常你应该这么做。spec 只在多会话工作中值得这一步。它的价值在于 ticket 是一次性的，spec 不是。每个 ticket 按一个全新上下文窗口的大小设计，然后被删除或关闭，而 spec 保留为记录其背后推理的唯一地方。对单会话变更，这什么也给不了你，还要多付一次综合步骤，[模型](https://www.aihero.dev/ai-coding-dictionary/model)可能在此漂移。从追问直接到 `/implement`。

**我刚完成一个 wayfinder 地图。该喂给它什么？**
给它主地图 Issue，`/to-spec #<map_issue>`，不是单个决策 ticket。[wayfinder](https://aihero.dev/skills-wayfinder) 产生的决策分散在地图中，不是交付物。`to-spec` 把它们合并成一份可据以构建的文档。如果把地图直接循环进 `/implement`，你会丢掉这一步。

**spec 是给我审查的，还是只给 agent 的？**
主要给 agent，读起来也像：完整、密集、满是引用。读接缝和范围外部分。在这两处，错误决策现在最容易发现，以后最难发现。人们确实抱怨要读全文，也没有摘要模式。但如果 spec 让你意外，说明追问太浅；不是 spec 太长。

**ticket 开始后，spec 保持冻结，还是让 agent 重写？**
没有什么让它保持同步。实践中它是你当时所知内容的快照，实现第一次教会你东西时就过时了。工作发布后把它当作一次性产物。你的 `GLOSSARY.md` 和 ADR 才是应长期保留的文件。如果实现中学到应长期保留的东西，放到那里，不要放到编辑过的 spec 里。

**我的工作是重构或模块边界，不是功能。模板合适吗？**
不太合适，这是已知限制。模板严重依赖用户故事，不适合架构工作。你最终会围绕真正关于接口和不变量的决策写没人要求的用户故事。改用实现决策和测试决策部分。通过 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 把持久的架构决策记录为 ADR，不要放在 spec 里。

**它会检查跟踪器中的相关工作，或引用它遵循的 ADR 吗？**
两者都不会。它会读取并遵循所涉领域的 ADR，但不链接它们。它写之前也不搜索跟踪器中重叠的 Issue，所以 spec 可能与别人已提交的工作重复，且没有警告。如果该领域繁忙，请先自行搜索跟踪器。

**`/to-tickets` 读不了我的 spec：它一直截断。**
跟踪器 Issue 可能无法完整返回很大的 spec，也没有本地副本可用。要解决，不要在 `/to-spec` 和 `/to-tickets` 之间[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)或[压缩](https://www.aihero.dev/ai-coding-dictionary/compaction)。在同一窗口运行它们，`/to-tickets` 就永远不必再次获取 spec。

## 工作正常的标志

- 它开始写，而不是问你新一轮问题。
- 写之前给你看接缝，并尽可能少地提议。
- 使用你项目的名词，不是通用产品管理模板。
- 你记得其中每个决策。它没有为填充章节而编造。
- 范围外部分列出真实的东西。你拒绝的东西通常是页面上最有用的几行。

## 所处位置

`to-spec` 是主构建链中的一步，但只在多会话分支上：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

上游，[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 做出本技能只负责记录的决策，完成的 [wayfinder](https://aihero.dev/skills-wayfinder) 地图在此加入链条。下游，[to-tickets](https://aihero.dev/skills-to-tickets) 把 spec 切成曳光弹 ticket，供 [implement](https://aihero.dev/skills-implement) 构建。不确定哪个技能或流程合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。