## 功能说明

`wizard` 生成一个交互式 bash 脚本，引导用户逐步完成手动流程：接入第三方服务、执行一次性迁移、将项目从状态 A 迁移到状态 B。脚本会打开每个 URL，说明点击和复制什么，捕获返回结果，并写入 `.env` 文件和 GitHub Actions secrets。

[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 只编写脚本，从不运行它。运行脚本的是你，在你自己的机器上。wizard 是一个程序，不是一份说明清单。脚本按顺序执行每一步，并保留你输入的值。你只需点击、粘贴、按回车。

## 何时使用

你可以输入 `/wizard`，agent 也可以自行调用。当遇到必须由你完成的步骤（无法自动生成的密钥、无法点击的仪表盘）时，它会为你构建一个 wizard，而不是把说明写进聊天里——那些说明会滚走。

当下一步阻塞你的是要操作仪表盘时，就该用它：

| 场景 | wizard 做什么 |
| --- | --- |
| 新开发者需要在应用启动前配置六个服务 | 按顺序打开每个仪表盘，捕获密钥，写入 `.env` 和 CI |
| 一次性迁移需要按特定顺序切换开关 | 将不可逆步骤排在确认门之后依次执行 |
| 项目需要从状态 A 一次性迁移到状态 B | 引导完成迁移，并报告无法完成的部分 |
| 你正准备把这些步骤写进 README | 改为编写可执行版本，步骤过期时会显式失败 |

不要用它来*决定*构建什么；那应该用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 和 [to-spec](https://aihero.dev/skills-to-spec)。

## 前置条件

生成 wizard 无需前置条件。生成的 wizard 运行在 bash 上，当某个阶段需要设置 GitHub secret 或 variable 时会使用 `gh`。如果 `gh` 缺失或未认证，运行不会失败。该阶段会显示警告，结束摘要会告诉你需要手动设置什么。

## 阶段

**阶段**（stage）是一个屏幕上的一个聚焦任务。脚本在阶段之间清屏，因此超出屏幕的阶段会丢失滚走的部分。你按依赖顺序编写阶段，并设置 `TOTAL_STAGES`，它驱动进度显示。

[skill](https://www.aihero.dev/ai-coding-dictionary/skill) 在编写任何脚本之前先界定流程范围。它读取仓库而不是凭空询问：`.env*`、`docker-compose*`、框架配置，以及 `.github/workflows/` 中所有 `secrets.*` / `vars.*` 引用。每个引用都是 wizard 必须产出的值。然后它向你展示有序的阶段列表以供确认。只有你确认后，它才将每个阶段映射到用户实际遵循的精确路径（"Dashboard → Developers → API keys → Reveal test key → copy"）。当它不知道当前 UI 时，会询问你或查阅文档，而不是编造点击步骤。

对于每个捕获的值，范围界定决定其去向：

| 目的地 | 何时 |
| --- | --- |
| 仅 `.env` | 本地开发需要，CI 不需要 |
| GitHub secret | CI 需要读取，且敏感 |
| GitHub variable | CI 需要读取，且公开 |
| `.env` 和 secret 都要 | 本地开发和 CI 都需要 |
| 都不需要 | 该阶段是纯操作：切换开关、升级计划 |

## 模板已解决 UX 问题

[模板](https://github.com/mattpocock/skills/blob/main/skills/engineering/wizard/template.sh) 提供了完整体验：带剩余时间的进度、确认门、跨平台 URL 打开（含 WSL）、密钥隐藏输入、幂等 `.env` upsert、`gh secret` / `gh variable` 写入，以及所有跳过项的结束摘要。`STAGES` 标记以上的所有内容都是固定库，每个 wizard 中完全相同，从不手动编辑。因为库从不改变，每个 wizard 的行为都一致。每个 wizard 的唯一工作是界定流程范围并编写其阶段。

编写 wizard 的 agent 从不端到端运行它，因为脚本会打开浏览器并等待人工输入。agent 改为静态检查：`bash -n`、可用时的 `shellcheck`，以及追踪每个值是否落在范围界定所说的位置，每个 `set_secret` 名称是否匹配 CI 中真实的 `secrets.*` 引用。所以首次运行是你的，那次运行就是测试。

## 默认临时性

| 你拥有的 | 如何处理脚本 |
| --- | --- |
| 一次性迁移、个人配置、不会再重复的迁移 | 保存到临时目录或 `scripts/` 路径，运行后删除 |
| 仓库中下一个人也会需要的配置路径 | 提交它并从 README 链接，让他们运行脚本而不是再次询问 agent |

## 常见问题

**我的 API 密钥会进入模型上下文吗？**

不会。agent 编写脚本，不运行它。你自己运行脚本，它通过隐藏终端输入捕获密钥，直接写入 `.env` 或 `gh secret`。wizard 是一个 CLI，模型没有连接到它。这仅适用于 wizard 在运行时捕获的值。如果你在界定流程范围时把密钥粘贴到聊天中，它会像其他粘贴文本一样进入[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。

**我能返回修正输错的值吗？**

运行中不能。没有后退按钮。阶段向前执行，第 3 阶段答错意味着 Ctrl-C 重新运行。重新运行成本很低，因为已写入 `.env` 的任何值都会作为默认值提供，所以你按回车通过答对的阶段，只需重新输入错误的那一个。用户在发布周就提出了这个需求，至今仍未解决："很喜欢！不过有一件事，有没有办法返回修正已输入的内容？"

**它知道我已經配置了什么吗？**

部分知道，但比发布时的反应所假设的要少。它在询问前读取仓库（你的 `.env` 文件、`docker-compose`、框架配置、CI 中的 `secrets.*` 引用），因此它界定的是缺失的值，而不是像 README 那样从零开始。它不做的是检查第三方服务。如果 `.env` 中已有密钥，wizard 会提供它，按回车保留；如果你已创建 Stripe 账户但从未保存密钥，wizard 仍会送你去仪表盘获取。

**它在工作流中处于什么位置，在 grilling 和 spec 之后？**

没有特定位置。它是独立工具，不是链式步骤。常见的猜测是 `/grill-with-docs → /to-spec → /wizard`，这个顺序没问题，但触发条件是出现手动流程，这可以在任何时刻发生：开始前、构建中、或发布很久之后。它也可以作为发现工具。范围界定会发现任务的隐藏前置条件，比如你没想到的三个 API 密钥，在你投入工作之前。

**它能在 Claude Code 之外工作吗？**

脚本可以。它是纯 bash，无论哪个 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) 生成它，运行方式都相同。skill 本身是模型调用的，所以在各处都有列出：在 Claude Code 中输入 `/wizard`，在 Codex 中输入 `$wizard`，或直接描述你卡住的配置。模型调用也让它避开了 [#693](https://github.com/mattpocock/skills/issues/693)，该问题中 Claude 的桌面和 Web 应用会将*用户调用*的 skill 从[模型](https://www.aihero.dev/ai-coding-dictionary/model)列表中移除并报告为未安装。

**它以前是用户调用的吗？**

是的。现在改为模型调用，因此 agent 在遇到必须由你完成的步骤时会主动调用它。你之前能做的都没有失效。模型调用让 agent 和你一样可以调用 skill，所以 `/wizard` 行为不变。这一变更修复了一个故障。以前，构建中途遇到凭据墙的 agent 会把六个编号步骤倾倒到聊天中让你手动遵循。现在它会编写一个 wizard。

**它以前在 `in-progress/` 中。现在在哪？**

`engineering/`，自 v1.2 起。它从 beta 桶中毕业，现在随插件发布，因此随其他晋升集一起到达，无需单独安装。毕业时行为未变。

## 工作正常的标志

- 在任何脚本存在之前，你看到有序的阶段列表及每个阶段产出的值，并被要求确认。
- 每个 URL 都在请求该页面的值之前打开。你从不会被要求粘贴未引导你去获取的内容。
- 密钥盲输。敏感内容不会回显到滚动缓冲区。
- 每个阶段适合一个屏幕。你仍需要的内容没有滚走。
- Ctrl-C 重新运行会从上次中断处继续，将已保存的值作为默认值提供。
- 最终屏幕列出它写入的内容，并单独列出它无法完成、需你手动完成的内容。

## 适用位置

`wizard` 是随时可用的独立工具，位于自动化停止、必须人工点击的边界。它最近的邻居是 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills)，因为两者都是为了让仓库进入可用状态。那个配置此 skill 集，`wizard` 为其他一切生成配置路径。它也与 [implement](https://aihero.dev/skills-implement) 配合：当构建交付的功能需要凭据或手动切换时，wizard 覆盖只有人工能做的步骤。当你不确定哪个 skill 适合当前时刻，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。