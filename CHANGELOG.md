# mattpocock-skills

## 1.3.2

### 补丁变更

- [#1194](https://github.com/mattpocock/skills/pull/1194) [`b645f47`](https://github.com/mattpocock/skills/commit/b645f47de3e17ed3bf60586c9bebb8092e0f79fd) 感谢 [@mattpocock](https://github.com/mattpocock)! - `ask-matt` 现在会在说明某个技能的作用或建议跳过某一步之前，先读取该技能的 `SKILL.md`，而不是依赖自己的一行摘要（[#614](https://github.com/mattpocock/skills/issues/614)）。

- [#1304](https://github.com/mattpocock/skills/pull/1304) [`5beb35b`](https://github.com/mattpocock/skills/commit/5beb35b040e3de97e54fa9e386d7e42d15c295c2) 感谢 [@mattpocock](https://github.com/mattpocock)! - `chief-of-staff` 现在将记忆保存在 LLM wiki 中（一个 `index.md` 加上每个主题一页，通过摄取、查询和 lint 维护），并作为历史记录写入：每条断言都标注日期，每条关于代码的断言都引用其成立时的提交。

- [#1208](https://github.com/mattpocock/skills/pull/1208) [`3da8c01`](https://github.com/mattpocock/skills/commit/3da8c01116264675eeefbd6e9d59c734de9095cc) 感谢 [@mattpocock](https://github.com/mattpocock)! - `code-review` 现在会在仓库中搜索标准文件，并始终将 `CODING_STANDARDS.md` / `CONTRIBUTING.md` 交给 Standards 子代理（[#1065](https://github.com/mattpocock/skills/issues/1065)），在前台运行两个子代理并使用它们返回的报告（[#1073](https://github.com/mattpocock/skills/issues/1073)），并通过提供的 tracker 文档解析 issue tracker，而不是硬编码路径（[#937](https://github.com/mattpocock/skills/issues/937)）。

- [#1209](https://github.com/mattpocock/skills/pull/1209) [`f3fc563`](https://github.com/mattpocock/skills/commit/f3fc5632f401156837ee3872f14fe33ccf1024ea) 感谢 [@mattpocock](https://github.com/mattpocock)! - `diagnosing-bugs` 第 5 阶段现在会让代理在信任红色结果之前，将强制变更与原始副本进行 `diff`，这样静默未改变任何内容的编辑就无法冒充失败的测试（[#955](https://github.com/mattpocock/skills/issues/955)）。

- [#1187](https://github.com/mattpocock/skills/pull/1187) [`e0efb6e`](https://github.com/mattpocock/skills/commit/e0efb6e7435ebb420d8a25d6816ed1ebaa2d23d2) 感谢 [@mattpocock](https://github.com/mattpocock)! - 修复了 GitHub tracker 模板的外部 PR 列表，该列表在 `authorAssociation` 上失败（[#468](https://github.com/mattpocock/skills/issues/468)，感谢 @lofi-coding）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/issue-tracker.md`。

- [#1169](https://github.com/mattpocock/skills/pull/1169) [`59db609`](https://github.com/mattpocock/skills/commit/59db609eb1e18aaf59b63284d0e52255aff0c63c) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 写入的 GitHub issue tracker 模板现在会告诉代理只将 issue 提交到用户自己的仓库，绝不提交到 `mattpocock/skills`，并在首次 `gh issue create` 之前检查目标仓库。在此仓库的克隆或 Fork 中工作的代理曾在此处提交它们的规格和工单（[#541](https://github.com/mattpocock/skills/issues/541) 至 [#550](https://github.com/mattpocock/skills/issues/550)）。

- [#1193](https://github.com/mattpocock/skills/pull/1193) [`95249b0`](https://github.com/mattpocock/skills/commit/95249b0b49782349740fd9b8c6ce32b4e59e497a) 感谢 [@mattpocock](https://github.com/mattpocock)! - `grilling` 对每个问题的措辞进行了调整，使"是"表示接受推荐答案，因此同意永远不会意味着回答"否"（[#706](https://github.com/mattpocock/skills/issues/706)）。

- [#1184](https://github.com/mattpocock/skills/pull/1184) [`4f4e943`](https://github.com/mattpocock/skills/commit/4f4e9433bbb7c4957ef33b1ea26686fb7c2a4cf4) 感谢 [@mattpocock](https://github.com/mattpocock)! - `handoff` 现在会指明操作系统临时目录的位置（`$TMPDIR`，否则 `/tmp`；Windows 上为 `%TEMP%`），这样代理就不再猜测（[#272](https://github.com/mattpocock/skills/issues/272)）。

- [#1189](https://github.com/mattpocock/skills/pull/1189) [`e48341a`](https://github.com/mattpocock/skills/commit/e48341a3d412cfeba4b9a79d3fd0331fc376ba82) 感谢 [@mattpocock](https://github.com/mattpocock)! - `implement` 现在会为 `tdd` 和 `code-review` 调用 Skill 工具，而不是使用裸 `/skill` 散文，与 [#878](https://github.com/mattpocock/skills/issues/878) 保持一致。

- [#1196](https://github.com/mattpocock/skills/pull/1196) [`6d6a5b9`](https://github.com/mattpocock/skills/commit/6d6a5b9072f47ee7ba1d972d8ce0ee98b7ed4394) 感谢 [@mattpocock](https://github.com/mattpocock)! - `implement` 会从 issue tracker 获取传入的工单引用，并在开始前说明其标题，当引用不明确时会询问（[#700](https://github.com/mattpocock/skills/issues/700)）。

- [#1228](https://github.com/mattpocock/skills/pull/1228) [`ed0de59`](https://github.com/mattpocock/skills/commit/ed0de59eb5de8c2730a650cc69f588ffa64c1040) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 现在会在写入无法访问的 GitHub/GitLab tracker 之前先配置 git 远程（[#1201](https://github.com/mattpocock/skills/issues/1201)），并提供将遗留的 `CONTEXT.md` / `CONTEXT-MAP.md` 通过 `git mv` 重命名为其 `GLOSSARY` 名称的选项（[#1176](https://github.com/mattpocock/skills/issues/1176)）。GitHub 模板在关闭前会先评论（[#873](https://github.com/mattpocock/skills/issues/873)），读取 PR 的正文及其评论（[#1138](https://github.com/mattpocock/skills/issues/1138)），使用原生 `gh` 标志将 **Blocking** 移入 Conventions（[#855](https://github.com/mattpocock/skills/issues/855)），并指明统计开放阻塞项的命令（[#1118](https://github.com/mattpocock/skills/issues/1118)）。GitLab 模板使用 `-O json` 列出 MR，并指明 frontier 查询的命令（[#1143](https://github.com/mattpocock/skills/issues/1143)）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/`。

- [#1197](https://github.com/mattpocock/skills/pull/1197) [`5b7cade`](https://github.com/mattpocock/skills/commit/5b7cade4d68947f34dae71326a0ce89f09e22c9c) 感谢 [@mattpocock](https://github.com/mattpocock)! - `setup-matt-pocock-skills` 现在会在 GitHub/GitLab 上创建缺失的分诊标签（[#616](https://github.com/mattpocock/skills/issues/616)），修复 GitLab 模板的 `glab` 命令（[#635](https://github.com/mattpocock/skills/issues/635)），使用 `--json` 读取 GitHub issue 以便标签和正文能够传递（[#733](https://github.com/mattpocock/skills/issues/733)），并在 `triage-labels.md` 中指明"Label in our tracker"列（[#801](https://github.com/mattpocock/skills/issues/801)）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/`。

- [#1341](https://github.com/mattpocock/skills/pull/1341) [`7739eae`](https://github.com/mattpocock/skills/commit/7739eaed7f8f3915437a8def198a6d0d7206dbc7) 感谢 [@mattpocock](https://github.com/mattpocock)! - 调度子代理的技能（`implement-spec`、`code-review`、`codebase-design`、`improve-codebase-architecture`、`wayfinder`、`research`、`grilling`、`chief-of-staff`）现在会说明每个子代理都应以全新的上下文窗口启动，而不是 Fork 当前对话——某些 harness（Codex）默认会 Fork，这会丢弃子代理存在的意义所在的干净上下文。

- [#1192](https://github.com/mattpocock/skills/pull/1192) [`3f59913`](https://github.com/mattpocock/skills/commit/3f599139104dfceabc7754eeb91319802f85e042) 感谢 [@mattpocock](https://github.com/mattpocock)! - `tdd` 现在会为每个提议的接缝提供一行说明，指出它能捕获什么、遗漏什么，因此在接缝之间做选择不再是猜测（[#607](https://github.com/mattpocock/skills/issues/607)）。

- [#1183](https://github.com/mattpocock/skills/pull/1183) [`ad5400b`](https://github.com/mattpocock/skills/commit/ad5400b930b297b0c0cb231ff1ffe42a7da666aa) 感谢 [@mattpocock](https://github.com/mattpocock)! - `teach` 的测验会变化正确答案所在的位置（[#611](https://github.com/mattpocock/skills/issues/611)）。

- [#1183](https://github.com/mattpocock/skills/pull/1183) [`ad5400b`](https://github.com/mattpocock/skills/commit/ad5400b930b297b0c0cb231ff1ffe42a7da666aa) 感谢 [@mattpocock](https://github.com/mattpocock)! - `teach` 将其工作区写入你运行它的目录，而不是技能文件夹（[#377](https://github.com/mattpocock/skills/issues/377)）。

- [#1188](https://github.com/mattpocock/skills/pull/1188) [`cffab50`](https://github.com/mattpocock/skills/commit/cffab50350e3d96688f63f890f4d7ca0e6007cfe) 感谢 [@mattpocock](https://github.com/mattpocock)! - `to-tickets` 使每个工单成为其来源 issue 的子 issue（GitHub tracker 模板现在提供了该命令），并在阻塞项为原生边时省略 `## Blocked by`。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/issue-tracker.md`。感谢 @richardwhatever（[#554](https://github.com/mattpocock/skills/issues/554)）和 @adamslowe（[#262](https://github.com/mattpocock/skills/issues/262)）。

- [#1181](https://github.com/mattpocock/skills/pull/1181) [`8295b8e`](https://github.com/mattpocock/skills/commit/8295b8e10d4cdb6cce772a56dda7b7c37075074d) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wayfinder` 不再将地图或工单标记为 `ready-for-agent`（[#518](https://github.com/mattpocock/skills/issues/518)），仅使用真实 issue id 写入交叉引用（[#507](https://github.com/mattpocock/skills/issues/507)），不从研究分支打开 PR（[#576](https://github.com/mattpocock/skills/issues/576)），并按每个工单标签所指的类型解析该工单（[#625](https://github.com/mattpocock/skills/issues/625)）。感谢 @jcwayne、@baob、@rynz 和 @sponge-b0b。

- [#1237](https://github.com/mattpocock/skills/pull/1237) [`49dd158`](https://github.com/mattpocock/skills/commit/49dd158d1076134a641b33efb035946536778336) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wizard` 模板修复：`_existing` 会解码双引号的 `.env` 值，因此按 Enter 保留当前值不再存储引号（[#1220](https://github.com/mattpocock/skills/issues/1220)）；阶段在 `run_wizard` 内运行，因此运行中编辑脚本不会杀死它（[#1142](https://github.com/mattpocock/skills/issues/1142)）；`_clear` 在 `tput clear` 失败时回退到 ANSI（[#1081](https://github.com/mattpocock/skills/issues/1081)）；`write_env` 也会设置 shell 变量（[#1041](https://github.com/mattpocock/skills/issues/1041)）；移除未使用的 `RED`（[#1003](https://github.com/mattpocock/skills/issues/1003)）。

- [#1198](https://github.com/mattpocock/skills/pull/1198) [`868c4cf`](https://github.com/mattpocock/skills/commit/868c4cf20cb7e08bc805c388ff1f305dbedd261a) 感谢 [@mattpocock](https://github.com/mattpocock)! - `wizard` 模板修复：`ask` 使用 Readline，因此方向键可以移动光标（[#741](https://github.com/mattpocock/skills/issues/741)）；`write_env` 对值使用单引号，因此空格、`#`、`$` 和引号在 `source` 和 dotenv 中得以保留（[#770](https://github.com/mattpocock/skills/issues/770)）；`open_url` 在没有浏览器打开器时打印自行打开的警告（[#774](https://github.com/mattpocock/skills/issues/774)）；`write_env` 通过符号链接的 `.env` 写入并保留现有文件的权限（[#811](https://github.com/mattpocock/skills/issues/811)）；`ask` 和 `ask_secret` 在 EOF 时失败而不是循环（[#852](https://github.com/mattpocock/skills/issues/852)）。

## 1.3.1

### 补丁变更

- [#1121](https://github.com/mattpocock/skills/pull/1121) [`c5b9869`](https://github.com/mattpocock/skills/commit/c5b98691982c4f0d3a5e40ab09566b3b84721e00) 感谢 [@mattpocock](https://github.com/mattpocock)! - `ask-matt` 不再