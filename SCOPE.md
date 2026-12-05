# 范围

本仓库是我日常使用的一组技能。它是精选维护的：欢迎提出想法，但每个想法都要按下面的标准来评判。Issue 用于跟踪技能的变更。提问和讨论请前往 [GitHub Discussions](https://github.com/mattpocock/skills/discussions)。

## 标准

一个想法或反馈类 Issue 只有在**同时**满足以下两部分时才保持开启：

1. **有实际观察到的失败。** 它描述了真实会话中出错的事情：你运行了什么、技能做了什么、你期望什么。假设性的改进（"如果……会更好"）不满足这一部分。
2. **符合理念。** 它不匹配 [`.out-of-scope/`](./.out-of-scope/) 中的任何内容或过去的拒绝记录，且不是配置选项、特定 harness 的分支，或为迎合某个人工作流的微调。这些应放在你自己的 `CLAUDE.md` / `AGENTS.md` 中，或放在 Fork 里（skills.sh 会给你一份可编辑的副本）。

规模无关紧要：一个词的修正和一次重写面对同样的标准。表情回应和 +1 评论不计入。

## 按分类

- **`engineering/`、`productivity/`、`in-progress/`**：适用上述标准。
- **`misc/`**：已冻结、不再维护。所有 Issue 都会被关闭。参见 [`frozen-misc-skills.md`](./.out-of-scope/frozen-misc-skills.md)。
- **新技能**：提案和贡献一律关闭。如果某行为可由现有技能组合实现，就不会新增技能。参见 [`new-skills.md`](./.out-of-scope/new-skills.md)。

## 已有定论

[`.out-of-scope/`](./.out-of-scope/) 中的每个文件记录了一个被拒绝的概念及原因。提交前请先阅读：

- [`frozen-misc-skills.md`](./.out-of-scope/frozen-misc-skills.md)
- [`harness-name-collisions.md`](./.out-of-scope/harness-name-collisions.md)
- [`mainstream-issue-trackers-only.md`](./.out-of-scope/mainstream-issue-trackers-only.md)
- [`native-question-tool.md`](./.out-of-scope/native-question-tool.md)
- [`new-skills.md`](./.out-of-scope/new-skills.md)
- [`question-limits.md`](./.out-of-scope/question-limits.md)
- [`setup-skill-verify-mode.md`](./.out-of-scope/setup-skill-verify-mode.md)
- [`subagent-recursion.md`](./.out-of-scope/subagent-recursion.md)

## 不明确的 Issue

无法按标准评判的 Issue 会得到一轮提问和 `needs-info` 标签。若报告者 14 天内未回复，则关闭。拒绝的 Issue 以"not planned"关闭。