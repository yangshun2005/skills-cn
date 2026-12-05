## 功能说明

`to-tickets` 接收一份计划、一份[规格说明](https://www.aihero.dev/ai-coding-dictionary/spec)，或你当前所在的对话，将其拆解为你 Issue 跟踪器上的一组 **[ticket](https://www.aihero.dev/ai-coding-dictionary/ticket)**。每个 ticket 都声明其**阻塞边**：即必须先完成、它才能开始的其他 ticket。

每个 ticket 都是一颗**曳光弹**：一条贯穿变更各层（Schema、API、UI、测试）的窄而完整的路径，落地即可单独演示。这正是该技能与显而易见的拆分方式（逐层切分、最后集成）的区别所在。它还会把每个 ticket 控制在一个全新[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)内可完成的规模，因为接手该 ticket 的[会话](https://www.aihero.dev/ai-coding-dictionary/session)从未见过你的规格说明。

## 何时使用

需手动输入 `/to-tickets` 调用，[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行触发。

| 你的处境 | 该运行什么 |
| --- | --- |
| 已有规格说明 Issue，且构建跨多个会话 | `/to-tickets`，或 `/to-tickets #<spec_issue>` |
| 计划只存在于对话中，从未写成文档 | `/to-tickets` 直接读取对话线程，无需规格说明 |
| 整个变更能放进一个上下文窗口 | [implement](https://aihero.dev/skills-implement)，跳过 ticket |
| 尚未确定任何方案 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，然后 [to-spec](https://aihero.dev/skills-to-spec) |
| [wayfinder](https://aihero.dev/skills-wayfinder) 地图已理清 | 先 [to-spec](https://aihero.dev/skills-to-spec) 收敛地图，再 `/to-tickets` |

`to-tickets` 产出的 ticket 天生就是 agent 可执行的。不要对它们运行 [triage](https://aihero.dev/skills-triage)。Triage 用于处理他人提交的工作。

## 前置条件

`to-tickets` 会发布到跟踪器，因此 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须已为本仓库配置好跟踪器，以及 triage 标签词表。两种跟踪器均可：GitHub、Linear 等真实跟踪器，或 `.scratch/` 下的本地 Markdown 文件（无需额外配置）。

## 曳光弹，而非分层

**水平**切片只交付变更的一层。在所有层落地之前什么都无法工作，且每个 ticket 的验收标准不得不伸入其他 ticket 负责的工作。**垂直**切片（曳光弹）一次交付贯穿所有层的一条细路径，因此可独立验证，且验收范围完全归自己所有。

这是人们最常违反的规则。某团队按层切分了 26 个 ticket（语料、生产者、聚合器、选择器），每个关闭的 ticket 平均约需二十次 agent 运行，其中约四分之三是返工。他们自己的复盘把每一类失败都归因于水平切分，而非实现本身。

发布前有两件事。`to-tickets` 会查找预重构（原则是"先让变更变容易，再做容易的变更"），并将其排在最前。然后它把拆解结果以编号列表呈现并质询你：粒度是否合适、阻塞边是否真实、是否有该合并或拆分的。你批准之前不会发布到跟踪器，质询环节正是你提出异议的地方。

## 阻塞边

阻塞边是这份产物的核心。其运作方式取决于跟踪器：

| 跟踪器 | 阻塞边存放位置 | 如何使用 |
| --- | --- | --- |
| 本地 Markdown | `.scratch/<feature>/issues/<NN>-<slug>.md` 下每个 ticket 一个文件，文件内文本，按阻塞者优先编号 | 手动从上到下 |
| 真实跟踪器（GitHub、Linear） | 原生阻塞链接，或跟踪器支持时的子 Issue | 阻塞者已完成的 ticket 处于**前沿**，可被领取 |

无论哪种方式，阻塞边都存在于 ticket 中。跟踪器只决定能否并行处理它们。`to-tickets` 只产出产物；运行它（一次一个会话，或一组并行会话）是你的工作，不是该技能的。

## 大范围重构的例外

有一种形态会打破曳光弹规则。**大范围重构**是单一机械变更（重命名一列、改变共享符号的类型），其**影响范围**覆盖整个代码库。一次编辑会破坏数千个调用点，因此没有任何垂直切片能保持绿色。

`to-tickets` 改用**扩展–收缩**来排序：

- **扩展**：在旧形式旁添加新形式，确保不破坏任何东西。
- **迁移**：按影响范围分批迁移调用点（按包、按目录），每批一个 ticket，均被扩展阻塞。旧形式仍在，CI 保持绿色。
- **收缩**：无调用者后删除旧形式，该 ticket 被所有迁移批次阻塞。

若连批次也无法单独保持绿色，则共享一个集成分支，并全部阻塞一个最终的集成验证 ticket。CI 只需在该 ticket 处为绿色。

## 常见问题

**一个三行的变更产出了十二个 ticket。**
过度拆分是该技能被报告最多的问题，许多用户都遇到。模型默认按原子单元拆分，丢失了使其有意义的分组。质询环节正是修正之处。要求它合并 ticket，它就会合并。也存在下限：若整个变更能放进一个上下文窗口，根本不需要此技能，直接用 [implement](https://aihero.dev/skills-implement)。

**ticket 按层产出：所有 Schema 在一个，所有 API 在另一个。**
这正是垂直切片规则要防范的失败，该技能有时仍会产出。在质询环节对每个 ticket 问一个问题来抓住它：完成后我能演示什么？答不出来的 ticket 就是水平切片。有人为此给每个 ticket 加一行"演示路径"，反馈说这能推动模型走向垂直切片。

**在 GitHub 上，ticket 没有作为规格说明 Issue 的子 Issue 创建。**
此问题在十余次运行和多个模型中被报告，[最完整的记录见 Issue #554](https://github.com/mattpocock/skills/issues/554)。已修复：`to-tickets` 现在把每个 ticket 作为其来源 Issue 的子 Issue，GitHub 跟踪器模板给出命令（`gh issue create --parent <n>`，需 `gh` 2.94+）。重新运行 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 以刷新旧的 `docs/agents/issue-tracker.md`。

**"Blocked by"被写进 Issue 正文，而非真正的阻塞链接。**
同类问题，[见 Issue #513](https://github.com/mattpocock/skills/issues/513)，agent 甚至声称 GitHub 根本没有原生阻塞关系。实际有：`gh issue create --blocked-by 12,15`。由于该技能先发布阻塞者，其编号在创建时总是可用的。正文文本本应是无法原生表达阻塞边的跟踪器的后备方案，而非默认做法。当阻塞边为原生时，ticket 模板现已省略 `## Blocked by`。

**本地 ticket 放在哪里？v1.1 说明提到根级 `tickets.md`。**
确实提过，那是个 bug。单一共享文件还会在并行 agent 写入时引发竞态条件。本地模式现在按依赖顺序在 `.scratch/<feature-slug>/issues/<NN>-<slug>.md` 下每个 ticket 一个文件，与本地跟踪器模板早已描述的布局一致。`NN` 前缀是真实 ticket ID，因此 `/implement 03` 可用，无需重打长标题。

**读取规格说明时总是截断。**
超大规格说明可能超出跟踪器 Issue 能干净返回的范围。没有本地副本可回退，agent 便不断花费[工具调用](https://www.aihero.dev/ai-coding-dictionary/tool-call)重新获取分块，永远读不到结尾。不要在 `/to-spec` 与 `/to-tickets` 之间[清除](https://www.aihero.dev/ai-coding-dictionary/clearing)或[压缩](https://www.aihero.dev/ai-coding-dictionary/compaction)。在同一上下文窗口中运行，agent 就无需重新获取规格说明。

**验收标准什么都没检验：有些在任何工作开始前就已通过。**
模板只要求写标准，未说明它们能否失败，于是出现此问题。三种形态反复出现：在基线提交时已为真的标准、只有其他 ticket 的工作才能满足的标准、以及只是复述需求而非从产物推导出的标准。垂直切片能防止大部分，因为交付新行为的切片在基线提交时必然失败。仍值得手动检查：对每条标准，说出能证明其为假的观察，并确认它在实现者起始的提交处失败。

**ticket 已发布。我该如何实际运行它们？**
该技能止于产物，没有自动派发模式。派发是手动的：看板，数出无未关闭阻塞者的 ticket，开同样数量的 agent 会话。给每个 ticket 全新上下文，并在其间清除。[implement](https://aihero.dev/skills-implement) 完成后不能可靠地关闭或勾选 ticket（GitHub 或本地 Markdown 均如此），所以 ticket 状态需你自行更新。

## 生效标志

- 每个 ticket 都能回答"完成后我能演示什么？"，且答案是行为，不是某一层。
- 发布前，列表以编号形式返回给你，每个都带"Blocked by"行。
- 顶部的 ticket 无阻塞者，可立即开始。
- ticket 正文中除原型产出的片段外，没有文件路径或行号。
- 每个 ticket 读起来都像新会话无需你在场即可完成的事。
- 预重构（若找到）排在顺序最前，而非混入功能 ticket。

## 所处位置

`to-tickets` 是主构建链中的一步：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

上游是 [to-spec](https://aihero.dev/skills-to-spec)，交给它一份已定稿的规格说明供切片。两者保持在同一上下文窗口，中间不清除。下游是 [implement](https://aihero.dev/skills-implement)，每个新会话构建一个 ticket，用 [tdd](https://aihero.dev/skills-tdd) 驱动测试，以 [code-review](https://aihero.dev/skills-code-review) 收尾。[implement-spec](https://aihero.dev/skills-implement-spec) 是另一条下行路径：把相同的阻塞边当作任务图，在一个集成分支上并行构建所有就绪 ticket。不确定该用哪个技能或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。