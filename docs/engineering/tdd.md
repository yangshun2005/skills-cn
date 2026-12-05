## 功能说明

`tdd` 以测试先行的方式构建功能或修复缺陷：先写一个失败的测试，再写刚好能通过它的代码，然后处理下一个行为。它承载了让这个循环产出值得保留的测试的标准：什么是好的测试、测试放在哪里、Mock 用来做什么，以及让测试套件变得毫无价值的三种反模式。

在你未先确认测试接缝之前，它不会在任何接缝处写测试。在任何测试存在之前，它会列出打算测试的公共边界，并停下来等你确认。测试精力是有限的，这一步把它花在关键路径上，而不是每个边界情况。`tdd` 还是一个**参考**，不是驱动器。它包含循环的规则，由其他东西（你，或 [implement](https://aihero.dev/skills-implement)）运行应用这些规则的[会话](https://www.aihero.dev/ai-coding-dictionary/session)。

## 何时使用

输入 `/tdd`，或当任务符合时[代理](https://www.aihero.dev/ai-coding-dictionary/agent)会自动使用它：以测试先行方式构建功能或修复缺陷，或者当你说"红-绿-重构"时。

当有具体行为要构建、有输入和可观察的输出，并且你想要能经受重构的测试时，使用它。

| 你的情况 | 去哪里 |
| --- | --- |
| 有明确输入和输出的行为（业务逻辑、请求/响应契约、转换、校验） | `tdd` |
| 行为尚未确定 | [to-spec](https://aihero.dev/skills-to-spec)，它也会在写任何代码之前确认测试接缝 |
| 问题实际上是接口的形状，而不是测试 | [codebase-design](https://aihero.dev/skills-codebase-design) |
| 你有[规格](https://www.aihero.dev/ai-coding-dictionary/spec)或[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)，想让人替你跑完整个构建 | [implement](https://aihero.dev/skills-implement)，它按工单驱动 `tdd` |
| 配置、接线、胶水代码、类型注解、直接的 CRUD 委托 | 这里都不太适合；见下方未解决的缺口 |

最后一行是真实的缺口。该技能决定接缝*放在哪里*，但其中没有任何东西决定一个变更*是否*值得跑这个循环。如果你在一个没有独立事实来源可供断言的变更上运行它，你会得到一个复述实现的测试。这就是该技能警告的同义反复反模式，只是从另一个方向到达的。这是 [issue #746](https://github.com/mattpocock/skills/issues/746)，目前仍开放。在它关闭之前，这个判断由你自己做，或者把规则写进你的 `CLAUDE.md`。

## 前置条件

需要安装 [codebase-design](https://aihero.dev/skills-codebase-design)。`tdd` 过去自带深模块和接口设计说明；v1.0 删除了它们，改用共享技能，`tdd` 现在使用它的接口设计词汇。没有其他要求；该技能是[无状态](https://www.aihero.dev/ai-coding-dictionary/stateless)的，不写自己的文件。

## 循环，以及它运行的接缝

该技能基于三个术语。

**红-绿。** 写失败的测试，然后只写刚好能通过它的代码。不要为下下个测试写代码。没有重构阶段。该技能在 2026 年 6 月删除了它，因为代理几乎从不执行，而且评审和实现作为独立会话效果更好。重构属于 [code-review](https://aihero.dev/skills-code-review)。

**垂直切片。** 在一个接缝处写一个测试，然后写最小实现，然后重复。第一个循环是**曳光弹**，端到端证明一条路径。相反的是水平切片：先写所有测试，再写所有代码。批量写的测试验证的是*想象中*的行为。它们检查事物的形状而不是用户做什么，并且在你理解实现之前就把你锁定在某个测试结构上。

**预先约定的接缝。** 接缝是你在不深入内部的情况下观察行为的公共边界。这条规则没有例外。没有测试放在未确认的接缝处。在完整链条中，接缝在更早的 [to-spec](https://aihero.dev/skills-to-spec) 阶段就已约定："`/tdd` 被要求只在预先约定的测试接缝处工作，`/code-review` 检查只使用了约定的测试接缝。"单独调用时，`tdd` 直接问你。

它旨在防止的三种反模式：

| 反模式 | 特征 |
| --- | --- |
| 实现耦合 | 重命名内部函数时测试失败，尽管行为没有变化。Mock 内部协作者、断言调用次数、用数据库查询而非接口来验证。 |
| 同义反复 | 期望值按代码计算的方式计算，所以测试按构造通过。期望值必须来自其他地方：已知正确的字面量、演算示例、规格。 |
| 水平切片 | 在任何实现之前就落地一批测试。 |

Mock 只用于系统边界：外部 API、时间、随机性，有时是文件系统或数据库。永远不要 Mock 你自己的模块。

## 常见问题

**为什么它不重构？描述里说的是"红-绿-重构"。**

因为重构步骤被删除了，而描述没有。删除是故意的。代理几乎从不做这一步，而且把实现和评审放在独立会话中效果更好。结果是否仍按书本算作 TDD，不如这个循环是否产出更好的代码重要。触发短语和正文之间的不一致已记录为 [issue #589](https://github.com/mattpocock/skills/issues/589)，目前仍开放，所以"红-绿-重构"继续作为触发该技能的短语有效。你得到的是红-绿，重构在 [code-review](https://aihero.dev/skills-code-review) 中。

**它让我选择测试接缝，但我不知道选哪个。**

这是该技能被报告最多的摩擦（[issue #607](https://github.com/mattpocock/skills/issues/607)）。提示只按名称列出候选接缝，没有说明每个接缝能捕获或遗漏什么，所以你是在标签之间做选择。目前还没有修复发布。实际的变通方法是在回答之前让代理说明权衡：组件级接缝遗漏了什么而集成接缝能捕获，以及它慢多少。这也是为什么链条在 `to-spec` 中预先约定接缝，在那里你能看到整个功能，而不是一个提示。

**它在测试之前就写了实现，尽管技能说先红。**

这会发生。一位用户就此追问[模型](https://www.aihero.dev/ai-coding-dictionary/model)，得到了异常诚实的回答："我知道技能说'一次一个测试，看它因正确的原因失败'。我读了。我只是默认了我的习惯。"该技能接受这一点。没有指令能让代理 100% 遵守，更严格的措辞会限制代理的创造力而收益甚微。即使代理不严格遵守，这个循环也值得跑，因为整体结果仍然更好。如果某个切片严格要求遵守，盯着运行过程，而不是指望技能来强制执行。

**它应该先写浏览器测试或端到端测试吗？**

通常不应该，而且技能不会阻止它。一位用户报告代理先写了一个 Playwright 测试，然后花了很长的循环反复重跑它，并得出结论*测试*坏了，而功能还不存在。浏览器测试慢到红-绿反馈循环不再划算。在你仓库的 `CLAUDE.md` 中声明浏览器测试在行为工作之后进行。

**`/tdd` 会取代 `/implement`，或课程中的 `/do-work` 吗？**

不会。`/tdd` 记录方法论；`/implement` 是一个简单的工作→反馈→提交循环，是 `/do-work` 的直接替代。课程中单一的 `/do-work` 步骤现在拆分为 `/implement`、`/tdd` 和 `/code-review`。如果你问针对一个工单该运行哪个，答案几乎总是 `/implement`。

**深模块和接口设计指导去哪了？**

在 v1.0 中进入了 [codebase-design](https://aihero.dev/skills-codebase-design)，经过泛化以便多个技能共享一套词汇。`refactoring.md` 同时离开；重构现在是 [code-review](https://aihero.dev/skills-code-review) 的职责，该技能承载 Fowler 坏味道基线。

**它知道我的其他工单吗？**

不知道。针对一个工单运行时，它可能提出属于兄弟工单的工作，因为它看不到 Issue 图的其余部分（[issue #129](https://github.com/mattpocock/skills/issues/129)）。这不是 `tdd` 的职责。把规格和工单一起传入有帮助；一开始就把工单大小调整合适更有帮助。

## 工作正常的标志

- 它在任何测试文件存在之前停下来，列出打算测试的接缝，并等待。
- 出现一个测试，变红，得到刚好够的代码通过，然后才出现下一个测试，而不是一批测试后跟一批代码。
- 测试名称读起来像能力（"user can checkout with valid cart"），而不是内部实现（"checkout calls paymentService.process"）。
- 断言中的期望值是可以追溯到规格的字面量，而不是按代码计算方式重新计算的值。
- 重命名内部函数不会破坏测试套件中的任何东西。
- Mock 只出现在外部边界（支付 API、时钟），从不在你自己的模块周围。

## 适用位置

`tdd` 在主链条的构建步骤内运行；它不是独立的步骤：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

[to-spec](https://aihero.dev/skills-to-spec) 预先约定测试接缝，[implement](https://aihero.dev/skills-implement) 按工单驱动 `tdd`，[code-review](https://aihero.dev/skills-code-review) 事后检查只使用了约定的接缝，并承担 `tdd` 不再做的重构。它的另一个邻居是 [codebase-design](https://aihero.dev/skills-codebase-design)，即 `tdd` 使用的接缝和深模块词汇的共享来源。你也可以单独使用它，只要有具体行为要构建且没有完整规格在起作用。当你不确定哪个技能适合你的情况时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。