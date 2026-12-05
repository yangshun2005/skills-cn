## 功能说明

`implement` 构建已经确定的工作。你把它指向一个 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket)、一份 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)，或你刚在对话中商定的计划，它就会编写代码、在接缝处驱动 [tdd](https://aihero.dev/skills-tdd)、边写边做类型检查、结束时运行 [code-review](https://aihero.dev/skills-code-review)，并提交到当前分支。

它从不重新打开计划。没有访谈、没有澄清轮次、不提议其他方案。上游已敲定的内容就是输入，该技能的全部工作就是把它变成一次提交。这正是它与在一个全新 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 里输入"构建这个"的区别——后者常常在构建的同时重新设计工作。

## 何时使用

你需要自己输入 `/implement` 来调用它，agent 不会自行使用。它带有 `disable-model-invocation: true`，因此其他技能也无法调用它。凡是 [ask-matt](https://aihero.dev/skills-ask-matt) 或 [to-tickets](https://aihero.dev/skills-to-tickets) 说"然后对每个 ticket 执行 `/implement`"的地方，那都是给你的指令，不是 agent 会主动做的事。

工作当前所在的位置决定这是否是合适的技能：

| 工作位于…… | 使用 |
| --- | --- |
| 跟踪器上的一个 ticket | `/implement #42`，每个[会话](https://www.aihero.dev/ai-coding-dictionary/session)一个 ticket，ticket 之间[清除](https://www.aihero.dev/ai-coding-dictionary/clearing)上下文 |
| 一份 spec，尚未拆分，且构建跨多个会话 | 先用 [to-tickets](https://aihero.dev/skills-to-tickets)，然后对每个 ticket 执行 `/implement` |
| 一份 spec，且构建规模小 | 直接对 spec 执行 `/implement` |
| 只存在于你刚进行的对话中，且规模仍然小 | 就在同一窗口直接执行 `/implement` |
| 尚未写到任何地方 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，如果没有代码库则用 [grill-me](https://aihero.dev/skills-grill-me) |
| 一个具体行为，想测试先行，且没有 spec | 直接用 [tdd](https://aihero.dev/skills-tdd) |
| 已构建完成，想检查 | 直接用 [code-review](https://aihero.dev/skills-code-review) |

同会话的情况值得特别说明，因为该技能自己的第一行并未涵盖它。`SKILL.md` 写的是"spec 或 tickets"，这会促使 [模型](https://www.aihero.dev/ai-coding-dictionary/model)去寻找一个不存在的文件。如果计划只存在于对话线程中，调用时请说明。

## 前提条件

`implement` 提交到你当前所在的分支。它不创建分支，也不询问。开始前请确认你在希望承载该工作的分支上。

如果 ticket 来自 [to-tickets](https://aihero.dev/skills-to-tickets)，[setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 已配置好它们所在的跟踪器。`code-review` 在收尾时读取同一配置以找到原始 spec。

## 一次运行做什么

一次运行有五个步骤，按顺序：

1. 读取 ticket 及其 spec（如果有），并确定接缝。
2. 在预先商定的接缝处驱动 [tdd](https://aihero.dev/skills-tdd)，一次一个红-绿切片。
3. 频繁做类型检查，边写边运行单个测试文件。
4. 结束时运行一次完整测试套件。
5. 运行 [code-review](https://aihero.dev/skills-code-review)，然后提交到当前分支。

一次运行覆盖一个 ticket。[to-tickets](https://aihero.dev/skills-to-tickets) 产出的 ticket 是按单个全新[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)大小切分的曳光弹式垂直切片，因此预期的节奏是：清除上下文、实现一个 ticket、提交、再次清除。每次运行只需要它的 ticket 和 spec，因此你可以丢弃上一个 ticket 的上下文。

## 预先商定的接缝

该技能的核心概念是**接缝**，即你在不深入内部的情况下观察行为的公共边界。测试位于接缝处。当接缝在任何代码存在之前就已商定，测试就能持久，你可以在其下重写实现而不改动测试。

"预先商定"这部分很重要，也是该技能最薄弱之处。`implement` 内部没有任何东西来商定接缝。`tdd` 才是负责询问的技能，它拒绝在未确认的接缝处编写测试。因此实际上，商定要么在上游的 spec 中发生，要么在运行的第一轮交流中发生。如果哪里都没有发生，运行就变成"只管写代码"，且没有任何警告。在 spec 中命名接缝正是防止这种情况的办法。

## 常见问题

**它完成了，但我的 ticket 仍然开着，验收标准仍未勾选。**

正确，且符合预期。`implement` 没有完成步骤。它在提交处结束，从不触碰工作项。在 GitHub Issues 和本地 markdown 跟踪器上都是如此，所以这不是跟踪器集成问题。它也不处理 `code-review` 产生的发现，不勾选原始 issue 上的 `- [ ]` 复选框。请自行关闭 ticket 并核对验收标准。这在依赖链上最为重要，因为 `to-tickets` 将前沿定义为所有阻塞项都已关闭的 ticket。如果没有任何东西被关闭，就永远不会有东西看起来被解除阻塞。

**我可以一次指向所有 ticket，或并行运行多个吗？**

用 `/implement` 不行：一次调用，一个 ticket。要在一次运行中处理整份 spec，请用 [implement-spec](https://aihero.dev/skills-implement-spec)，它把就绪前沿上的每个 ticket 交给各自 worktree 中的[子代理](https://www.aihero.dev/ai-coding-dictionary/subagent)，然后把结果合并到一个集成分支。在一个检出中并排运行多个 `/implement` 会话比"不支持"更糟。一份现场报告描述了：一个会话中的 `git commit --amend` 落到了另一个会话的提交上，一个 stash 从 `refs/stash` 中消失，提交落到了错误的分支上——全都在一个下午、跨三个 issue 发生。这些会话共享一个工作目录、一个索引和一个 HEAD。用户用 git worktree 绕过此问题，但 `refs/stash` 也跨 worktree 共享，所以仅靠 worktree 无法解决 stash 的情况。

**它可以打开 Pull Request 而不是提交吗？**

没有内置。它直接提交到当前分支。有些人觉得这太急切，因为代码在他们验证可用之前就落地了。没有配置标志，也没有 PR 模式。人们在调用时覆盖它（"提交到分支并打开 PR"）或编辑本地副本的技能。当 agent 确实编写 PR 时，[pr](https://aihero.dev/skills-pr) 会塑造其正文。

**我可以把审查排除在运行之外吗？**

可以。有些人不希望它在那里，因为 agent 审查自己刚写的代码会偏向自己的方案。在一个全新会话中针对固定点运行 [code-review](https://aihero.dev/skills-code-review) 是有效的替代方案。同样的偏向也是该技能在两个独立子代理中运行两个轴的原因。

**一个 ticket 烧了 150k token。我用错了吗？**

大概没有。更可能是 ticket 太大。一次运行会做代码库探索、每个接缝的红-绿循环、完整套件和一次审查，所以一个非平凡的 ticket 超过 100k [token](https://www.aihero.dev/ai-coding-dictionary/token) 是正常的，而非出问题的迹象。修复在上游。在 [to-tickets](https://aihero.dev/skills-to-tickets) 中把 ticket 调整到合适大小，使每个都适配一个全新窗口。如果单个 ticket 持续超标，拆分它，而不是提高[投入](https://www.aihero.dev/ai-coding-dictionary/effort)级别。

**在新会话中 `/implement #2` 处理了完全不相关的东西。**

agent 把 `#2` 解析成了上下文中的另一个编号列表，比如 todo 文件或清单，而不是配置的跟踪器。`implement` 现在会从 issue 跟踪器获取传入的引用（及其 spec，如果有），在开始前说明 ticket 的标题，并在引用有歧义时询问。检查该标题是否与你想要的 ticket 匹配；传入 issue URL 或 `owner/repo#2` 可完全消除歧义。

## 工作正常的标志

- 会话以读取 ticket 或 spec 并重述将构建什么开始，而不是问你要构建什么。
- 你能在跟踪记录中看到实际的 `tdd` Skill 工具调用，而不仅仅是 diff 中出现测试。
- 类型检查和单个测试文件在运行中反复执行，完整套件在接近结束时运行一次。
- 运行在你未催促继续的情况下到达当前分支上的一次提交。
- diff 是一个 ticket 的变更量：贯穿每一层的垂直切片，而不是多个 ticket 被扫到一起。

## 所处位置

`implement` 是主链的构建步骤：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

它的邻居是 [to-tickets](https://aihero.dev/skills-to-tickets)，它产出 `implement` 消费的 ticket 并声明决定其顺序的阻塞边；[tdd](https://aihero.dev/skills-tdd)，它在每个接缝处内部驱动；以及 [code-review](https://aihero.dev/skills-code-review)，它在提交前运行。它位于规划技能的下游并信任它们。它不重新验证所接收内容的形态，因此结构糟糕的映射或水平分层的 ticket 会按原样构建。

这种信任正是 [wayfinder](https://aihero.dev/skills-wayfinder) 在 [to-spec](https://aihero.dev/skills-to-spec) 处并入链、而不是把其映射直接循环进 `implement` 的原因。只有当投入最终很小时，才从映射直接进入 `implement`。

当你不确定自己处于哪个流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 是整个技能集的路由器。