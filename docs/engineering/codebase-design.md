## 功能说明

`codebase-design` 固定你设计模块时使用的词汇：**module**、**interface**、**depth**、**seam**、**adapter**、**leverage**、**locality**。它精确定义每个词，禁用含义模糊的替代词（"component"、"service"、"API"、"boundary"），并说明由此推出的几条原则。

它是参考手册，不是流程。它不跑循环、不产出构建产物、也不会停下来问你问题。其他所有涉及设计的技能都使用它的词汇。单独使用时，它只给你词汇，然后就停住。调用前请知悉这一点。如果你把一个 [session](https://www.aihero.dev/ai-coding-dictionary/session) 指向一个没有流程、没有停止规则的技能并说"开始"，智能体会自己编一套流程。下面的问题展示了这种情况。

## 何时使用

输入 `/codebase-design`，或在设计任务匹配时由智能体自动调用。

当你已经知道要重构哪段代码、需要思考它的形态时使用：seam 放在哪里、interface 能小到什么程度、某次提取是否能为调用方消除复杂度。也可以用它来裁定关于某个设计词含义的争论。

有几个技能与它相近。按你面对的问题选择：

| 问题 | 技能 |
|---|---|
| 单个模块的形态：它的 interface、seam、depth | `codebase-design` |
| *领域词汇*："account" 有三种含义，两个人对"cancellation"的理解不同 | [domain-modeling](https://aihero.dev/skills-domain-modeling) |
| 你还不知道要重构*哪个*模块 | [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture)（找出候选模块的调研技能） |
| 你想让设计被质疑，而不只是被命名 | [grilling](https://aihero.dev/skills-grilling) |
| 有具体行为要构建，且希望测试能经受重构 | [tdd](https://aihero.dev/skills-tdd) |

## 词汇表

词汇表就是该技能本身。技能通过与其他词的对照来定义每个术语，并为每个术语给出它所替代的词。

| 术语 | 含义 | 不要用 |
|---|---|---|
| **Module** | 任何有 interface 和 implementation 的东西。刻意与规模无关：一个函数、一个类、一个包、一个跨层切片。 | unit、component、service |
| **Interface** | 调用方正确使用它必须知道的一切：类型签名，加上不变量、顺序约束、错误模式、必需配置、性能特征。 | API、signature |
| **Depth** | interface 上的 leverage：调用方或测试每学习一单位 interface，能触发多少行为。**Deep**：小 interface 背后有大量行为。**Shallow**：interface 几乎和 implementation 一样复杂。 | 无 |
| **Seam** | Michael Feathers 的术语：一个可以在不修改该处代码的情况下改变行为的位置。它是 interface 的*位置*，放在哪里是独立决策，与它背后放什么无关。 | boundary |
| **Adapter** | 在 seam 上满足某个 interface 的具体事物。它命名的是角色，不是某类东西：内存 fake 和 Postgres 仓库都是 adapter。 | 无 |
| **Leverage** | 调用方从 depth 中获得的东西：每学习一单位 interface 获得更多能力。 | 无 |
| **Locality** | 维护者从 depth 中获得的东西：变更、bug 和验证都留在一处，一次修复覆盖所有调用方。 | 无 |

该技能*不*把 depth 定义为实现行数与 interface 行数之比（那是 Ousterhout 自己的定义）。该指标会奖励往实现里灌水，所以技能改用 depth-as-leverage。

## 四条原则

- **Depth 是 interface 的属性，不是 implementation 的属性。** 一个 deep module 内部可以由小的可替换部件构成。调用方只是看不到它们。模块可以有供自身测试使用的内部 seam，以及 interface 上的一个外部 seam。
- **删除测试。** 想象删除该模块。如果复杂度消失了，说明它只是个透传。如果复杂度在 N 个调用方处重新出现，说明它隐藏了真实复杂度。
- **Interface 就是测试面。** 调用方和测试跨越同一个 seam。如果你想测试 interface *之外*的东西，说明模块形态不对。
- **一个 adapter 意味着假想的 seam。两个 adapter 意味着真实的 seam。** 在有东西跨 seam 变化之前，不要切 seam。单 adapter 的 seam 只是间接层。

两个辅助文件讲得更深，技能按需读取，而不是一开始就读。[DEEPENING.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DEEPENING.md) 把候选模块的依赖分为四类（进程内、本地可替换、远程但自有、真正外部），因为类别决定了如何跨 seam 测试加深后的模块。[DESIGN-IT-TWICE.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DESIGN-IT-TWICE.md) 启动并行 [sub-agents](https://www.aihero.dev/ai-coding-dictionary/subagent)，为同一模块产出三个或更多截然不同的 interface，然后按 depth、locality 和 seam 位置进行比较。

## 常见问题

**在 TypeScript 中，我究竟如何构建一个 deep module？**

这是关于该技能最常被问的问题，而技能并不回答它。它定义 deep module *是什么*；对如何阻止杂散 import 越过 interface 只字未提。[Issue #458](https://github.com/mattpocock/skills/issues/458) 说得很直白："假设我们对 interface 满意，它隐藏了细节，等等。但我们如何强制执行？我认为没有 lint 或明确的护栏，人类和 LLM 都会随着时间把它弄乱。"该讨论串给出的答案有三个选项：用类或 IIFE 包裹，并接受类变得巨大；在 monorepo 中做成包，并接受 monorepo 工具链；或用 [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) 之类的 linter 禁止绕过 interface 的 import。在这些机制中，Effect 最好，dependency-cruiser 次之。仓库的 `in-progress/` 目录里有一个 `setup-ts-deep-modules` 技能，确立了 `src/packages/<name>/index.ts` 约定，但它是 beta 通道技能，没有文档页，也不附带 lint 规则。

**我把一个 session 指向它，它烧了 100k [tokens](https://www.aihero.dev/ai-coding-dictionary/token) 重构我从未要求的东西。**

这是已知问题，记录为 [issue #449](https://github.com/mattpocock/skills/issues/449)。该技能由模型调用，自称是词汇表，但其中没有任何东西硬性阻止智能体把它当作可运行流程。当被告知"在 /codebase-design 中继续并推进未决决策"时，智能体挑了技能中最接近流程的部分：`DESIGN-IT-TWICE.md` 中的并行 sub-agents。它重新探索了上一个 session 已经梳理过的代码，工作了很长时间才提问。该技能没有 driver 技能的任何护栏（检查点、一次一个问题、不自动推进），因为它是参考手册。变通方法是调用 driver 技能（`/grill-with-docs`、`/improve-codebase-architecture` 或 `/tdd`），把 `codebase-design` 当作其词汇表。该 issue 仍开放。

**`design-an-interface` 去哪了？有 `/interface-design` 技能吗？**

该技能取代了 `design-an-interface` 并接管了其内容。没有缺失。它的"design it twice"技术（并行 sub-agents 生成截然不同的设计，源自 Ousterhout）作为 `DESIGN-IT-TWICE.md` 在此发布。另外，多人要求为 deep-module/thin-interface 理念提供专门的 `/interface-design` 技能；该技能已涵盖这一理念，没有计划单独设技能。如果你在找这两个名字中的任何一个，就是本页。

**这不就是文件结构约定吗，比如文件夹、barrel 文件、feature slices？**

不是。人们多次反驳这一点，技能没有改变。[Issue #95](https://github.com/mattpocock/skills/issues/95) 提议把形式化的分形树文件结构作为 deep modules 的具体实现；回复是两者相互独立："deep modules 关乎 interface 的设计以及通过严格 interface 访问，与文件系统长什么样无关。用这种方法完全可能得到 shallow modules。"#458 中也出现了同样的话："我认为你可能把模块概念与文件系统绑得太紧了。文件系统当然可以是模块形态的有用提示，但构建 deep modules 不必使用文件系统。"词汇表刻意把 **module** 定义为与规模无关。

**`tdd` 真的使用这套词汇吗？**

现在用了，但很长一段时间没有。v1.0 从 `tdd` 中移除了内联的 deep-module 注释，改用这个共享技能，但没人添加指针来替代，所以 `tdd` 自己定义了"seam"，没有引用任何东西。现在指针已在 `tdd` 中，当未决问题是 interface 的形态而非测试时，智能体会跟随它。`tdd` 仍拥有"seam"作为你*测试*的边界；该技能拥有其背后的模块形态。

**design-it-twice 模式在 Claude Code 之外能用吗？**

不能干净地用。`DESIGN-IT-TWICE.md` 说"使用 Agent 工具并行启动 3+ 个 sub-agents"，而"Agent"是 Claude Code [tool](https://www.aihero.dev/ai-coding-dictionary/tool) 的名字。仓库为其他 [harnesses](https://www.aihero.dev/ai-coding-dictionary/harness)（包括 Codex）提供元数据，它们可能没有叫这个名字的工具。所以并行设计阶段的可移植性不如技能元数据暗示的那样好。[Issue #564](https://github.com/mattpocock/skills/issues/564) 跟踪此事，仍开放。

**我可以往词汇表里加自己的概念吗，比如 connascence、module secrets、[progressive disclosure](https://www.aihero.dev/ai-coding-dictionary/progressive-disclosure)？**

有人提过这些。[Issue #180](https://github.com/mattpocock/skills/issues/180) 把 Parnas 的 module secrets 和 Page-Jones 的 connascence 加为命名层，描述*什么*在跨 seam 泄漏，附有可用的 diff；[issue #303](https://github.com/mattpocock/skills/issues/303) 提议在 implementation 内部做 progressive disclosure，使公开 interface 上很深的模块内部也有结构。两者都开放且未合并。已发布的词汇表刻意很小，技能本身给出了理由：一致的语言才是重点，没人一致使用的术语比没有术语更糟。

## 生效标志

- 设计对话不再产出"component"、"service"和"boundary"，开始产出"module"、"interface"和"seam"。
- 有人能指着某个提议的提取，毫不犹豫地说它是否通过删除测试。
- 提议的 seam 附带了第二个 adapter 的名字，而不只是第一个。
- interface 的讨论涵盖不变量、顺序和错误模式，而不只是类型签名。
- 调用它不会启动 session。如果智能体仅凭 `/codebase-design` 就开始读文件并提议重构，说明它把参考手册误当成了 driver。

## 定位

`codebase-design` 是**随时可用的独立技能**，是工程技能之下的词汇层，而非任何链条中的一步。它最近的邻居是 [domain-modeling](https://aihero.dev/skills-domain-modeling)，那是*问题领域*词汇的平行参考，而非模块形态。两者通常需要一起用，因为给 deep module 起好名字两者都需要。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 是另一个：它调研代码库找出可加深的候选模块，并用本词汇表写出每一个，所以它找到模块，你用本技能的词汇设计它。不确定哪个技能或流程合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。