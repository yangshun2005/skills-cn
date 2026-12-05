## 功能说明

`research` 通过阅读掌握答案的原始来源来回答问题，然后在仓库中留下一个带引用的 Markdown 文件。它只依据**[一手来源](https://www.aihero.dev/ai-coding-dictionary/primary-source)**工作：官方文档、源代码、规范、第一方 API。它把每条论断追溯到掌握该论断的来源，因此当 API 自身的文档可访问时，它不会复述某篇博客文章对该 API 的说法。

它不在对话中直接回答你。输出是一个文件，写在仓库已有此类笔记的位置，每条论断都带链接。你得到的是一份可以反馈、可以交给另一个 agent、也可以丢弃的文档，而不是一个在[会话](https://www.aihero.dev/ai-coding-dictionary/session)结束后就消失的答案。

## 何时使用

输入 `/research`，或当任务变成阅读性的跑腿工作时，[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 会自动使用它。

当下一步是*从工作目录之外弄清某件事*（第三方 API 的行为、规范怎么说、某个版本说法是否成立），而你又不想为此中断自己的线程时，就用它。你需要什么决定了用哪个技能：

| 你需要什么 | 使用 |
| --- | --- |
| 某个决策正在等待的外部事实 | `research` |
| 通过访谈*与你一起*做出的决策 | [grilling](https://aihero.dev/skills-grilling) |
| 写入 `GLOSSARY.md` 和 ADR 的持久架构决策 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 弄清某种方法在你的代码库中是否可行 | [prototype](https://aihero.dev/skills-prototype) |
| 大到一次会话装不下的计划 | [wayfinder](https://aihero.dev/skills-wayfinder) |

`research` 与 `grill-with-docs` 的分界线是**返回内容的保质期**。研究产出的是短命事实，比如这个库的认证机制本周的行为。ADR 记录的是你要长期保留的决策。如果你产出的是决策而非事实，你是在 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling)，不是在做研究。

## 委托跑腿

阅读以**后台 agent** 方式运行。它把每条论断追溯到一手来源、写一个 Markdown 文件并回报时，你可以继续工作。研究是你委托出去的跑腿工作，不是你外包出去的思考。你得到一份可以据以质询、规划或设计的文档，决策仍由你做。

没有任何机制阻止后台 agent 再派生自己的后台 agent。这是该技能记录最充分的问题。

文件放在哪里由仓库决定，不由技能决定。它遵循已有的笔记惯例。如果没有惯例，它选一个合理位置并告诉你路径。每次运行写一个文件。

## 常见问题

**它派生了第二个 research agent。这是正常的吗？**

不正常。这是一个未修复的 bug，[issue #530](https://github.com/mattpocock/skills/issues/530)。该技能告诉调用方启动一个后台 agent，但没有限制 agent 类型。于是调用方启动一个 `general-purpose` agent，后者拥有 `Agent` 工具和同样的指令，于是又执行一遍。一位报告者测得，单个研究任务在三次重叠运行中花费约 450k [token](https://www.aihero.dev/ai-coding-dictionary/token)，重复的那次在半小时后完成，而用户看不到它。这在 Claude Code 之外也会发生。用户确认在 Codex 配 GPT-5.6-sol 时出现同样的嵌套。目前没有已发布的修复。用户自行给已安装的副本打了补丁，加了一行告诉已经是 [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) 的 agent 自己完成工作。这有帮助，但只是指令，不是结构性修复。调用该技能后，留意你的后台任务列表，停掉重复的那个。

相反的失败也会发生。如果你的全局指令禁止 agent 再次委托工作，后台 agent 会拒绝任务，技能什么也不做，也不告诉你。

**文件应该放在哪里，要提交吗？**

技能把文件放在仓库已有笔记的位置，没有更多意见。社区观点基本一致：保留 ADR，不保留研究文件。一个 Discord 讨论帖把这点说得最清楚："ADR 要。其他一切做完后归档或删除。否则它会变成工作残渣，如果你已经偏离了规范/研究，还可能污染未来的仓库读取。"研究文件记录的是写作当天为真的事，所以过期的文件比没有更糟。总体而言，这些文件不该进 git，也没有标准存放位置。人们改用 Obsidian、独立的知识仓库或 issue 跟踪器。

**什么算"高可信"一手来源，由谁决定？**

由[模型](https://www.aihero.dev/ai-coding-dictionary/model)决定。技能只列出合格来源的*种类*（官方文档、源代码、规范、第一方 API），没有允许列表、没有域名门槛、没有验证环节。这是该技能最初提出时最强烈的反对意见，至今无人公开回应："五个研究 subagent 指向垃圾，只会让你更快得到五个自信的错误答案。你如何把关什么算高可信来源？"你唯一的保护是每条论断上的引用。挑两三条跟进。如果它们落在关于某事物的摘要而非事物本身，这次运行就失败了。

**后续会话会复用早先运行的发现吗？**

不会。没有任何机制自动加载过去的研究文件。文件留在仓库里，直到人或技能指向它。这是该设计早期受到的最强质疑："价值在于 markdown 成为 agent 之后重读的上下文，而不是抓取本身。一次写入的死文件只是花哨的搜索。"已发布的技能没有解决这一点。实践中，只有你自己把文件喂给下一步时它才有用：附到规范里、引用到质询会话中、让某个 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 指向它。

**为什么不直接让 agent 去读文档？**

可以，而两行提示词说清楚这件事，正是该技能取代的做法。技能给你两样提示词给不了的东西。它在后台运行，所以你会话的[上下文](https://www.aihero.dev/ai-coding-dictionary/context)保持干净。而且一手来源约束和带引用的文件输出每次都一样，不取决于你怎么写提示词。与 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) 自带的深度研究模式相比，区别在文件和一手来源规则，不在搜索。如果两行提示词就能解决一个小问题，就用两行提示词。

**它什么时候停止阅读？**

该技能没有停止标准。这表现为两种看似相反、实则同因的抱怨：agent 钻得太深，以及 agent 覆盖了主题却漏掉唯一重要的细节。一位实践者说："深度研究技能有时太深了。而让 agent 去研究，通常会导致漏掉关键细节。"你必须设定范围。一个狭窄、可回答的问题（一个 API、一种行为、一个版本说法）返回的结果远好于"研究 X"。

**`/wayfinder` 创建了研究 ticket。我要自己解决它们吗？**

不用，它现在会替你触发。在 v1.1 之后的未发布变更中，制图会话会为每个研究 ticket 派生一个 `/research` subagent 并并行运行。每个都在一次性的 `research/<name>` 分支上记录发现，并从 ticket 中带一个[上下文指针](https://www.aihero.dev/ai-coding-dictionary/context-pointer)。研究 ticket 是 wayfinder 每会话一 ticket 规则的唯一例外，因为它们是 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) 的：没有东西在等你。一个已知问题：之后删除该分支会破坏 ticket 中的上下文指针。

## 正常表现

- 你自己的会话继续运行。如果你坐着看它阅读，说明委托没有发生。
- 恰好出现一个新的后台任务。出现第二个名称几乎相同的任务，就是嵌套 bug。
- 出现一个新的 Markdown 文件，位于仓库已有笔记文件夹中，agent 告诉你路径。
- 其中每条论断都带链接，随机跟进两条会落到官方文档、规范或源文件本身，而不是别人对它的转述。
- 仅凭该文件就能做出你卡住的决策，无需自己回头查来源。

## 定位

`research` 是随时可用的独立技能。它为思考类技能提供输入，不是构建链中的一步。你把它的文件*带入*流程。[grilling](https://aihero.dev/skills-grilling) 和 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 在已有事实时能问出更尖锐的问题，[to-spec](https://aihero.dev/skills-to-spec) 可以据此综合。[wayfinder](https://aihero.dev/skills-wayfinder) 是唯一直接调用它的技能。它用 `/research` subagent 解决地图上的每个研究 ticket。完整地图见 [ask-matt](https://aihero.dev/skills-ask-matt)。