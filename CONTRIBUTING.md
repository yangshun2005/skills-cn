# 贡献指南

每个 Issue 都按 [`SCOPE.md`](./SCOPE.md) 中的标准评判。请先阅读它。

## 各类请求的去向

| 你有 | 前往 |
| --- | --- |
| 某个技能中的 Bug | [Bug Issue](https://github.com/mattpocock/skills/issues/new?template=bug.yml) |
| 对现有技能的改动 | [想法或反馈 Issue](https://github.com/mattpocock/skills/issues/new?template=idea.yml) |
| 一个问题，或"我该怎么做……？" | [Discussions: Q&A](https://github.com/mattpocock/skills/discussions/categories/q-a) |
| 新技能的想法，或想捐赠技能 | [Discussions: Ideas](https://github.com/mattpocock/skills/discussions/categories/ideas) |
| 对其他 harness 或 Issue 跟踪器的支持 | 阅读 [`.out-of-scope/`](./.out-of-scope) 后，前往 [Discussions: Ideas](https://github.com/mattpocock/skills/discussions/categories/ideas) |

Pull Request 仅对协作者开放，因此请在 Issue 中描述修复方案。

## 用 AI 撰写的 Issue

欢迎 Agent 协助，但 Issue 由你发布，因此由你负责：

- **一个 Issue 只讲一个问题。** 一次会话中的多项发现就是多个 Issue，或者一个都不提。
- **简短。** 一屏放不下就删减。
- **先复现。** 展示问题的步骤要放在任何分析之前。
- **不要粘贴规格文档。** 不要贴完整提案、计划或重写的 `SKILL.md` 文件。描述问题即可；修复方案由我们设计。
- **不要提你项目的 Issue。** 如果你的 Agent 把你项目的规格或工单提交到这里，说明它找错了仓库。请在你的项目中运行 `/setup-matt-pocock-skills`。