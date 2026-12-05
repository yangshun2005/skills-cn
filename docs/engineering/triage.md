## 功能说明

`triage` 处理项目跟踪器上的 Issue。它让每个 Issue 经过一个小型状态机，由**分诊角色**（一个分类角色和一个状态角色）驱动。每个 Issue 最终会成为：一份可供 agent 使用的简报、一个向报告者提出的具体问题，或一个记录了关闭原因的已关闭 Issue。

它只处理**非你创建**的 Issue。也就是说：原始 bug 报告、外部功能请求，或未经通知就出现的外部 Pull Request——从外部进入跟踪器的工作，无论报告者以什么形式提交。[to-tickets](https://aihero.dev/skills-to-tickets) 生成的 [Ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 已经是 agent-ready 状态，如果你对它们运行 `triage`，就浪费了之前的工作。规则很简单：`/triage` 只用于外部传入的 Issue，不用于你自己创建的 Issue。

它也与手动打标签不同：它先推荐，然后等待。它给出分类和状态判断及理由，以及在代码库中的发现，在你确认之前不做任何修改。

## 何时使用

输入 `/triage`，然后用自然语言描述你的需求。[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行调用它。示例："Show me anything that needs my attention"、"let's look at #42"、"move #42 to ready-for-agent"。

| 你的情况 | 使用 |
| --- | --- |
| 跟踪器里堆满了他人提交的原始报告 | `/triage` |
| 你有一个粗略想法，还没写下来 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 已有定论的讨论，要转为 [spec](https://www.aihero.dev/ai-coding-dictionary/spec) | [to-spec](https://aihero.dev/skills-to-spec) |
| 已有 spec，要拆分为 agent-ready 的 ticket | [to-tickets](https://aihero.dev/skills-to-tickets) |
| 已确认的 bug，需要根因分析而非打标签 | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |

## 前置条件

`triage` 读写你的 Issue 跟踪器，因此需要先由 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置跟踪器及其标签词汇。下面的角色名称是**规范名称**。你跟踪器中的标签字符串可能不同，setup 会提供映射。如果你的跟踪器已经使用完全一致的规范名称，则无需映射，也无需配置。

跟踪器配置还决定外部 Pull Request 是否算作请求来源，以及谁算作外部。该开关默认关闭，setup 也不再询问。要将 PR 纳入范围，请在 `docs/agents/issue-tracker.md` 中开启。

## 状态机

每个分诊项最终恰好有一个分类角色和一个状态角色。分类有两种：`bug`（功能损坏）和 `enhancement`（新功能或改进）。状态有五种：

| 状态 | 含义 |
| --- | --- |
| `needs-triage` | 需要你评估。未打标签的 Issue 通常先进入此状态。 |
| `needs-info` | 等待报告者回复。回复后回到 `needs-triage`。 |
| `ready-for-agent` | 已完整定义，附带 agent 简报。[AFK](https://www.aihero.dev/ai-coding-dictionary/afk) agent 可以接手。 |
| `ready-for-human` | 同样的简报，外加 agent 无法完成的原因：需要判断、外部访问、手动测试。 |
| `wontfix` | 已关闭，记录了原因。 |

这就是全部词汇。每项恰好一个状态角色的规则让查询保持简单。状态也是该 [skill](https://www.aihero.dev/ai-coding-dictionary/skill) 中被请求最多的部分。用户要求增加：已定义但被其他 Issue 阻塞的工作状态、等待未来触发的 `deferred` 状态，以及终态 `implemented`。这些均未发布。详见下方问题。

`wontfix` 有三种情况。区别很重要，因为只有一种会写入知识库：

| 关闭原因 | 结果 |
| --- | --- |
| 已实现 | 评论指出功能已存在的位置。不写入 `.out-of-scope/`，因为这是已构建的功能而非被拒绝的请求，写入会破坏去重检查。 |
| 拒绝的 bug | 礼貌解释后关闭。 |
| 拒绝的 enhancement | 在 `.out-of-scope/` 中创建文件，从关闭评论链接过去，然后关闭。 |

`.out-of-scope/` 按被拒绝的**概念**存放 markdown 文件，而非按 Issue。每个文件是一份简短的设计文档，不是数据库行。它说明拒绝了什么、为什么拒绝，并列出所有提出该需求的 Issue。`triage` 在评估任何内容之前会读取整个目录。它按概念匹配而非关键词，因此 "night theme" 能匹配 `dark-mode.md`。找到匹配时，它会展示旧决策并询问你是否仍然同意，而不是从头重新争论该请求。

## 简报前先验证

在任何 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 之前，`triage` 会检查声明是否成立。对于 bug，它按报告者的步骤复现。对于 PR，它检出分支并运行相关测试。然后报告三种结果之一：

- 已确认，附带代码路径。
- 无法复现。
- 细节不足，无法尝试。这是最强的 `needs-info` 信号。

同一次检查中，它还会对代码库做两项额外检查。**冗余**检查询问功能是否已实现，按领域概念搜索而非报告者的措辞。**先前拒绝**检查询问 `.out-of-scope/` 是否已经拒绝过。两项检查成本都很低，任一命中都会产生 `wontfix`。

所有这些工作都是为了产出一个好的工件：**agent 简报**。这是 `triage` 在 Issue 移至 `ready-for-agent` 时发布的结构化评论。发布后，简报就是契约，原始报告只是背景。简报是**持久的**而非精确的，因为 Issue 可能在 `ready-for-agent` 中停留数周，而代码在此期间会变化。因此简报只写类型、签名和行为契约，绝不写文件路径或行号。已确认的复现能让简报比猜测强得多。

## PR 是附带代码的 Issue

如果跟踪器将外部 Pull Request 视为请求来源，它们也走同一状态机，使用相同的分类、状态和转换。状态适用于 diff。`ready-for-agent` 表示已附简报，agent 应在代码上执行下一步。`ready-for-human` 表示可以由人合并。PR 上的简报描述现有 diff 还需做什么，而非如何从零构建。

发现阶段只显示*外部* PR，因为协作者进行中的分支不属于分诊工作。该过滤仅适用于发现阶段。如果你明确指定某个 PR，`triage` 会处理它，无论作者是谁。

## 常见问题

**我运行了 `/to-spec` 和 `/to-tickets`，现在那些 ticket 未分诊地放在那里。要对它们运行 `/triage` 吗？**
不需要。它们已经是 agent-ready。`to-tickets` 在发布时应用 `ready-for-agent` 标签，AFK runner 会直接拾取，无需再处理。遇到此问题的用户运行了 spec 流程，看到输出上有 `needs-triage`，其 AFK runner 忽略了所有内容。`triage` 是外部工作的入口。spec 流程是你自己启动工作的通道。两者在 `ready-for-agent` 汇合，而非在此之前。

**既然有了 `to-spec` → `to-tickets` → `implement` 流程，`triage` 还有用吗？**
只有你有外部传入工作时才有用。`triage` 比该流程更早，做的是不同的工作：处理他人提交的报告。如果跟踪器里的一切都来自你自己的规划，你很少会用到它。如果你维护任何公开项目，或团队向你提交 bug，它就是这些工作的起点。主要用途是从外部贡献者接收 Issue 的开源仓库。

**agent 尝试应用 `ready-for-agent`，`gh` 说标签不存在。**
这是已知的未修复 bug（[#616](https://github.com/mattpocock/skills/issues/616)）。`setup-matt-pocock-skills` 将标签词汇写入 `docs/agents/triage-labels.md`，但不会在跟踪器中创建标签。用 `gh label create` 或跟踪器 UI 自行创建五个状态标签和两个分类标签，错误就会消失。该 Issue 链接了一个尚未合并的社区修复分支。

**五种状态不够用。blocked、deferred 或 implemented 呢？**
这是该 skill 上被提交最多的缺口。有三种形式：

- 已完整定义但等待其他 Issue 关闭的 Issue（[#139](https://github.com/mattpocock/skills/issues/139)）。报告者说 `ready-for-agent` 在此"技术上正确"但有误导性，agent 接手后会卡住。
- 有意规划但等待触发的未来工作，尚不可执行（[#297](https://github.com/mattpocock/skills/issues/297)）。
- "已实现，待验证"的终态。没有它，AFK runner 可能再次排队已完成的 ticket。

blocked 情况已被认可为真实需求，但名称未定（`blocked` 还是 `paused`）。均未发布。变通做法是在分类旁添加仓库本地的额外标签。状态槽位因此持有准确值，但 skill 不知道额外标签的存在。一个社区 Fork 更进一步，添加了 `needs-slicing`、`tracking` 和工作量标签。这可行，但属于该 Fork 而非 skill。

**这与 `/diagnosing-bugs` 有何不同？**
这里的验证步骤刻意浅层。它回答"这是真的吗，大致在哪里"，不寻找根因。如果 bug 在几分钟内无法按报告者步骤复现，使用 `needs-info`；如果想立即调查，使用 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)。两个 skill 的文本目前都未提及对方。有用户报告了这一缺口，仍未修复。

**可以指向整个积压并让它运行吗？**
可以要求，但注意它读取的内容。"显示需要关注的内容"这一轮是用于*选择*的廉价列表。你选一个 Issue，然后 `triage` 收集该 Issue 的完整[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。如果一次处理二十个 Issue，agent 可能把廉价列表当作唯一证据而不告知你。列表返回 Issue 正文但不返回评论。有用户正好遇到：三个 Issue 已有评论说"已修复，建议关闭"，但三个都得到了新的 agent 简报。批量处理时，明确要求它读取每个 Issue 的评论。

**支持 Linear 或 GitHub Issues 以外的工具吗？**
支持。跟踪器是配置，不是硬编码假设。有人对 Linear（通过 `linear` CLI）、GitLab 以及 `.scratch/` 下的纯 markdown 文件运行它。常见分工是 Linear 用于 Issue 和规划，GitHub 用于代码和 PR。说"issue tracker"的 skill 映射到 Linear，说"PR"的映射到 GitHub。本地 markdown 跟踪器有一个未修复的模板 bug：生成的文件可能包含两次验收标准，一次在顶层，一次在 agent 简报内（[#200](https://github.com/mattpocock/skills/issues/200)）。

## 工作正常的标志

- 它处理的每一项最终恰好有一个分类角色和一个状态角色，从不为零，也从不为两个冲突状态。
- 它给出带理由的推荐然后停止。不会重新打标签后继续。
- 在任何内容进入 `ready-for-agent` 之前，它已复现 bug，或检出并运行了 PR。
- 它写的简报只写类型和行为，不含文件路径和行号。
- 当你六个月前拒绝的请求再次出现时，它会告知你并引用旧理由，而非重新分诊。
- 它发布的每条评论都以 `> *This was generated by AI during triage.*` 开头。

## 定位

`triage` 是**入口**，不是主链中的一步。主流程从你的想法开始（grill、spec、tickets、implement、review）。`triage` 是处理他人工作的平行通道。两条通道终点相同：一个标记为 `ready-for-agent` 并附有简报的 Issue。[implement](https://aihero.dev/skills-implement) 拾取它的方式与拾取 [to-tickets](https://aihero.dev/skills-to-tickets) 生成的 ticket 相同。当请求需要更多细节才能让 `triage` 撰写简报时，`triage` 会同时运行 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling)，每轮一组问题，随决策产生记录到 `GLOSSARY.md` 和 ADR 中。不确定自己在哪条通道时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。