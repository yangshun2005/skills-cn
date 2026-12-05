## 功能说明

`wayfinder` 处理的是单个 agent [会话](https://www.aihero.dev/ai-coding-dictionary/session)装不下的庞大工作。这类想法你能说出**目的地**，却还看不清路线。Wayfinder 把它绘制成 Issue 跟踪器上由**决策工单**组成的共享**地图**，然后逐个解决工单，直到路线清晰。

它只做规划，不做构建。每张工单提出一个问题，答案是决策，而非构建的一部分。当有人开始构建之前已无待决事项时，地图即告完成。这条规则区分了 wayfinder 工单与普通实现[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)，也是 agent 最常违反的规则。地图清空后，wayfinder 交接出去，不继续写代码。

## 何时使用

需手动输入 `/wayfinder` 调用；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行使用。

这是整套流程中最重的一个，触发条件很窄。工作量必须超出单个 agent 会话的承载能力，且通往目的地的路线必须不清晰。区分标准是会话数量：单会话规划用 `/grill-with-docs`，多会话规划用 `/wayfinder`。

| 你面对的情况 | 应运行 |
| --- | --- |
| 范围明确、一次坐下就能搞定的功能 | [grill-me](https://aihero.dev/skills-grill-me)，有代码库时用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 全新项目，或跨多个会话的构建，路线仍不清晰 | `/wayfinder` |
| 决策已经完成的讨论串 | [to-spec](https://aihero.dev/skills-to-spec)：直接跳过地图 |
| 已清空的 wayfinder 地图 | [to-spec](https://aihero.dev/skills-to-spec)，然后 [to-tickets](https://aihero.dev/skills-to-tickets) 和 [implement](https://aihero.dev/skills-implement) |
| 已经变得过大的现有会话 | 说"交接给 `/wayfinder`"（[handoff](https://aihero.dev/skills-handoff) 既能接入地图也能接出地图） |

全新项目并非必要条件。人们经常在遗留和半成品代码库上使用 wayfinder，而且在那里可能更有用，因为大部分迷雾是"这里已经是什么"而非"我们应该做什么"。

## 前提条件

地图及其工单存放在仓库的 Issue 跟踪器上，因此 wayfinder 需要 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置好的跟踪器。该步骤会写入一个"Wayfinding operations"章节，描述如何在 GitHub、GitLab 或本地 markdown 上表达地图、子工单、阻塞边和前沿查询。Wayfinder 通过 `CLAUDE.md` / `AGENTS.md` 中的指针找到该文档，而非固定路径。未配置跟踪器时，回退到本地 markdown 文件。

跟踪器承担实际工作。其原生阻塞链接能在跟踪器自身 UI 中显示前沿。在没有原生依赖链接的跟踪器上（比如自托管的 Gitea），wayfinder 从地图文本推断阻塞关系。这可行，但你需要更密切地监督。

## 地图、迷雾与前沿

**地图**是一个标记为 `wayfinder:map` 的 Issue，其工单是它的子 Issue。它是**索引，不是存储**。一个决策只存在于一个地方——它的工单，地图只给出一行摘要和链接。会话以低分辨率加载地图，需要时再打开单个工单。这样地图可以持续增长，而每个会话无需加载全部历史。

地图有四个部分：

- **目的地。** 地图终点的样子。你在任何工单存在之前先命名它，因为目的地确定了衡量每张工单的范围。
- **迄今决策。** 每个已关闭工单一行，附链接指向详情所在处。
- **尚未明确。** 这是**战争迷雾**：你能感觉到即将到来但还无法精确表述的决策。迷雾与工单的区分标准是你能否*现在*精确陈述问题，而非能否回答。解决一张工单后，它前方的迷雾散开，你现在能明确的内容升级为新工单。
- **范围之外。** 目的地之外的工作。迷雾只*朝向*目的地聚集，所以范围之外的工作保持关闭，永不升级。

**前沿**是开放的、未被阻塞的、未被认领的工单集合（已知的边缘）。会话在做任何工作之前先把工单分配给自己来认领。被分配者*就是*认领，因此并发会话会跳过该工单。会话用名称引用工单，绝不用裸 `#42`，因为一堆 Issue 编号在叙述中难以阅读。

## 四种决策工单类型

每张工单带一个 `wayfinder:<type>` 标签。每张工单要么是 **[HITL](https://www.aihero.dev/ai-coding-dictionary/human-in-the-loop)**（与能代表自己发言的人一起处理），要么是 **[AFK](https://www.aihero.dev/ai-coding-dictionary/afk)**（由 agent 独立驱动）。HITL 工单只能通过实时交流解决。agent 自己回答自己的[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)问题就是违规。

| 类型 | 模式 | 何时使用 | 解决方式 |
| --- | --- | --- | --- |
| `grilling` | HITL | 默认。问题可以通过讨论解决。 | 在新会话中用[盘问](https://aihero.dev/skills-grilling)加[领域建模](https://aihero.dev/skills-domain-modeling) |
| `prototype` | HITL | "这应该长什么样"或"这应该如何表现"：讨论无法解决的问题。 | [原型](https://aihero.dev/skills-prototype)，工单链接到构建产物 |
| `research` | AFK | 工作目录之外的事实阻塞了决策。 | 绘制地图时启动的[研究](https://aihero.dev/skills-research)[子 agent](https://www.aihero.dev/ai-coding-dictionary/subagent)，在 `research/<name>` 分支上并行运行 |
| `task` | 两者皆可 | 无需决策，但手动工作阻塞了决策，比如开通访问权限、注册服务，或移动数据以看清其结构。 | agent 能做的自己做，否则给人类一份精确的清单 |

`task` 是唯一*执行*而非决策的类型。它出现在地图上仅因为它能解除决策阻塞，绝不因为它交付目的地的一部分。这个类型在实践中出错最多。agent 把它读作实现步骤，开始在地图里写产品代码。

研究是*每会话一工单*的唯一例外。

## 常见问题

**这和 `/grill-with-docs` 有什么区别？我应该从哪个开始？**
看会话数量，不看项目大小。`/grill-with-docs` 是单会话规划；wayfinder 是多会话规划。如果你能在一个对话里装下全部内容，盘问更便宜也更好，wayfinder 在这种情况下更慢更密集。社区简言之：wayfinder 只有在工作装不进单个会话时才有意义。这是被问得最多的 wayfinder 问题。人们反复问是因为技能描述没有告诉你自己的任务在这条线上处于什么位置。你必须自己判断会话数量。

**它问"目的地"时，指的是本次会话的终点还是所有事情的终点？**
整个地图的终点，不只是第一个会话。问题表述有歧义，但 wayfinder 按定义就是多会话工具，所以会话范围的答案永远不合理。典型目的地是：一份用于交接的[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、规划开始前要锁定的决策、概念验证，或原地变更如数据迁移。

**地图已清空。wayfinder 不是已经写好规格并创建工单了吗？为什么我还需要 `/to-spec` 和 `/to-tickets`？**
不是。Wayfinder 的工单是决策工单，地图关闭时它们也全部关闭了。剩下的是充满链接决策的地图，这不是构建计划。[to-spec](https://aihero.dev/skills-to-spec) 把这些链接决策合并成一份规格（`/to-spec #<map_issue>`），[to-tickets](https://aihero.dev/skills-to-tickets) 把规格切成曳光弹式实现工单。如果你把地图直接接入 [implement](https://aihero.dev/skills-implement)，就跳过了合并，丢失了链接的细节。只有工作量确实很小时才直接进入实现。有些人跑更短的流水线并报告说可行。多出的两步给你一份评审者或同事能读的显式规格，在非独自工作时更重要。

**我的 agent 在 wayfinder 会话中途开始写生产代码。**
这是该技能被报告最多的故障，技能中一个真实缺陷导致了它。你可以在地图的 **Notes** 中覆盖 wayfinder 的"规划，不执行"默认值。但 Notes 是 agent 写的，所以约束及其豁免存在于被约束 agent 拥有的文件中。一位用户看到 agent 在自己的 Notes 中写入"此地图承载执行"。后续会话中 agent 把那行读作许可，在线上服务器上构建。技能对"我指的是默认值"没有硬性阻止。在此之前，请阅读任何非你亲自绘制的地图的 Notes，把实现放在单独会话中，并把任何看起来像构建一部分的 `wayfinder:task` 视为类型错误。

**我绘制了 27 张工单，到第十三张时，其余的不再合理。**
这个问题逐字来自用户报告，其他人也报告了相同结果。默认情况下，wayfinder 做全面规划。当后续工单建立在被先前工单推翻的假设上时，地图就落入批评者指责该技能的瀑布陷阱。两点有帮助。第一，把地图范围限定在有界的目的地，而非整个产品。用户报告说限定在一个已定义史诗内的地图比 sprawling 的"实现 V1"表现更好。目标是交付小增量，而非规划非常大的东西。第二，积极[原型](https://www.aihero.dev/ai-coding-dictionary/prototyping)。路线保持最新，因为廉价的具体产物在实现依赖之前就暴露了不确定性。Wayfinder 是"原型最大化"，不是"规划最大化"。

**我能并行处理多张工单吗？**
前沿告诉你哪些工单可以拿，阻塞边在纸面上使并行工作安全。实践中，一次一张工单是更安全的默认。如果你同时处理两张盘问工单，一个会话可能问你刚在另一个会话回答过的问题，因为会话之间不共享[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。原型工单也有已知缺陷。一位用户报告 agent 构建了三个 UI 变体，自己选了一个，关闭了工单。那个选择是你的，技能还没有足够清楚地说明这一点。如果你确实并行运行工单，先自己审查依赖图。

**我必须用 GitHub Issues 吗？**
不。任何 Issue 跟踪器都行。GitHub 支持最好，因为其原生子 Issue 和阻塞关系无需打开地图就能显示前沿。人们也用 GitLab、Linear、Jira 和本地 markdown。有两个注意事项。在没有原生阻塞的跟踪器上，wayfinder 从文本推断依赖图，你必须手动纠正。本地 markdown 把产物放在仓库里，不推荐，因为存在仓库中的材料容易意外留存。开源维护者遇到相反的问题（公开跟踪器被 agent 生成的规划工单填满），往往还是选择本地 markdown。

**盘问太累人了。每个问题都有三段长。**
这是对 wayfinder 最尖锐的公开抱怨，还没人修复。一位用户这样拆解：冗长本身导致决策疲劳，而长度掩盖了 agent *为什么*问这个问题，所以随着地图增长你丢失了决策之间的链条。冗长看起来是当前[模型](https://www.aihero.dev/ai-coding-dictionary/model)集合的属性而非技能的属性。用户尝试两种缓解：降低[推理力度](https://www.aihero.dev/ai-coding-dictionary/effort)，以及在全局 `CLAUDE.md` 中加一条平实语言的指令。无论如何，预期在这里要努力思考。Wayfinder 要求你大量思考，这恰是它的大部分目的，不是缺陷。

**我已经关闭的一个决策结果是错的。我该编辑旧工单还是新建一个？**
没有官方指导，agent 的默认行为没有帮助。它倾向于围绕坏决策设计而非挑战它，所以你必须自己引导。有效做法是直接告诉 wayfinder 什么变了。它会更新地图、修订受影响的工单、在已关闭工单上评论。你可以在中途从范围变更中恢复。但如果你*设计*地图就是为了变更，那说明范围错了。

**`decision-mapping` 去哪了？**
就是这个技能。v1.1 把它重命名为 `wayfinder`，用 `/wayfinder` 调用。"决策地图"是行话，也不准确，因为四种工单类型中只有一种本身是决策。新名字给技能一套一致的词汇（目的地、战争迷雾、前沿、地图），而非在上面叠加一个生造术语。单位保留了"决策"一词：wayfinder 工单是**决策工单**，以免人们把它读作实现工单。

## 工作正常的标志

- 目的地在一张工单存在之前就已写下并达成一致。
- 每张开放工单读起来是一个问题。任何读作"构建 X"的工单要么类型错误，要么属于地图下游。
- 你能看跟踪器就知道哪些工单可拿，无需打开地图，因为原生阻塞显示了前沿。
- 一个会话解决一张工单，把答案作为解决评论发布，关闭它，在地图的*迄今决策*中加一行。然后停止。
- **尚未明确**随时间缩小。迷雾升级为工单时离开该部分，不会同时出现在两处。
- 当开场的广度优先盘问完全找不到迷雾时，技能停止并告诉你工作量小到可以跳过地图。
- 完成地图的会话指向规格，而非 Pull Request。

## 适用位置

`wayfinder` 是**情境性入口**，不是默认起点。大多数工作仍从盘问主导的想法 → 交付链开始。当想法太大装不进一个会话时使用 wayfinder。它在 [to-spec](https://aihero.dev/skills-to-spec) 处重新汇入该链，因为清空的地图交接出去而不构建。

大部分工作发生在 wayfinder 调度的其他技能中。[盘问](https://aihero.dev/skills-grilling)和[领域建模](https://aihero.dev/skills-domain-modeling)解决默认工单类型，[原型](https://aihero.dev/skills-prototype)解决讨论无法解决的工单，[研究](https://aihero.dev/skills-research)作为子 agent 运行，使其阅读不进入你的会话。[handoff](https://aihero.dev/skills-handoff) 移入移出工作：从变得过大的对话移入地图，会话中途出现支线任务时移出地图。其他情况，[ask-matt](https://aihero.dev/skills-ask-matt) 在整套技能上路由。