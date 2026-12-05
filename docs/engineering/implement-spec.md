## 功能说明

`implement-spec` 接收一份 [spec](https://www.aihero.dev/ai-coding-dictionary/spec) 及其 [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket)，一次运行全部落地。编排 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 把每张 ticket 交给一个实现者 [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent)，后者在自己的 git worktree 中工作；每个完成的分支合并进同一条**集成分支**，再对结果运行 [code-review](https://aihero.dev/skills-code-review)，最后关闭这些 ticket。

它把 tickets 当作**任务图**读取，而非列表。阻塞边决定哪些可以开始，因此任意时刻都存在一个**前沿**——所有阻塞项均已落地的 ticket 集合，前沿上的每张 ticket 同时运行。这就是它与逐张处理 ticket 的区别。节奏由图的形状决定，而非 tracker 上 ticket 的排列顺序。

## 适用场景

需手动输入 `/implement-spec` 调用，agent 不会自行使用。

| 你的情况 | 选择 |
| --- | --- |
| 一份已拆成带阻塞边 tickets 的 spec，想一次运行全部落地 | `/implement-spec` |
| 逐张处理 ticket，在自己的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)中，ticket 之间[清空](https://www.aihero.dev/ai-coding-dictionary/clearing) | [implement](https://aihero.dev/skills-implement) |
| spec 尚未拆成 tickets | 先 [to-tickets](https://aihero.dev/skills-to-tickets) |
| 没有真正任务图的小改动 | 直接用 [implement](https://aihero.dev/skills-implement) |

## 前置条件

- **一个 issue tracker。** 该技能从 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置的 tracker 读取 ticket 并在其上关闭。若未配置，它会停止并提示你先运行该技能，而不是猜测。
- **带阻塞边的 tickets**，由 [to-tickets](https://aihero.dev/skills-to-tickets) 写出。没有边，图是平的，所有 ticket 同时开始。
- **一个能在后台运行 subagent 并为每个 subagent 分配 git worktree 的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)。** 该技能的意义在于同时运行 ticket，因此在一次只运行一个 subagent 的 harness 上，它只是一个更慢的 `implement`。

## 集成分支

所有内容落在一条分支上。每个实现者：

1. 开始前确认其 worktree 基于集成分支，
2. 用 [tdd](https://aihero.dev/skills-tdd) 构建 ticket，一次一个切片，红-绿推进，
3. 报告完成前把集成分支最新提交合并进自己的分支，使落地成为快进合并。

是否存在 Pull Request 由 tracker 决定。若你的 tracker 通过 PR 关闭工作，或你主动要求，技能会在首次合并后开一个草稿 PR。结束时它重写 PR 正文，把 code review 的报告评论到 PR 上并标记为就绪。否则运行停在集成分支上，每张 ticket 按你 tracker 关闭工作的方式关闭——对本地 markdown tracker 可完全离线工作。

实现者通过[上下文指针](https://www.aihero.dev/ai-coding-dictionary/context-pointer)（spec、ticket、共享探索笔记、早前提交）与编排者沟通，而非粘贴摘要。这让每个 subagent 的提示保持精简，也为编排者的窗口留出容纳任务图的空间。

## 常见问题

**这与我逐张运行 `/implement` 有何不同？**

这正是该技能要回答的问题。在它发布前，人们不断自建版本，一位用户描述了需求：他们想要"subagent 实现 tickets"，而不是"在一份 spec 可能含 5 张以上 ticket 时，逐个创建新会话并让它们一张张实现"。用 `implement` 时你是调度者：每张 ticket 一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)，中间清空，并自己跟踪哪些 ticket 已解除阻塞。`implement-spec` 把这项工作交给一个编排会话。代价是你不再逐张阅读落地的工作；你在最后审查集成分支。要开始一次运行，清空上下文并输入 `/implement-spec`，附上指向 spec 的指针（issue 编号或文件路径）。对于没有真正任务图的小改动，跳过它，直接用 `implement`。

**它需要 GitHub 吗？我想让它停在分支上。**

不再需要。一位喜欢进行中版本的用户恰好有此抱怨："它在最后创建一个 PR，这需要像 GitHub 这样的在线仓库。我希望它能离线完成同样的工作，并停在所有工作已合并的分支上。"现在运行结束于集成分支。只有当配置的 tracker 通过 PR 关闭工作或你主动要求时才开 PR，因此在本地 markdown tracker 上，运行结束时每张 ticket 已关闭、工作已合并在分支上。

**它的审查与修复循环跑了好几个小时，或不断"修复"尚未构建的 ticket。**

这两种情况都发生在 `code-review` 运行于技能指定点之外的任何位置时。它把代码与整份 spec 对比，因此只有在所有 ticket 落地后才有意义。若在运行中途执行，每张未构建的 ticket 都会被读作失败。agent 随后构建那张 ticket，又触发一次审查。结束时技能运行一次 `code-review`，把所有发现发给一个修复 subagent，但尚未规定修复后何时停止。一位用户报告一个五 ticket 的功能"审查与修复循环花了大约四小时"。若你看到第二次大范围审查开始，告诉它针对已修复的发现运行聚焦检查并停止。预期首次审查会发现真实问题。运行的产出是一份由审查补全的草稿，不能单独发布。

**它会像 implement 那样驱动 tdd 吗？**

现在会，起初不会。运行进行中版本的用户注意到"实现者 subagent 不继承 /tdd 指令"，因此一旦从一张 ticket 扩展到整份 spec，红-绿就停止了。现在每个实现者用 `tdd` 构建 ticket。仍没有像 `implement` 会话中那样交互式商定接缝的步骤，所以若想固定接缝，请在 spec 或 tickets 中写明。

**两个并行实现者在同一文件上冲突，或为同一事物取了不同名字。**

Worktree 不消除冲突，只是推迟到合并时。从 ticket 文本写出的阻塞边是对每张 ticket 将触及哪些文件的猜测，而"代码库不同部分"的两张 ticket 仍可能共享一个消息目录、配置注册表或类型。每个实现者只看到自己的 ticket 和共享笔记，从不看到对方进行中的工作，因此一位用户的 web 和 mobile ticket 把同一字符串分别加为 `blockedSince` 和 `blockedOn`。当两张前沿 ticket 触及同一共享文件时，要么在它们之间加一条阻塞边使其先后运行，要么让探索笔记固定每张 ticket 添加的确切名称。

**被阻塞的 ticket 从不开始，即使其阻塞项已合并。**

这是 GitHub 上的已知问题。tracker 的 blocked-by 计数只在阻塞项*关闭*时下降，而 ticket 通常在 PR 合并时关闭，即运行结束时。tracker 是起始图的正确来源，但在运行中途会过时。告诉编排者自行跟踪哪些 ticket 已合并进集成分支，并据此计算前沿。

**这会取代 Sandcastle 或 AFK 脚本吗？**

不会。人们这样问是因为技能现在深入实现："Sandcastle 还有意义吗？你的技能现在似乎也能处理实现了。"`implement-spec` 让一个 agent 在一个 harness 会话内负责编排，无需基础设施，且可观察和引导。对于真正 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) 的工作，确定性循环（[Sandcastle](https://github.com/mattpocock/sandcastle)、shell 脚本、CI 任务）更快、更便宜、更可靠，因为没有 agent 做编排决策。

**某张 ticket 的关键测试在其 worktree 中被跳过，却报告为绿。**

worktree 只包含 git 跟踪的内容。读取被 gitignore 的 fixture、本地数据库或凭据的测试可能在那里静默跳过。对于验证依赖未跟踪材料的 ticket，告诉编排者在主检出中运行它。

## 生效标志

- 只要图允许，多个实现者同时运行，而非一个接一个。
- 一张 ticket 在其最后一个阻塞项落地集成分支后立即开始，而非整个运行结束时。
- 每张 ticket 的 trace 显示 `tdd` 在运行，代码前有失败的测试。
- 合并进集成分支是快进，而非解决冲突。
- 运行结束于一条分支，每张 ticket 已关闭，仅当 tracker 需要时才开 PR。

## 所处位置

`implement-spec` 是主链的构建步骤，作为逐张运行 [implement](https://aihero.dev/skills-implement) 的并行替代：

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

它的邻居是 [to-tickets](https://aihero.dev/skills-to-tickets)——声明它作为任务图读取的阻塞边，以及 [code-review](https://aihero.dev/skills-code-review)——它在收尾前对集成分支运行。当你不确定处于哪个流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 是整个技能集的路由器。