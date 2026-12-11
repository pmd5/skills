---
name: setup-matt-pocock-skills
description: "为本仓库配置工程类 skill：设置它的 issue tracker、triage 标签词汇和领域文档布局。在使用其他工程 skill 之前运行一次。"
disable-model-invocation: true
---

# 配置 Matt Pocock 的 Skills

搭建工程类 skill 所假定的每仓库配置：

- **Issue tracker**：issue 住在哪里（默认是 GitHub；本地 markdown 也开箱即用）
- **Triage 标签**：用于五个规范 triage 角色的字符串
- **领域文档**：`GLOSSARY.md` 和 ADR 放在哪里，以及读取它们的消费者规则

这是一个提示驱动的 skill，不是确定性脚本。先探索，呈现你发现的东西，与用户确认，然后写入。

## 流程

### 1. 探索

查看当前仓库以理解它的起始状态。读一切存在的东西；不要假设：

- `git remote -v` 和 `.git/config`：这是一个 GitHub 仓库吗？是哪一个？
- 仓库根目录下的 `AGENTS.md` 和 `CLAUDE.md`：是否存在其中任一个？其中是否已有 `## Agent skills` 一节？
- 仓库根目录下的 `GLOSSARY.md` 和 `GLOSSARY-MAP.md`，以及遗留的 `CONTEXT.md` / `CONTEXT-MAP.md`。如果存在遗留文件，主动提出用 `git mv` 把它改成它的 `GLOSSARY` 名字，并在 `docs/agents/domain.md` 中重写那些名字。
- `docs/adr/` 以及任何 `src/*/docs/adr/` 目录
- `docs/agents/`：这个 skill 先前的输出是否已存在？
- `.scratch/`：一个迹象，表明本地 markdown issue tracker 约定已被使用
- `triage` skill 是否已安装？（与这个 skill 并排的一个 `triage` skill 文件夹，或你可用 skill 中的 `triage`。）这决定了 B 节是否运行。
- [限界上下文](https://martinfowler.com/bliki/BoundedContext.html)，DDD 意义上的。几乎每个仓库都只有一个。

### 2. 呈现发现并提问

总结有什么、缺什么。然后按顺序处理各节。一节，一个答案，再下一节。

每节都以推荐的答案开头，这样用户一个词就能接受。只有当选择真正出现分支时才给一行解释；当探索已经解决了问题时，就完全跳过该节（`triage` 未安装时的 B 节，只有一个限界上下文时的 C 节）。

**A 节：Issue tracker。**

> 解释：“issue tracker” 是这个仓库中 issue 所在的地方。像 `to-tickets`、`triage` 和 `to-spec` 这样的 skill 从它读取并向它写入。它们需要知道自己该调用 `gh issue create`、在 `.scratch/` 下写一个 markdown 文件，还是遵循你描述的某种其他工作流。选一个你实际用来跟踪这个仓库工作的地方。

默认姿态：这些 skill 是为 GitHub 设计的。如果某个 `git remote` 指向 GitHub，就提议它。如果某个 `git remote` 指向 GitLab（`gitlab.com` 或自托管主机），就提议 GitLab。否则（或用户更愿意时），提供：

- **GitHub**：issue 住在仓库的 GitHub Issues 里（使用 `gh` CLI）
- **GitLab**：issue 住在仓库的 GitLab Issues 里（使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI）
- **本地 markdown**：issue 作为这个仓库 `.scratch/<feature>/` 下的文件存在（适合单人项目或没有 remote 的仓库）
- **其他**（Jira、Linear 等）：请用户用一段话描述工作流；skill 会把它记录为自由格式的散文

把选择记录在 `docs/agents/issue-tracker.md`。GitHub 和 GitLab 模板带一个 “PRs as a request surface” 开关，默认**关闭**。让它保持关闭：一个想让外部 PR 进入 triage 队列的用户，以后可以在文件里翻这个开关。

一个 GitHub 或 GitLab tracker 需要一个可达的仓库。当用户选中其中一个、而没有任何 `git remote` 指向那个主机时，向他们要仓库 URL 并接好（`git init`，如果需要的话，然后 `git remote add origin <url>`），再继续。当 `gh repo view` / `glab repo view` 从这个目录里打印出项目时就算完成；如果打印不出，就停下来告诉用户缺什么。

**B 节：Triage 标签词汇。** 如果 `triage` skill 未安装（探索已经告诉你），就完全跳过这一节，因为一个未安装的 skill 不需要标签。

如果它已安装，只问一个问题：

> 你想保留默认的 triage 标签吗？（推荐：**是**）

默认值是五个规范角色，每个标签字符串等于它的名字：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。选**是**时，按原样写入。只有当用户说否，通常是因为他们的 tracker 已经用了别的名字（例如用 `bug:triage` 代表 `needs-triage`），才收集这些覆盖值，让 `triage` 应用已有的标签，而不是创建重复的。

**C 节：领域文档。** 默认**单上下文**（仓库根目录下一个 `GLOSSARY.md` + `docs/adr/`）。这适合几乎每个仓库；不问就直接写入。

只有当探索发现了多个限界上下文时，才提供**多上下文**（一个根的 `GLOSSARY-MAP.md` 指向各上下文的 `GLOSSARY.md` 文件）。然后确认他们想要哪种布局。

### 3. 确认并编辑

向用户展示以下内容的草稿：

- 要加到正在编辑的 `CLAUDE.md` / `AGENTS.md` 中那一个里的 `## Agent skills` 块（选择规则见第 4 步）
- `docs/agents/issue-tracker.md`、`docs/agents/domain.md` 和 `docs/agents/triage-labels.md` 的内容（最后一个仅在 `triage` 已安装时）

让他们在写入前编辑。

### 4. 写入

**选择要编辑的文件：**

- 如果 `CLAUDE.md` 存在，编辑它。
- 否则如果 `AGENTS.md` 存在，编辑它。
- 如果两者都不存在，问用户要创建哪一个；不要替他们选。

当 `CLAUDE.md` 已存在时，绝不创建 `AGENTS.md`（反之亦然）；始终编辑已经存在的那一个。

如果所选文件中已有 `## Agent skills` 块，就就地更新它的内容，而不是追加一个重复的。不要覆盖用户对周围章节的编辑。

这个块：

```markdown
## Agent skills

### Issue tracker

[一行摘要，说明 issue 在哪里跟踪]。见 `docs/agents/issue-tracker.md`。

### Triage labels

[一行摘要，说明标签词汇]。见 `docs/agents/triage-labels.md`。

### Domain docs

[一行摘要，说明布局："single-context" 或 "multi-context"]。见 `docs/agents/domain.md`。
```

在 GitLab 上，用以下内容结束 `### Issue tracker` 摘要：“Write merge request (MR) descriptions with the `pr` skill.”

只有在 `triage` 已安装且 B 节运行时，才包含 `### Triage labels` 子块并写入 `docs/agents/triage-labels.md`。否则两者都省略。

当 B 节在 GitHub 或 GitLab 上运行时，为 tracker 缺失的每个已配置标签创建它（`gh label create` / `glab label create`）。

然后用这个 skill 文件夹中的种子模板作为起点，写入那些 docs 文件：

- [issue-tracker-github.md](./issue-tracker-github.md)：GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md)：GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md)：本地 markdown issue tracker
- [triage-labels.md](./triage-labels.md)：标签映射（仅在 `triage` 已安装时）
- [domain.md](./domain.md)：领域文档消费者规则 + 布局

对于 “其他” issue tracker，用用户的描述从头写 `docs/agents/issue-tracker.md`。

### 5. 完成

告诉用户配置完成。提一下他们以后可以直接编辑 `docs/agents/*.md`；只有当他们想切换 issue tracker 或从头重来时，才需要重新运行这个 skill。
