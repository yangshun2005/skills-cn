## 功能说明

`grill-me` 接收一个**粗略的想法**，通过访谈追问，直到你能对它做出承诺。你不需要先有完整方案才能开始，因为[会话](https://www.aihero.dev/ai-coding-dictionary/session)的目的就是产出方案。它按**轮次**提问。每一轮都是完整的**前沿**，即所有前置条件已确定的问题。因此它绝不会问你一个依赖尚未听到的答案的问题。

它是**[无状态的](https://www.aihero.dev/ai-coding-dictionary/stateless)**。不写文件，不留下工作区。唯一的结果是你脑中更清晰的想法。

## 何时使用

输入 `/grill-me` 调用；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行使用它。在**全新对话**中启动，不要叠加在 agent 已写好的方案上。

一旦有了值得认真对待的想法（一个功能、一个产品方向、一个商业决策、一篇写作），就应尽早使用，远在你弄清它涉及什么之前。模糊不是等待的理由，因为会话的目的就是消除模糊。如果你已经能精确描述它，就不需要 grill 了。

三种 grilling 技能选哪个，取决于你面对的情况：

- **任何内容、任何场景。** 用 `grill-me`。不需要仓库，不写文件，主题不必是代码。
- **需要对齐代码库。** 用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)。同样的访谈，但[有状态](https://www.aihero.dev/ai-coding-dictionary/stateful)：读取代码，将所学记录在 `GLOSSARY.md` 和 ADR 中。
- **规模太大，一次会话装不下。** 用 [wayfinder](https://aihero.dev/skills-wayfinder)。它将工作绘制成地图，在其中运行 grilling 会话。

关闭 [plan mode](https://www.aihero.dev/ai-coding-dictionary/agent-mode)。plan mode 会让 agent 急于产出方案，而你需要它持续提问。

## 是对话，不是面试

技能负责提问，但**你**掌控范围。人们常忽略这一点。这决定了会话是将想法转化为决策，还是产出自信的废话。

失败模式是**被动**：对四十个问题回答"同意、同意、同意"，最后得到一份 agent 写的、你点头的方案。感觉有成效，因为很长。但你什么都没决定，结果看起来比实际更确定。

主动意味着掌舵。对不够详细的问题提出异议。范围漂移时说出来。回答"我不知道"并当真。这个技能帮助工程师，不替代工程师。结果质量取决于你的回答质量，而非问题数量。

相反的错误真实但少见：在访谈中停留太久，始终没进入编码。

## 可 grill 与不可 grill

有些问题靠谈话能回答。有些不能，再怎么 grill 也没用。

"一个长表单还是三个页面？"和"这个交互应该是什么感觉？"是**不可 grill 的**。你需要先有东西可反应才能回答。遇到这类问题，停止 grilling。用 [prototype](https://aihero.dev/skills-prototype) 构建一次性版本，看一看，再回来用一句话回答。

试图用谈话解决不可 grill 的问题时，会话会变得过长。agent 不断换说法，你不断猜，范围随不确定性膨胀。

## 有效的标志

- 你对某些内容有异议。没有你任何反驳的会话，是你不需要的会话。
- 问题分几轮到达，而非长时间一次一个，后续轮次明显建立在你之前所说的基础上。
- 你最终到了意料之外的地方，因为某个问题让你看到了一直在无意识中做的决定。
- 结束时，你能向不在场的人为每个选择辩护。

## 常见问题

**应该预期多少问题，怎么知道结束了？**
数轮次，不是问题数。四轮共四十六个问题是普通会话。当前沿为空时结束：所有分支都已访问，没有遗留未明说的假设。

**它问了我两百个问题。哪里出了问题？**
通常是范围太大。让 agent 先把工作拆成更小的部分，再逐个 grill。超长会话还会漂入**[迟钝区](https://www.aihero.dev/ai-coding-dictionary/smart-zone)**，此时[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)已满到问题质量下降。

**能回到一次一个问题吗？**
可以。在全局 `CLAUDE.md` 中加入：

```
When grilling, ask one question at a time.
```

**如果我真的不知道答案呢？**
说出来。"我不知道"是真实答案，你答不出的问题通常意味着该做原型而非猜测。

**写 spec 前要开新会话吗？**
不用。会话的价值在于你刚建立的[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。将同一对话直接交给 [to-spec](https://aihero.dev/skills-to-spec)。

**模型重要吗？**
比大多数技能更重要。Grilling 依赖[模型](https://www.aihero.dev/ai-coding-dictionary/model)自身对系统如何崩溃的知识，所以用你最好的模型。实现主要跟随上下文，那里用便宜的模型即可。

## 定位

`grill-me` 是**可独立运行、随处可用于任何事物**的技能。因为无状态，所以可移植。不需要仓库、工作区或配置，也不假设想法与软件有关。人们用它做商业决策、写作、下一步该做什么：任何自己无法想清楚的事。

可移植性是它与 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 的唯一区别。那个技能运行同样的访谈，但读取代码库以对齐，并将所学记录为 `GLOSSARY.md` 和 ADR。两者底层都使用 [grilling](https://aihero.dev/skills-grilling) 技能。`grill-me` 是用户调用的入口，不保留状态。

如果你 grill 的内容最终确实是软件，可以将同一对话交给 [to-spec](https://aihero.dev/skills-to-spec)，继续进入构建流程（这是选项，不是技能的重点）。不确定哪个流程适合时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。