## 功能说明

`setup-matt-pocock-skills` 针对单个仓库回答三个问题：Issue 存放在哪里、分诊标签叫什么、领域文档放在哪里。答案以 markdown 文件形式记录在 `docs/agents/` 下。

这些文件是各仓库之间唯一不同的部分。技能本身在所有仓库中完全相同。技能在运行时读取 `docs/agents/issue-tracker.md` 并按其内容执行。因此这套技能不绑定 GitHub，你也无需编辑技能文件来指向其他跟踪器。用"将技能连接到自定义 Issue 跟踪器"来调用它，适用于任何可通过编程方式连接的系统，无需修改技能。

它是提示驱动的技能，不是确定性脚本。它读取你的 `git remote`、`CLAUDE.md` 和 `GLOSSARY.md`，提出发现结果，等你确认后才写入。

## 何时使用

输入 `/setup-matt-pocock-skills` 来调用；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行调用它。其元数据故意标记为不可调用，因此其他技能无法替你触发它。

每个仓库使用一次，在任何其他工程技能首次使用之前。如果 [triage](https://aihero.dev/skills-triage)、[to-spec](https://aihero.dev/skills-to-spec)、[to-tickets](https://aihero.dev/skills-to-tickets) 或 [wayfinder](https://aihero.dev/skills-wayfinder) 开始猜测你的 Issue 去向，或应用跟踪器中不存在的标签，说明该仓库尚未设置。你可以在项目进行到一半时运行它。技能会读取已有内容，不会丢失之前的工作。

## 前提条件

它写入你运行它的仓库：

| 写入内容 | 位置 |
| --- | --- |
| `issue-tracker.md` | `docs/agents/` |
| `domain.md` | `docs/agents/` |
| `triage-labels.md` | `docs/agents/`，仅在安装了 `triage` 技能时 |
| `## Agent skills` 块 | `CLAUDE.md` 或 `AGENTS.md` 中已存在的那个 |

全部以 markdown 提交。没有用户级或全局模式。配置存放在仓库中，每个仓库各有自己的副本。

## 三个决策

每个部分先给出推荐答案，跳过探索已解决的问题。大多数运行只需两次确认。

| 决策 | 提议内容 | 何时询问 |
| --- | --- | --- |
| **Issue 跟踪器** | 与 `git remote` 匹配的那个 | 总是询问，因为这是唯一真正的选择 |
| **分诊标签** | 保留五个规范名称（`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`） | 仅在安装了 `triage` 技能时 |
| **领域文档** | 单上下文：根目录一个 `GLOSSARY.md` 加 `docs/adr/` | 仅在发现多个限界上下文时，然后提供多上下文 `GLOSSARY-MAP.md` |

跟踪器选项：

| 选项 | Issue 存放位置 | 需要 |
| --- | --- | --- |
| **GitHub** | 仓库的 GitHub Issues | `gh` CLI |
| **GitLab** | 仓库的 GitLab Issues | `glab` CLI |
| **本地 markdown** | 本仓库 `.scratch/<feature>/` 下的文件 | 无需任何东西，甚至不需要远程 |
| **其他** | 你指定的位置 | 你提供一段描述工作流的文字 |

前三个以模板形式内置于技能，开箱即用。本地 markdown 是完整选项，不是退路。技能支持无远程的独立项目。注意：如果你使用 GitHub，就不要用本地 markdown。二者互斥，选一个。

"其他"也是完整选项。Jira、Linear、Azure DevOps 和 Beads 都走这条路。你描述工作流，技能将你的文字记录到 `docs/agents/issue-tracker.md`，下游技能按文字执行。用户已经构建过：基于 [MCP](https://www.aihero.dev/ai-coding-dictionary/mcp) 的 Jira 变体、仿 `gh` 的 Gitea CLI、手工搭建的本地仪表盘。

## 常见问题

**必须用 GitHub 吗？**

不。GitHub、GitLab 和 `.scratch/` 下的本地 markdown 都以现成模板提供，其他任何系统走"其他"路径。这是被问最多的问题，大致原话：*"硬锁 GitHub 吗"*、*"能用 GitLab / Jira 吗"*、*"Azure DevOps 呢"*。答案始终一样：由设置选择跟踪器，不是技能。

**更新技能后需要重新运行吗？**

v1.1 之后的直接答案是"需要"。技能自己的结束语更温和。它告诉你仅在切换跟踪器或重新开始时才需重跑。两种说法都站得住。种子模板随版本变化，旧版本的 `docs/agents/issue-tracker.md` 可能与现在读取它的技能脱节。如果下游技能的行为与文档描述不符，重新运行设置。成本很低。

**它写入了 `CLAUDE.md`，但我用的是 Codex。**

这是已知缺口，仍未解决。文件选择规则是"如果 `CLAUDE.md` 存在就编辑它，否则编辑 `AGENTS.md`"。它检查哪个文件存在，而不是哪个 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) 在运行。在留有 Claude Code 的 `CLAUDE.md` 的仓库中，技能将 `## Agent skills` 块写入 Codex 从不读取的文件。用户有两种变通方法：手动将块移到 `AGENTS.md`，或保持 `AGENTS.md` 为规范文件、让 `CLAUDE.md` 成为指向它的一行指针。如果两个文件都不存在，技能会问你要创建哪个，而不是替你选。这让期望它自行决定的人感到困惑。

**它没有创建我的分诊标签。**

它不创建。`docs/agents/triage-labels.md` 是一张*映射表*：告诉 `/triage` 你跟踪器中的哪些字符串对应五个规范角色。它不运行 `gh label create`。在全新的 GitHub 仓库中标签尚不存在，用户已多次将此作为 bug 提交。两个后果：

- 如果你的跟踪器已使用规范名称，映射就是恒等表，无需配置。这是预期的常见情况，不是遗漏的步骤。
- 此技能也不创建 [wayfinder](https://aihero.dev/skills-wayfinder) 的 `wayfinder:map` 和 `wayfinder:<type>` 标签，而 `gh issue create --label <missing>` 会失败而不是创建标签。在 GitHub 仓库首次运行 wayfinder 前手动创建它们。

**能在这里配置其他技能的行为吗（[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 节奏、问题格式、语气）？**

不能。它只配置三样东西：跟踪器、标签、文档布局。用户曾要求让它成为存放个人偏好的地方。答案是技能保持有主见，不接受个人配置。偏好应作为普通指令写入你的 `CLAUDE.md`，每个技能都会读取。

**能把配置放在 `~/.claude` 而不是提交到每个仓库吗？**

目前不能。有用户跨多个仓库运行技能并提出了此请求，但不存在用户级模式。每个仓库自带 `docs/agents/`。

**有一个配置其他技能的技能，不奇怪吗？**

一个长期存在的抱怨说奇怪，原话：*"有一个设置其他技能的技能让我觉得不对劲：这意味着 LLM 在配置自己的技能。"* 权衡是真实的。没有设置步骤，每个涉及 Issue 的技能都需要自己的一份跟踪器指令副本。输出是可读可编辑的 markdown，这限制了风险。你可以阅读它写入的每个文件并手动修改。日常修改就这样做，不要另跑一次。

## 生效标志

- `docs/agents/issue-tracker.md` 和 `docs/agents/domain.md` 存在，如果安装了 `triage` 则还有 `triage-labels.md`。
- 你的 harness 读取的指令文件中出现 `## Agent skills` 部分，每行摘要指向上述文件。
- 它提议的跟踪器与你使用的远程匹配，标签字符串与跟踪器中存在的标签匹配。
- 之后，`/to-tickets` 发布时不再询问 Issue 去向，`/triage` 应用标签而不是自创标签。
- 技能文件本身没有任何变化。如果设置编辑了 `SKILL.md`，说明出了问题。

## 定位

`setup-matt-pocock-skills` 是工程流程的**一次性设置**，是其他一切假设的前提，而不是链条中的一步。它的邻居是它的读者：[triage](https://aihero.dev/skills-triage) 应用此处写入的标签词汇；[to-spec](https://aihero.dev/skills-to-spec) 和 [to-tickets](https://aihero.dev/skills-to-tickets) 发布到此处的跟踪器；[wayfinder](https://aihero.dev/skills-wayfinder) 读取同一跟踪器文件的"Wayfinding operations"部分，学习如何存储地图和子 [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket)。[domain-modeling](https://aihero.dev/skills-domain-modeling) 之后填充设置记录的领域文档布局。它仅在你解决术语或决策时创建 `GLOSSARY.md` 和 ADR，因此设置后没有领域文档的仓库是正常的。至于下一步用哪个技能，[ask-matt](https://aihero.dev/skills-ask-matt) 会路由整套技能。