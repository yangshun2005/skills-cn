## 功能说明

`domain-modeling` 在你设计的过程中构建并打磨项目的**统一语言**。它会质疑与术语表冲突的术语，在你用词含糊时要求精确措辞，并用具体场景检验关系，直到边界完全清晰。

它是**主动**的纪律，不是被动的。任何技能都能读取 `GLOSSARY.md` 借用词汇。本技能用于你*修改*模型的时候，所以它会打断你。它在你敲定术语的那一刻、在对话进行中就把术语写入 `GLOSSARY.md`，而不是在最后产出一份整洁的术语表。最后写出的术语表只是[会话](https://www.aihero.dev/ai-coding-dictionary/session)的总结；内联版本才是会话的产出。

## 何时使用

输入 `/domain-modeling`，或任务匹配时由 agent 自动调用。实践中，自动调用是本技能最薄弱的部分。当 `grill-with-docs` 或 `wayfinder` 要求加载它时，[模型](https://www.aihero.dev/ai-coding-dictionary/model)常常加载 `grilling` 而跳过它。如果[盘问](https://www.aihero.dev/ai-coding-dictionary/grilling)会话跑完了，结束时 `GLOSSARY.md` 却没变，那就是发生了这种情况。请连同其他技能一起按名称显式调用它。

当问题出在*词语*上时使用它：

| 情况 | 做法 |
| --- | --- |
| 两个人对"取消"的理解不同 | `domain-modeling`：选定规范术语，把另一个列在 `_Avoid_` 下 |
| "Account"在三个文件里承担三种职责 | `domain-modeling`：拆分为 Customer 和 User |
| 你刚做了一个难以逆转的架构选择 | `domain-modeling`：如果该选择达标，它会提议写 ADR |
| 问题出在模块的*形状*：接缝在哪、接口有多深 | [codebase-design](https://aihero.dev/skills-codebase-design) |
| 你想在构建前盘问整个计划 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，它在底层驱动本技能 |
| 你只想查一个术语，不想改它 | 什么都不用。读 `GLOSSARY.md`。它就是个文件。 |

## 前置条件

无需预先准备。本技能写入两个位置，并都按需惰性创建：

- **仓库根目录的 `GLOSSARY.md`**。你敲定第一个术语时，本技能创建它。如果仓库根目录有 `GLOSSARY-MAP.md`，术语会写入该映射指向的各上下文 `GLOSSARY.md`。
- **`docs/adr/`**。本技能在第一个达标的 ADR 出现时创建它。

开始前不需要任何东西存在，本技能也不会预先创建任何东西。

## 两个产物，两套标准

术语表和 ADR 的标准不同。本技能的大多数麻烦都源于把两者混为一谈。

| | `GLOSSARY.md` | `docs/adr/NNNN-slug.md` |
| --- | --- | --- |
| 内容 | 术语。用一两句话说明某物**是**什么，被否决的同义词列在 `_Avoid_` 下 | 一个决策，用一到三句话：背景、选择、理由 |
| 写入标准 | 一个含糊的术语变得规范 | **三者兼备**：难以逆转、脱离上下文会令人意外、是真实权衡的结果 |
| 写入时机 | 内联，术语敲定的那一刻 | 提议，而非假定 |
| 绝不包含 | 实现细节、[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、草稿、通用编程概念 | 本次会话每个选择的日记 |

ADR 的三项检验缺任何一项就没有 ADR。容易逆转的决策反正会被逆转；不令人意外的决策没人会问；没有真实替代方案的决策只是记录了你做了显而易见的事。

`GLOSSARY.md` 的规则最重要，因为它在实践中最容易破。**它只是术语表，仅此而已。** 不加约束的话，模型会把"写入 `GLOSSARY.md`"当成许可，把你给的每个答案都持久化，文件就变成了流动的规格。这是本技能被报告最多的问题，跨多个模型都存在。

## 交叉引用及其边界

当你陈述某物如何工作时，本技能会检查代码并指出任何矛盾。*"你的代码取消整个 Order，但你刚说部分取消是可能的，哪个对？"* 本技能会让语言和代码在改动任何一方之前，先公开达成一致。

它只交叉引用**代码**、已提交的 `GLOSSARY.md` 和 ADR，别的都不看。它不搜索你的 Issue 跟踪器。如果你们团队几个月前在某个已关闭的 Issue 里争论并敲定了一个命名冲突，本技能会把它当作新问题再次提出。已有[一个开放请求](https://github.com/mattpocock/skills/issues/717)要修复这一点。在那之前，变通办法是把指令写进你自己的 `docs/agents/domain.md`，这些技能已经会读取它。

## 常见问题

**我的 `GLOSSARY.md` 有 500 行。1,000 行。3,000 行。怎么办？**
大小是症状。原因是文件吸收了本不属于术语表的实现细节和决策。修复办法是直接下指令：`/grill-with-docs make my GLOSSARY.md more concise and remove any implementation details from it`。对一个臃肿的文件跑一遍，大部分内容会消失。只有当文件精简后仍覆盖两个读者不愿同时把握的领域时，才用 `GLOSSARY-MAP.md` 拆分它。拆分臃肿文件只会得到几个臃肿文件。本技能在这方面的指引还不够强，无法从一开始就阻止增长，跟踪该问题的 Issue 仍开放。

**我需要 `GLOSSARY.md` 还是 `GLOSSARY-MAP.md`？**
从单个 `GLOSSARY.md` 开始。数[限界上下文](https://martinfowler.com/bliki/BoundedContext.html)，而不是包：一个有二十个包的 monorepo 可以共享一种语言。当同一个词在仓库的两个部分含义不同、且两种含义都正确时，才改用 `GLOSSARY-MAP.md`。要拆分，运行 `/domain-modeling split GLOSSARY.md by bounded context`。每个上下文得到自己的 `GLOSSARY.md`，仓库根目录的映射链接到它们。

**为什么是 `GLOSSARY.md` 而不是 `CONTEXT.md`？**
1.3.0 之前它叫 `CONTEXT.md`（以及 `CONTEXT-MAP.md`）。这个文件只是术语表，仅此而已，所以 `GLOSSARY.md` 如实说明了这一点，而且正如一位读者所说，"有了 AI agent，一切都是[上下文](https://www.aihero.dev/ai-coding-dictionary/context)"。如果你的仓库仍有 `CONTEXT.md`，重新运行 `/setup-matt-pocock-skills`：它会提议 `git mv` 该文件并更新 `docs/agents/domain.md`。整套技能都查找 `GLOSSARY.md`，保留旧名意味着要逐个打补丁。

**`/ubiquitous-language` 去哪了？**
它被移除了，不是弃用。它的职责并入了 `domain-modeling`，后者持续维护整个模型，而不是从一次对话里倒出一份术语表。词汇约束现在更重要，而非更不重要。它运行在盘问、分诊和映射之下，而不是作为你需要记住的单独环节。

**如何为一个没有术语表的代码库获得术语表？**
明确要求它，而不是等它慢慢积累。`/grill-with-docs help me scaffold my existing repo with a GLOSSARY.md` 是文档给出的路径。预期会有一场漫长的盘问。一位用户报告在文件成形前被问了 50 多个问题。在遗留仓库上，顺带使用会让术语表积累得太慢。

**我能保留领域模型但用自己的 ADR 格式吗？**
目前不能干净地做到。术语表部分和 ADR 部分打包在同一个技能里，所以有既定 ADR 惯例（不同模板、不同位置、不同命名）的团队会得到与其内部风格冲突的指令。当前选项是在本地复制技能并修改，或在仓库自己的 agent 文档中覆盖 ADR 惯例。把两者拆开是[一个开放请求](https://github.com/mattpocock/skills/issues/557)。

**术语表真的值得吗？它只是又一个要审查的产物，而且会过时。**
有时不值得。DDD 越接近实现就越没用。收益在上游，在命名和概念对齐，而不在聚合和分层仪式。同义词控制在命名边界上重要：模块名、表名、状态枚举、Issue 标题、CLI 命令。在普通行文中则远没那么重要。还有一种反对意见：领域术语压缩的是*已经共享这些术语的人之间*的沟通，而 agent 对平实英文描述的反应是一样的。按这种解读，术语表的价值在于让你和审查者与 agent 正在做的事保持对齐，而不是让 agent 更好。一天的构建，跳过它。而且一份未经审查、由 agent 编写的术语表比没有更糟：它充满自信的断言，后续会话会当作事实。

**它能替我把含糊的提示变成领域语言吗？**
不能，也没有计划做这样的技能。你自己都不理解的领域语言写下来毫无意义。本技能在你已有理解之后强制精确；它不会发明你没有的词汇。相关的陷阱是不做建模就使用领域词汇。正确的名词套在错误的概念上，产出的内容读起来正确，实际并不正确。

## 生效标志

- 它在你话说到一半时打断你，问你说的是两者中的哪一个，而不是挑一个继续。
- `GLOSSARY.md` 在对话**进行中**变化，而不是最后集中爆发。
- 它拒绝为你明天就能撤销的事写 ADR，并说明三项检验中哪项没过。
- 新条目用一两句话定义某物**是**什么，并在 `_Avoid_` 下列出你放弃的词。
- 当你的代码和你的句子不一致时，它把你的代码引回来给你看。
- `GLOSSARY.md` 变短的频率和变长一样高。

## 适用位置

`domain-modeling` 是一个**由模型调用的参考**，更多时候运行在其他技能*之下*，而非独立运行。[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 通过盘问会话驱动它，[wayfinder](https://aihero.dev/skills-wayfinder) 在绘制地图时加载它，[triage](https://aihero.dev/skills-triage) 用它让 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 保持项目自己的措辞，[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 在决策敲定时调用它。它最亲近的兄弟是 [codebase-design](https://aihero.dev/skills-codebase-design)。两者合起来是其他一切之下的词汇层，这个管*领域*，那个管模块的*形状*。它也可以直接调用，当你想要这套纪律却不想走通常加载它的那个技能的步骤时。不确定哪个技能合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。