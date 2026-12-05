## 功能说明

`ask-matt` 是本仓库中各项技能的**路由器**。你描述自己所处的情况（一个无法启动的想法、一堆涌入的 Bug 报告、一个运行过久的[会话](https://www.aihero.dev/ai-coding-dictionary/session)），它就会指出适合的技能或技能序列，以及该序列中需要人工决策的位置。

它只推荐，然后停下。它不会追问、不会编写[规格说明](https://www.aihero.dev/ai-coding-dictionary/spec)、不会打开文件，也不会触发它刚指出的技能；你得到的是接下来要输入的内容，由你自己输入。它还是本仓库技能的手工维护地图，而非对你已安装内容的扫描，因此不会把你路由到你自己的技能或其他作者的技能上。

## 何时使用

输入 `/ask-matt` 来调用；智能体不会自行使用它。

| 你的情况 | 路由器返回的内容 |
| --- | --- |
| 有一个想法，但不知道从何开始 | 主流程的起点，以及构建规模是否小到可以跳过规格说明 |
| 来自他人的 Bug 和需求 | [triage](https://aihero.dev/skills-triage) 入口，以及为什么你自己生成的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)不属于该入口 |
| 两个看起来可以互换的技能 | 它们之间的分界线，通常是一个具体的测试，而非口味问题。[grill-me](https://aihero.dev/skills-grill-me) 还是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 取决于你是否在某个工作目录中；[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 还是 [wayfinder](https://aihero.dev/skills-wayfinder) 取决于工作量是否适合一个会话 |
| 一个长会话，以及关于[上下文](https://www.aihero.dev/ai-coding-dictionary/context)的决策 | 阶段边界处五个选项的有序决策树 |
| 你已经选好的技能 | 没有有用的信息。直接调用该技能。 |

## 前提条件

路由器只指出技能，不安装它们。它指向的每个技能都必须已安装，推荐才可执行；而且它只认识本仓库中已晋升的技能。

依赖跟踪器的路由（triage、`to-spec`、`to-tickets`、`implement`）假定 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 已在仓库中配置好 Issue 跟踪器。即使尚未配置，路由器也会推荐它们。

## 流程，而非技能

该技能的核心词是**流程**，即*穿过*各项技能的一条路径，而非单个技能。当你描述自己的情况时，路由器会把你定位到某个流程的某一步。这与"这是匹配你关键词的技能"是不同的回答。共有五类路由，技能本身有完整描述：

- **主流程**，从想法到交付。追问、规格说明、工单、实现（一次一个工单，或用 [implement-spec](https://aihero.dev/skills-implement-spec) 并行处理整个任务图）、审查，然后是 [retro](https://aihero.dev/skills-retro)，它把构建中学到的东西反馈回智能体的环境。它有两个分支。一个是原型绕行，用于某个问题需要可运行代码才能解决时。另一个是规格说明与工单的拆分，只有当构建跨越多个会话时才值得付出这个成本。
- **入口**，用于会产生工作、然后汇入主流程的情况：涌入的 Bug 报告、某处损坏，或一项过于模糊、过于庞大而无法在一个会话中完成的工作。
- **代码库健康**，属于维护而非功能开发。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 会扫描代码以寻找深化机会，每找到一个，就作为一个想法重新进入主流程。
- **独立技能**，不属于任何流程，单独使用：原型、问卷、研究运行。
- **底层的词汇层**，当问题出在词语而非流程时，其他技能会引入的两份参考。

## 阶段边界

该技能的另一个核心概念是**阶段边界**。一个阶段是会话内的一块工作（[追问](https://www.aihero.dev/ai-coding-dictionary/grilling)、实现、QA），两个阶段之间的边界是"我该怎么处理这份上下文？"这个问题唯一该出现的地方。阶段中途没有什么可决定的：继续，或把剩下的工作拆给[子智能体](https://www.aihero.dev/ai-coding-dictionary/subagent)。

| 选项 | 何时采用 |
| --- | --- |
| **继续** | 下一阶段需要原样保留这一阶段，或你还有[智能区](https://www.aihero.dev/ai-coding-dictionary/smart-zone)剩余。这是唯一能让会话保持为[一手来源](https://www.aihero.dev/ai-coding-dictionary/primary-source)的做法，所以先排除它 |
| **`/clear`** | 你身后的一切都可丢弃。最便宜的选项，而且如果你判断错了就无法撤销 |
| **[handoff](https://aihero.dev/skills-handoff)** | 有东西必须传递：新的[运行环境](https://www.aihero.dev/ai-coding-dictionary/harness)、新目录、同事、阶段中途分出的支线任务 |
| **子智能体** | 任务范围足够窄，可以在你[离开键盘](https://www.aihero.dev/ai-coding-dictionary/afk)时运行 |
| **`/compact`** | 以上都不适用。这是默认选项，决策树通常到此结束 |

人们常常把其中两个搞错，所以路由器给出的是顺序，而不只是列表。`/handoff` 看起来是在上下文窗口之间移动的通用方式，但并非如此。它给你的只是可移植性。`/compact` 是决策树中的最后一个选项，而非第一个，因为它上面的四个选项每一个都更便宜或更精确。

## 常见问题

**难道就没有一个按正确顺序排列的技能列表吗？**

人们不断在 README 中要求一个。这个技能就是那个列表。静态表格会写成 `wayfinder → to-spec → to-tickets → implement → code-review → retro`，但对大多数情况来说是错的。重要的部分是分支：有没有代码库、构建是否跨会话、靠讨论能否解决这个问题。代价是路由器靠手工维护，因此会落后于仓库。`/grilling` 早在路由器指出它之前就已发布。

**它告诉我一半的技能没安装。**

这是一个已知 Bug，尚未修复。路由器引导你使用的大多数技能都设置了 `disable-model-invocation: true`，这意味着运行环境会把它们排除在注入智能体上下文的技能列表之外。智能体把该列表当作完整列表，于是报告它们缺失。在一次报告的会话中，它宣称整个规格说明与工单流程都不存在，并改道到裸的 `/grilling` 和 `/tdd`。该插件的 27 个技能中有 16 个带有此标志，所以这是常见情况而非边缘情况。它们其实已安装。照常输入斜杠命令，或查看 `.claude-plugin/plugin.json`，它才是判断哪些技能存在的权威。

**它描述了某个技能的行为，但该技能并不那样做。**

这也是一个真实的 Bug，同样未修复。路由器根据自己对每个技能的一行摘要来回答，而非根据技能本身。一份详细报告在一次会话中追踪到三个实例，其中包括仅凭"把讨论串变成规格说明"这一摘要就建议跳过 [to-spec](https://aihero.dev/skills-to-spec)。路由器从未打开 `to-spec/SKILL.md`。每次它都只在用户反驳后才核实，从不主动核实。在那里跳过 `to-spec` 代价是一次真实的接缝检查，产出的工单也低估了工作量。当路由器陈述关于另一个技能、而你将据此行动的内容时，先让它打开那个 `SKILL.md`。对于地图完全未覆盖的问题同样如此，例如是否使用[计划模式](https://www.aihero.dev/ai-coding-dictionary/agent-mode)：那个答案是[模型](https://www.aihero.dev/ai-coding-dictionary/model)的推断，而非此处写下的内容。

**为什么它是散文而不是编号清单？**

这个抱怨有道理。一个未关闭的 Issue 认为，大多数路由是确定性的，而叙述式写法让人难以扫读。没有什么阻止你要求压缩形式："只给我序列"就会给你序列。散文承载的是条件部分：分支、预期需要人工决策的地方，以及步骤之间在哪里 clear 或 compact。扁平清单恰恰丢掉了这些。

**它能路由到我自己的技能或其他作者的技能上吗？**

不能。已有三个独立提案要求路由器读取你本地的 `skills/` 目录，并从已安装的任何技能中推荐。`ask-matt` 不是那样。它是一个手工维护的单一技能集地图，对你编写的或从别处安装的技能一无所知。

**它让我编辑某个 SKILL.md。**

这个建议往往正确，但编辑很少持久。有人问它如何让 [implement](https://aihero.dev/skills-implement) 关闭工单，被告知在技能中添加一行，随即就看到了问题。`npx skills update` 会覆盖该文件，而插件安装是只读的。把长期行为放进你自己的 `CLAUDE.md` 或 `AGENTS.md`，或在调用时说明。你在提示词中做的更改能在更新后保留。人们就是这样把流程指向 Linear 而非 GitHub，或询问哪些打开的工单可以并行运行。

**它指出了我没有的技能，或漏掉了我有的技能。**

先查变更日志看是否重命名，再假定它已消失。`writing-great-skills` 变成了 [writing-for-agents](https://aihero.dev/skills-writing-for-agents)，没有别名；`to-prd` 变成了 [to-spec](https://aihero.dev/skills-to-spec)；`pathfinder` 变成了 [wayfinder](https://aihero.dev/skills-wayfinder)。有四个技能被直接退役，并入吸收它们的技能：`ubiquitous-language`、`design-an-interface`、`qa` 和 `request-refactor-plan`。如果它漏掉了你有的某个技能，那是路由器自身的滞后，如上所述。

## 工作正常的标志

- 它以指出要输入什么内容结束并就此停下，而不是自己开始工作。
- 它返回的路由提到在哪里 clear 或 compact 上下文、在哪里预期你进行审查，而不只是一串技能名。
- 当两个技能接近时，它说明选哪个，以及另一个为什么不适合你。
- 它对另一个技能行为的任何断言，都在轨迹中体现为它读取了该技能的 `SKILL.md`。
- 你能在它返回的内容中认出自己的情况，而非最接近的通用场景。

## 它的位置

`ask-matt` 是一个**独立路由器**，位于整个技能集之上。它从不是链条中的一步。它指向每一条链，其他文档页面也链接回它，这样它们都不必重绘这张图。从这里你最常落到 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)（主流程的起点），或 [triage](https://aihero.dev/skills-triage)（针对别人交来的工作而非你启动的工作的入口）。

相对于它所描述的技能，它是一个[二手来源](https://www.aihero.dev/ai-coding-dictionary/secondary-source)。当路由器与某个 `SKILL.md` 不一致时，以 `SKILL.md` 为准。