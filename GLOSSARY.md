# Matt Pocock Skills

Claude Code 加载的一组 agent 技能（斜杠命令与行为）。技能按桶组织，由 `/setup-matt-pocock-skills` 生成的按仓库配置消费。

## 语言

**Issue 跟踪器**：
托管仓库 Issue 的工具：GitHub Issues、Linear、本地 `.scratch/` markdown 约定等。`to-tickets`、`to-spec`、`triage` 等技能从中读写。
_避免使用_：backlog manager、backlog backend、issue host

**Issue**：
**Issue 跟踪器**中单个被跟踪的工作单元：一个 bug、任务、规格，或 `to-tickets` 产出的切片。
_避免使用_：ticket（仅在引用称其为 ticket 的外部系统时使用，或用于**决策 ticket**，见下文）

**决策 ticket**：
一个 `wayfinder` 单元：`wayfinder:map` 的子 **Issue**，承载一个*问题*，其解决结果是决策，而非待执行的构建切片。**决策**这一限定词使其区别于实现 ticket；`wayfinder` 引入该术语后，后续使用"ticket"。

**Triage 角色**：
triage 期间应用于 **Issue** 的规范状态机标签（如 `needs-triage`、`ready-for-afk`）。每个角色通过 `docs/agents/triage-labels.md` 映射到 **Issue 跟踪器**中的真实标签字符串。

## 关系

- 一个 **Issue 跟踪器**承载多个 **Issue**
- 一个 **Issue** 同一时间携带一个 **Triage 角色**
- 一个**决策 ticket** 是一个 **Issue**（`wayfinder:map` 的子项）

## 已标记的歧义

- "backlog" 此前既指托管 Issue 的*工具*，也指其中的*工作内容*。已解决：工具即 **Issue 跟踪器**；"backlog" 不再作为领域术语使用。
- "backlog backend" / "backlog manager"。已解决：合并为 **Issue 跟踪器**。