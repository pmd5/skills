# Issue tracker：GitLab

本仓库的 issue 和 spec 以 GitLab issues 的形式存在。所有操作都用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI。

## 约定

- **创建 issue**： `glab issue create --title "..." --description "..."`。多行描述用 heredoc。传 `--description -` 可打开编辑器。
- **读取 issue**： `glab issue view <number> --comments`。用 `-F json` 得到机器可读的输出。
- **列出 issue**： `glab issue list -O json`，并配上适当的 `--label` 过滤。
- **评论 issue**： `glab issue note <number> --message "..."`。GitLab 把评论叫 “notes”。
- **添加 / 移除标签**： `glab issue update <number> --label "..."` / `--unlabel "..."`。多个标签可以用逗号分隔，或重复该标志。
- **关闭**： `glab issue close <number>`。`glab issue close` 不接受关闭评论，所以先用 `glab issue note <number> --message "..."` 发布解释，然后关闭。
- **合并请求**：GitLab 把 PR 叫 “merge requests”。用 `glab mr create`、`glab mr view`、`glab mr note` 等，形态与 `gh pr ...` 相同，只是用 `mr` 代替 `pr`，用 `note`/`--message` 代替 `comment`/`--body`。

从 `git remote -v` 推断仓库；在 clone 内部运行时 `glab` 会自动做这件事。

## 把合并请求作为 triage 界面

**把 MR 作为请求来源：否。** _（如果这个仓库把外部合并请求当作功能请求，就设为 `yes`；`/triage` 读取这个标志。）_

设为 `yes` 时，MR 走与 issue 相同的标签和状态，使用对应的 `glab mr` 命令：

- **读取 MR**： `glab mr view <number> --comments`，用 `glab mr diff <number>` 看 diff。
- **列出用于 triage 的外部 MR**： `glab mr list -O json`，然后只保留作者不是项目成员/所有者的 MR（贡献者的 MR，而不是维护者进行中的工作）。
- **评论 / 打标签 / 关闭**： `glab mr note`、`glab mr update --label`/`--unlabel`、`glab mr close`。

与 GitHub 不同，GitLab 对 issue 和 MR 分别编号，所以一旦你知道维护者指的是哪个界面，`#42` 就没有歧义。

## 当某个 skill 说 “发布到 issue tracker” 时

创建一个 GitLab issue。

## 当某个 skill 说 “获取相关工单” 时

运行 `glab issue view <number> --comments`。

## 寻路操作

由 `/wayfinder` 使用。**地图**是单个 issue，**子** issue 作为工单。

- **地图**：一个带 `wayfinder:map` 标签的 issue，承载 Notes / Decisions-so-far / Fog 正文。`glab issue create --label wayfinder:map`。（在有原生 epic 的 GitLab 版本上，可以用 epic 承载地图；带标签的 issue 到处都能用。）
- **子工单**：一个 issue，描述顶部带 `Part of #<map>`，链接到地图（`glab issue create --linked-issues <map> --link-type relates_to`），并带标签 `wayfinder:<type>`（`research`/`prototype`/`grilling`/`task`）。一旦被认领，工单就指派给主导开发者。
- **阻塞**：GitLab 的**原生阻塞链接**，是规范的、UI 可见的表示。用 `/blocked_by #<n>` quick action 添加，作为 note 发布（`glab issue note <child> --message "/blocked_by #<blocker>"`）。原生阻塞链接是 Premium/Ultimate 功能；在免费版（或不可用的地方）回退为在描述顶部放一行 `Blocked by: #<n>, #<n>`。当每个阻塞项都关闭时，一张工单就是未阻塞的。
- **前沿查询**：用 `glab api projects/:id/issues/<map>/links` 列出地图的子项，保留带 `wayfinder:<type>` 标签的开放 issue；丢掉任何有未解决阻塞项的：指向一个开放 issue 的原生 `blocked_by` 链接（`glab api projects/:id/issues/<child-iid>/links`）、`Blocked by` 行里的开放 issue，或有被指派人的；按地图顺序第一个胜出。
- **认领**： `glab issue update <n> --assignee @me`，这是会话的第一次写操作。
- **解决**： `glab issue note <n> --message "<answer>"`，然后 `glab issue close <n>`，再向地图的 Decisions-so-far 追加一个上下文指针（摘要 + 链接）。
