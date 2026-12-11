# Matt Pocock Skills

一组由 Claude Code 加载的 agent skill（斜杠命令和行为）。Skill 按 bucket 组织，由 `/setup-matt-pocock-skills` 产出的每仓库配置来消费。

## 语言

**Issue tracker（问题跟踪器）**:
托管仓库 issues 的工具：GitHub Issues、Linear、本地的 `.scratch/` markdown 约定，或类似物。像 `to-tickets`、`to-spec` 和 `triage` 这样的 skill 从它读取并向它写入。
_避免_：backlog manager、backlog backend、issue host

**Issue（问题项）**:
**Issue tracker** 中一个被跟踪的工作单元：一个 bug、任务、spec，或由 `to-tickets` 产出的切片。
_避免_：ticket（仅在引用把它们叫作 ticket 的外部系统时使用，或用于 **Decision ticket**，见下文）

**Decision ticket（决策工单）**:
一个 `wayfinder` 单元：`wayfinder:map` 的一个子 **Issue**，持有一个*问题*，其解决结果是一项决策，而非一个待执行的构建切片。**decision** 这个限定词使它区别于实现工单；`wayfinder` 引入这个术语，之后就简称 "ticket"。

**Triage role（分诊角色）**:
在 triage 期间施加到 **Issue** 上的规范状态机标签（例如 `needs-triage`、`ready-for-afk`）。每个角色通过 `docs/agents/triage-labels.md` 映射到 **Issue tracker** 中真实的标签字符串。

## 关系

- 一个 **Issue tracker** 容纳许多 **Issue**
- 一个 **Issue** 一次携带一个 **Triage role**
- 一个 **Decision ticket** 是一个 **Issue**（`wayfinder:map` 的子项）

## 已标记的歧义

- “backlog” 过去既指托管 issues 的*工具*，也指其中的*工作集合*。已解决：工具是 **Issue tracker**；“backlog” 不再作为领域术语使用。
- “backlog backend” / “backlog manager”。已解决：并入 **Issue tracker**。
