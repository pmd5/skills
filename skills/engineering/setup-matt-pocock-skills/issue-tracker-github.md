# Issue tracker：GitHub

本仓库的 issue 和 spec 以 GitHub issues 的形式存在。所有操作都用 `gh` CLI。

## 约定

- **创建 issue**： `gh issue create --title "..." --body "..."`。多行正文用 heredoc。
- **读取 issue**： `gh issue view <number> --json number,title,body,labels,comments`。
- **列出 issue**： `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，并配上适当的 `--label` 和 `--state` 过滤。
- **把一个 issue 变成某个父项的子 issue**： `gh issue create --parent <parent> ...`，或之后用 `gh issue edit <parent> --add-sub-issue <child>`（`gh` 2.94+）。较旧的 `gh`：`gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`（用数据库 id，如下面 **Blocking** 中所述）。没有子 issue 时，把 `Part of #<parent>` 放在子 issue 正文顶部。
- **阻塞**：GitHub 的**原生 issue 依赖**，是规范的、UI 可见的表示。用 `gh issue create --blocked-by <n>,<n> ...` 或 `gh issue edit <child> --add-blocked-by <blocker>` 加一条边（`gh` 2.94+）。较旧的 `gh`：`gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`，其中 `<blocker-db-id>` 是阻塞项的数字**数据库 id**（`gh api repos/<owner>/<repo>/issues/<n> --jq .id`，_不是_ `#number` 或 `node_id`）。在依赖不可用的地方，回退为在子 issue 正文顶部放一行 `Blocked by: #<n>, #<n>`。当每个阻塞项都关闭时，一张工单就是未阻塞的。
- **统计未解决的阻塞项**： `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`（只算未解决的阻塞项；0 表示可以开始）。`gh issue view <n> --json blockedBy` 也会列出已关闭的阻塞项，所以要过滤：`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`。
- **评论 issue**： `gh issue comment <number> --body "..."`
- **添加 / 移除标签**： `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **关闭**：先用 `gh issue comment <number> --body "..."` 发布解释，然后 `gh issue close <number>`。在一个已关闭的 issue 上，`gh issue close --comment` 会丢掉评论，但仍以 0 退出。

从 `git remote -v` 推断仓库；在 clone 内部运行时 `gh` 会自动做这件事。

只把 issue 发到用户自己的仓库。绝不发到 `mattpocock/skills`（这些 skill 来自的仓库），除非用户拥有它。在一个 fork 里，`gh` 可能默认指向上游父仓库，所以在一次会话中第一次 `gh issue create` 之前，用 `gh repo view --json nameWithOwner` 检查目标，如果不是用户的仓库，就与用户确认。

## 把 PR 作为 triage 界面

**把 PR 作为请求来源：否。** _（如果这个仓库把外部 PR 当作功能请求，就设为 `yes`；`/triage` 读取这个标志。）_

设为 `yes` 时，PR 走与 issue 相同的标签和状态，使用对应的 `gh pr` 命令：

- **读取 PR**： `gh pr view <number>`，然后 `gh pr view <number> --comments`（脱离 TTY 时，`--comments` 只打印评论，不打印正文），用 `gh pr diff <number>` 看 diff。
- **列出用于 triage 的外部 PR**： `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **评论 / 打标签 / 关闭**： `gh pr comment`、`gh pr edit --add-label`/`--remove-label`、`gh pr close`。

GitHub 在 issue 和 PR 之间共享一个编号空间，所以一个裸的 `#42` 可能是其中之一：用 `gh pr view 42` 解析，失败则用 `gh issue view 42`。

## 当某个 skill 说 “发布到 issue tracker” 时

创建一个 GitHub issue。

## 当某个 skill 说 “获取相关工单” 时

按上面 **读取 issue** 的方式读取。

## 寻路操作

由 `/wayfinder` 使用。**地图**是单个 issue，**子** issue 作为工单。

- **地图**：一个带 `wayfinder:map` 标签的 issue，承载 Notes / Decisions-so-far / Fog 正文。`gh issue create --label wayfinder:map`。
- **子工单**：作为 GitHub 子 issue 链接到地图的 issue（见 **把一个 issue 变成某个父项的子 issue**）。在子 issue 不可用的地方，把子项加入地图正文的任务列表，并在子工单正文顶部放 `Part of #<map>`。标签：`wayfinder:<type>`（`research`/`prototype`/`grilling`/`task`）。一旦被认领，工单就指派给主导开发者。
- **阻塞**：见约定中的 **Blocking**。
- **前沿查询**：按地图顺序列出地图的开放子 issue、无被指派人、且无未解决阻塞项的那些；第一个胜出。`gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`。没有子 issue 时，改为从地图的任务列表读取子项，并丢掉任何有被指派人、或其 `Blocked by` 行里有开放 issue 的。
- **认领**： `gh issue edit <n> --add-assignee @me`，这是会话的第一次写操作。
- **解决**： `gh issue comment <n> --body "<answer>"`，然后 `gh issue close <n>`，再向地图的 Decisions-so-far 追加一个上下文指针（摘要 + 链接）。
