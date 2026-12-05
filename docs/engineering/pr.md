## 功能说明

`pr` 定义 Pull Request 正文的结构：**Summary** 展示改动，**Evidence** 证明改动有效，**Merge Danger** 说明合入风险。它是格式参考，不是工作流。它不推送分支、不创建 PR、不决定 PR 内容。它告诉 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 写正文时应该长什么样。

Summary 是可视化内容，不是段落。默认的 PR 正文用散文描述 diff。这里选择**最小视图**把关键点讲清楚（伪代码、调用树、组件树、文件树、Mermaid 图或有形状的 diff），周围文字保持简短。审阅者已经打开了 diff，正文的作用是在他们阅读之前先展示其形状。

## 何时使用

输入 `/pr`，或 agent 在写 PR 正文时自动调用。

| 你的情况 | 使用 |
| --- | --- |
| 分支已就绪，需要一个审阅者能快速扫读的正文 | `pr` |
| 代码已写完但还没人审阅 | 先用 [code-review](https://aihero.dev/skills-code-review)，再用 `pr` |
| PR 已打开，审阅意见正在返回 | 本组暂无对应技能；`pr` 只写正文 |

## 模板

三个部分，按此顺序：

- **Summary**：一个或多个小视图，每个紧挨着它所支撑的简短文字。用一个，有时用几个，很少全用。只保留审阅者需要的调用、文件、Props 和边界。
- **Evidence**：改动前后对比。改动是视觉性的且[环境](https://www.aihero.dev/ai-coding-dictionary/environment)允许时，截图是最强证据。否则用之前失败、现在通过的那个具体测试（写成伪代码），或发生变化的控制台输出。
- **Merge Danger**：改动是**单向门**还是**双向门**，以及**爆炸半径**。双向门回退成本低；单向门（破坏性迁移、移除公开 API、难以回退的决策）则不然。爆炸半径指出改动出错时可能损坏什么：布局偏移、API 的调用方、移动端响应式。

门的判断是核心。它把"这个能安全合入吗？"从直觉变成审阅者可以反驳的明确主张。它也告诉审阅者该把[人工审阅](https://www.aihero.dev/ai-coding-dictionary/human-review)花在哪里。双向门、小爆炸半径的快速扫读；单向门慢慢读。

## 常见问题

**能信任 agent 自己做的门的判断吗？**

不能盲信，这正是要求它明确说出来的原因。写改动的 agent 同时也在给它打分，所以当它说"双向门、小爆炸半径"时最该怀疑。diff 也常常掩盖改动是否可逆。正如一位用户所说，"回滚一个提交不会撤回一批已发出的邮件"，一个带开关的发布只有在第一次以新格式写入之前才算双向门。该技能给 agent 的是定义（破坏性操作和难以回退的决策属于单向门），不是检查清单，所以要最仔细地检查 Merge Danger 那一行。两个办法有帮助：确保 agent 面前有[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)或[规格](https://www.aihero.dev/ai-coding-dictionary/spec)，而不只是 diff；把仓库一贯视为单向门的改动（Schema 迁移、任何向外发布或删除的操作）写在 agent 做判断前能读到的地方。

**它会帮我创建 PR 吗？**

不会。`pr` 只负责正文。[implement](https://aihero.dev/skills-implement) 以提交到当前分支结束。要求提供创建 PR 的技能或选项（`/to-pr`，或让 `implement` 创建 PR 而非提交）仍是未落地的提案。一位用户的变通做法是在本地用一句话覆盖 `implement`，让它创建 PR。[implement-spec](https://aihero.dev/skills-implement-spec) 是例外：当你的 Issue 跟踪器通过 PR 关闭工作，或你主动要求时，它会创建草稿 PR。由于 `pr` 由模型调用，你让 agent 创建 PR 时，它就会用这个结构写正文。

**它会不会又产出一大堆文字和图表？**

该技能就是为了防止这种情况，但仍可能发生。用户对 agent PR 正文的抱怨很一致："摘要很长，但我只需要知道改了什么、怎么验证的、可能坏什么、能不能安全合入。"该技能要求 agent 跳过前言、保持文字简短、选最小视图，通常一个视图，很少全用。如果你还是收到一堆图表，说明 agent 没遵守。如果正文巨大是因为 diff 巨大，那问题在 PR 的体量，`pr` 不会帮你拆分。

**我的仓库已有 PR 模板，用哪个？**

默认都不用。`pr` 有自己的模板，不会去找 `.github/pull_request_template.md` 或类似文件。多位用户要求该技能使用仓库模板。如果你不做处理，agent 对同一份文档会有两套冲突的指令。在仓库的 agent 文档里解决，例如填写仓库模板，并在其下放 Summary、Evidence 和 Merge Danger。

**输出是 HTML 吗？为什么 Mermaid 图不渲染？**

输出是 Markdown 的 PR 正文，不是 HTML 页面。GitHub 和 GitLab 会在 PR 描述中渲染 Mermaid 块，但终端不会，所以 agent 在本地展示给你时，图看起来是原始文本。使用 CLI 工具的用户用 ASCII Mermaid 渲染器，或让 agent 把 HTML 版本附加到 PR 上来变通。Mermaid 是六种视图之一。调用树、文件树或有形状的 diff 在任何地方读起来都一样。

**它能整理返回的审阅意见吗？**

不能。它写完正文就停。用户不止一次要求提供一种方式来分拣其他开发者或审阅机器人的意见（哪些值得处理，哪些不是问题）。该技能不做这件事。

**PR 变化时它会保持正文更新吗？**

不会。它只在某一时间点写正文，审阅过程中发生变化的 PR 会让正文过时。大幅改动后让 agent 重写正文。agent 又是在写 PR 正文，所以会用同样的结构。

**我的改动没有 UI，Evidence 放什么？**

除截图之外的一切。只有当改动是视觉性的时候，截图才是最强证据。对于迁移、后台任务或重构，证据是之前失败、现在通过的那个具体测试，或发生变化的控制台输出。单说"测试全绿"是主张，不是前后对比。

**它能标注正文由 LLM 撰写吗？**

它自己不能。一位用户的做法是在仓库的 agent 文档里加一条常驻指令：agent 写的每个 Issue、评论和 PR 都以一行披露结尾。这条规则属于仓库，覆盖 agent 发布的一切，而不是放在某一种文档的模板里。

## 生效标志

- 不打开 diff，仅凭 Summary 视图就能看出 PR 改了什么。
- 正文没有前言：直接从 Summary 标题开始。
- Evidence 部分展示前后对比，而不是声称测试通过。
- 每个 PR 都说明门和爆炸半径，且单向门正是你会慢下来读的那些。

## 所处位置

当构建以 Pull Request 形式交付时，`pr` 位于审阅和回顾之间：`to-spec → to-tickets → implement → code-review → pr → retro`。它由模型调用，所以 agent 在该链条之外写 PR 正文时也会自行触发。

- [code-review](https://aihero.dev/skills-code-review) 在它之前运行，因为 PR 正文应描述已经审阅过的 diff。
- [implement](https://aihero.dev/skills-implement) 产出正文所描述的提交。

不确定当前情况该用哪个技能时，[ask-matt](https://aihero.dev/skills-ask-matt) 会在整个技能集中路由。