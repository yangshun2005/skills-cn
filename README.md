> **[中文化] skills**
>
> 此项目是 [mattpocock/skills](https://github.com/mattpocock/skills) 的中文翻译版本。
> - 原项目 Stars: 340073
> - 主语言: Shell
> - 许可证: MIT
> - 翻译日期: 2026-12-05
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

这是 Matt Pocock 维护的一套「agent skills」（智能体技能）集合，用于配合 Claude Code、Codex、GitHub Copilot、Gemini CLI 等编码智能体做真实的工程开发，而不是「vibe coding」。它针对三类常见失败模式：智能体没理解你的意图、输出过于啰嗦、代码跑不通。作者的设计取向是让每个技能保持小而可组合、可自行修改，而不是像 GSD、BMAD、Spec-Kit 那样接管整个流程。

### 快速上手（最短路径）

1. 选择一种安装方式（**每个 agent 只选一种**，两种都装会导致每个技能出现两次）。以 Claude Code 为例：
   ```bash
   claude plugin install mattpocock-skills@claude-plugins-official
   ```
   其他 agent 的命令原文分别给出：Codex 用 `codex plugin marketplace add mattpocock/skills` 加 `codex plugin add mattpocock-skills@mattpocock`；GitHub Copilot 用 `copilot plugin marketplace add mattpocock/skills` 加 `copilot plugin install mattpocock-skills@mattpocock`；Gemini CLI 用 `gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering` 和 `--path skills/productivity` 两条；其他 agent 用 `npx skills@latest add mattpocock/skills -a <agent>`。
2. 若使用 GitHub Copilot，还需一次性在 `~/.copilot/settings.json` 中加入原文给出的 `extraKnownMarketplaces` 配置；VS Code 中则运行 **Chat: Install Plugin From Source** 并输入 `https://github.com/mattpocock/skills`。
3. 在 agent 中运行 `/setup-matt-pocock-skills`，每个仓库运行一次。它会询问：用哪个 issue tracker（GitHub、GitLab、本地文件或你描述的其他方式）、triage 工单时打什么标签、生成的文档保存到哪里。
4. 完成后即可开始使用，例如原文提到的 `/grill-me`、`/grill-with-docs`、`/triage`。

### 环境要求

- **操作系统**：原文未说明。
- **硬件**：原文未说明。
- **依赖**：需要一个受支持的编码智能体（Claude Code、Codex、GitHub Copilot CLI/VS Code、Gemini CLI，或 cursor、opencode、devin、windsurf、amp、pi 等通过 `npx skills` 安装的 agent）。
- **版本要求**：原文未说明各 agent 的最低版本；仓库自身 `package.json` 声明 `packageManager` 为 `npm@10.9.4`，但这属于仓库开发侧信息，不是使用者的安装要求。
- **网络**：安装命令会从 GitHub 拉取仓库内容，国内网络环境可能需要配置代理或镜像加速。

### 常见坑与注意事项

- **不要同时装两种安装方式**：原文明确说「每个 agent 选一种，因为两个都装会让每个技能出现两次」。
- **更新机制因 agent 而异**：Claude Code 默认自动更新；Codex 启动时更新；Copilot 的 VS Code 方式每日更新；Gemini CLI 需重跑两条安装命令；`npx skills` 方式需运行 `npx skills@latest update`，并重跑 `add` 才能拿到新技能。
- **`npx skills` 安装时别漏选技能**：原文提示安装器询问要装哪些技能时，要包含 `setup-matt-pocock-skills`，否则第 2 步的初始化命令无法使用。
- **`/setup-matt-pocock-skills` 需按仓库运行**：原文说明是「每个仓库运行一次」，换仓库要重新配置 issue tracker、标签和文档路径。

---



---

<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 面向真正工程师的 Skills

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

我每天用来做真正工程（而非氛围编程）的 agent skills。

开发真正的应用很难。GSD、BMAD 和 Spec-Kit 这类方法试图通过接管流程来帮忙，但这样做也夺走了你的控制权，让流程中的 bug 难以解决。

这些 skills 设计得小巧、易于调整、可组合。它们适用于任何模型，基于数十年的工程经验。随意折腾，改成你自己的。玩得开心。

如果你想跟进这些 skills 的变更，以及我创建的新 skills，可以加入我的 newsletter，和约 60,000 名开发者一起：

[订阅 Newsletter](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒完成）

插件会自我更新。[skills.sh](https://skills.sh/mattpocock/skills) 会把可编辑文件复制到你的项目里，需要你手动更新。每个 agent 只选一种方式，因为两种都装会让每个 skill 出现两次。

### 1. 获取 skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自我更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自我更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，一次性添加到 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中运行 **Chat: Install Plugin From Source**，输入 `https://github.com/mattpocock/skills`。每天更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</details>

<details>
<summary><strong>其他任意 agent，或可编辑文件</strong>（手动更新）</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

当安装器询问要安装哪些 skills 时，包含 `setup-matt-pocock-skills`。更新时运行 `npx skills@latest update`，再运行 `add` 以获取新 skills。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的 agent 中，每个仓库运行一次。它会：

- 询问你要使用哪个 issue tracker（GitHub、GitLab、本地文件，或你描述的其他任何方式）
- 询问你在分诊工单时应用哪些标签（`/triage` 会用到标签）
- 询问你希望把我们创建的文档保存在哪里

### 3. 搞定——可以开始了。

## 为什么需要这些 Skills

我构建这些 skills，是为了修复我在 Claude Code、Codex 和其他编码 agent 上看到的常见失败模式。

### #1：Agent 没做我想要的

> "没人确切知道自己想要什么"
>
> David Thomas & Andrew Hunt，[《程序员修炼之道》](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**。软件开发中最常见的失败模式是错位。你以为开发者知道你想要什么，然后看到他们做出来的东西——才发现它完全没理解你。

在 AI 时代也一样。你和 agent 之间存在沟通鸿沟。解决办法是**拷问会话**——让 agent 就你要构建的东西向你提出详细问题。

**解决办法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md) - 用于非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) - 与 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 相同，但额外提供更多好处（见下文）

这些是我最受欢迎的 skills。它们帮你在开始前与 agent 对齐，深入思考你要做的改动。每次想改动时都用它们。

### #2：Agent 太啰嗦了

> 有了统一语言，开发者之间的对话和代码表达都源自同一个领域模型。
>
> Eric Evans，[《领域驱动设计》](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题**：项目开始时，开发者和他们为之构建软件的人（领域专家）通常说着不同的语言。

我对 agent 也有同样的感受。agent 通常被丢进一个项目，边做边猜术语。所以它们用 20 个词说 1 个词就能说清的事。

**解决办法**是共享语言。它是一份文档，帮 agent 解读项目中使用的术语。

<details>
<summary>
示例
</summary>

这里有一个示例[术语表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)（在那个固定提交中仍名为 `CONTEXT.md`，当时 skills 尚未重命名该约定），来自我的 `course-video-manager` 仓库。哪个更容易读？

- **之前**："当课程某个章节里的课时被'实体化'（即在文件系统中获得一个位置）时会有问题"
- **之后**："实体化级联有问题"

这种简洁性会在一个又一个会话中带来回报。

</details>

这已内置于 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)。它是一次拷问会话，但会帮你与 AI 建立共享语言，并把难以解释的决策记录到 ADR 中。

很难解释这有多强大。它可能是本仓库中最酷的技术。试试看。

> [!TIP]
> 共享语言除了减少啰嗦之外还有很多好处：
>
> - **变量、函数和文件命名一致**，都使用共享语言
> - 因此，**代码库对 agent 来说更易导航**
> - agent 也**在思考上花费更少的 token**，因为它能使用更简洁的语言

### #3：代码跑不起来

> "始终采取小而审慎的步骤。反馈速率就是你的速度上限。永远不要承担过大的任务。"
>
> David Thomas & Andrew Hunt，[《程序员修炼之道》](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3)

**问题**：假设你和 agent 已就构建什么达成一致。如果 agent _仍然_产出垃圾怎么办？

该看看你的反馈回路了。如果对产出的代码实际如何运行没有反馈，agent 就是在盲飞。

**解决办法**：你需要常规的一整套反馈回路：静态类型、浏览器访问和自动化测试。

对于自动化测试，红-绿-重构循环至关重要。agent 先写一个失败的测试，再修复测试。这给 agent 提供了一致的反馈水平，从而产出好得多的代码。

我构建了一个 **[`/tdd`](./skills/engineering/tdd/SKILL.md) skill**，可以插入任何项目。它鼓励红-绿-重构，并就什么是好测试、什么是坏测试给 agent 大量指导。

对于调试，我还构建了一个 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** skill，把最佳调试实践封装成有纪律的循环，逐阶段把关。

### #4：我们造了一团泥球

> "_每天_都投资于系统的设计。"
>
> Kent Beck，[《解析极限编程》](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "最好的模块是深的。它们允许通过简单接口访问大量功能。"
>
> John Ousterhout，[《软件设计哲学》](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题**：大多数用 agent 构建的应用复杂且难以修改。因为 agent 能大幅加速编码，它们也加速了软件熵增。代码库以前所未有的速度变得更复杂。

**解决办法**是一种全新的 AI 驱动开发方式：关心代码的设计。

这已内置于这些 skills 的每一层：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 在创建规格前会询问你涉及哪些模块

关键在于，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 会扫描代码库寻找深化机会，并把候选交给你。我建议每隔几天在你的代码库上运行一次。它是勘察，不是救援：在真正老旧的代码库上它会找到真实候选，但不会替你解开泥潭。

### 总结

软件工程基础比以往更重要。这些 skills 是我把这些基础浓缩为可重复实践的最大努力，帮你交付职业生涯中最好的应用。玩得开心。

## 参考

这些 skills 按一个维度划分：谁能调用它们。**用户调用**的 skills 只有你输入时才能触达（例如 `/grill-me`）；它们的职责是编排。**模型调用**的 skills 可以由你调用，_或_在任务合适时由 agent 自动触达；它们承载可复用的纪律。用户调用的 skill 可以调用模型调用的 skills，但绝不调用另一个用户调用的 skill。

### 工程

我每天用于代码工作的 skills。

**用户调用**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：询问哪个 skill 或流程适合你的情况。本仓库用户调用 skills 的路由器。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：拷问会话，同时构建项目的领域模型，打磨术语并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：让 issues 在分诊角色的状态机中流转。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库寻找深化机会，以可视化 HTML 报告呈现，然后对你选中的那个进行拷问。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为工程 skills 配置本仓库（issue tracker、分诊标签、领域文档布局）。使用其他工程 skills 前，每个仓库运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：把当前对话转成规格并发布到 issue tracker。不访谈，只综合你已讨论的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：把任何计划、规格或对话拆成一组 tracer-bullet 工单，每个工单声明其阻塞边，写成本地文件中的文本，或真实 tracker 上的原生阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：构建规格或一组工单描述的工作，在预先约定的接缝处驱动 `/tdd`，提交前以 `/code-review` 收尾。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一个集成分支上实现整个规格。把工单当作任务图处理，在就绪前沿上运行实现者子 agent 以获得最大并发，然后以 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：把一大块超过单个 agent 会话承载量的工作，规划为 issue tracker 上决策工单的共享地图，逐个解决，直到通往目的地的路径清晰。
- **[retro](./skills/engineering/retro/SKILL.md)**：会话后建议改进编码 agent 的环境（导航、自动化检查、编码标准、引导文件、工具），最严重的优先。

**模型调用**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一次性原型来回答设计问题，要么是单个可分享的 HTML 文件用于状态/逻辑问题，要么是几个截然不同的 UI 变体，可从同一路由