`skills/` 下的技能按桶文件夹组织：

- `engineering/`：日常代码工作
- `productivity/`：日常非代码工作流工具
- `misc/`：保留但很少使用，不推广
- `in-progress/`：beta：有意公开，征集反馈，不随插件发布
- `deprecated/`：不再使用

`engineering/` 或 `productivity/`（**推广**桶）中的每个技能都必须在顶层 `README.md` 中有引用，并在 `.claude-plugin/plugin.json` 的 `skills` 数组中有条目（Claude Code 插件只发布推广集合）。`misc/`、`in-progress/` 和 `deprecated/` 中的技能不得出现在这两处。

安装命令逐字复制自 [.agents/install-block.md](./.agents/install-block.md)。`.claude-plugin/marketplace.json` 是本仓库自己的市场。除 Claude Code 外的所有 agent 都从它安装以获得自动更新，Claude Code 使用 `claude-plugins-official`。修改任一清单后运行 `claude plugin validate . --strict`。[ADR 0002](./.agents/adr/0002-ship-as-a-claude-code-plugin.md) 记录了原因。

顶层 `README.md` 中的每个技能条目必须将技能名称链接到其 `SKILL.md`。

每个桶文件夹都有一个 `README.md`，列出桶内每个技能及一行描述，技能名称链接到其 `SKILL.md`。推广桶的 `README.md` 和顶层 `README.md` 将条目分为 **User-invoked** 和 **Model-invoked**；非推广桶的 `README.md`（`misc/`、`in-progress/`）使用平铺列表。

`engineering/` 和 `productivity/` 中的技能还有面向用户的文档页 `docs/<bucket>/<skill-name>.md`（文档树镜像 `skills/` 下的这两个桶文件夹）。无论哪个桶，发布 URL 都是 `https://aihero.dev/skills-<skill-name>`：文档路径仅用于仓库组织。当你添加、重命名或更改 `engineering/` 或 `productivity/` 中技能的行为时，按照 [.agents/writing-docs.md](./.agents/writing-docs.md) 创建或重新同步其文档页。完成的页面包含四个部分：**What it does**、**When to reach for it**、**Common questions** 和 **It's working if**。`writing-docs.md` 包含模板、章节顺序以及在哪里寻找问题。非推广桶（`misc/`、`in-progress/`、`deprecated/`）中的技能**没有**文档页。唯一例外是被彻底移除的推广技能：其页面保留，标记为已归档（见 `writing-docs.md`）。

每个 `SKILL.md` 要么是用户调用（`disable-model-invocation: true` 加上 `agents/openai.yaml` 中的 `policy.allow_implicit_invocation: false`，仅人类可达），要么是模型调用（模型或用户可达）。见 [.agents/invocation.md](./.agents/invocation.md)。

[`ask-matt`](./skills/engineering/ask-matt/SKILL.md) 是路由器，映射每个用户可达技能及其关系。重新同步文档页的同一触发条件也适用于它：每当你添加、重命名、移除用户可达技能或改变其在流程中的位置时，重新阅读 `ask-matt` 的 `SKILL.md` 并更新，使映射保持准确：它从未提及的新技能，或它仍在路由的过时技能，都是说谎的路由器。

要将 `deprecated/` 和 `misc/` 之外的所有技能（重新）链接到本地 harness 技能目录（`~/.claude/skills`、`~/.agents/skills`），运行 `scripts/link-skills.sh`。每个条目是指向本仓库的符号链接，因此 `git pull` 可保持已安装技能最新；添加、移除或重命名技能后重新运行脚本。

本仓库的散文（`SKILL.md` 文件、文档、`README.md`、`CHANGELOG.md`、ADR、changeset、代码注释）中不得使用 em-dash。当句子需要 em-dash 时，改用逗号、冒号、句号、括号或连词重写，选择句子真正需要的；绝不做盲目的字符替换。

每个派发子 agent 的技能都要说明以全新上下文窗口启动它。某些 harness（例如 Codex）默认 fork 父对话，而 fork 会继承父上下文，这正是子 agent 要逃离的。

## Agent skills

### Triage labels

规范名称，不变。见 `docs/agents/triage-labels.md`。Issue 依据 [`SCOPE.md`](./SCOPE.md) 评判。