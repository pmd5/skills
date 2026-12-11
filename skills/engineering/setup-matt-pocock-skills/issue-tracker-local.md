# Issue tracker：本地 Markdown

本仓库的 issue 和 spec 以 `.scratch/` 下的 markdown 文件的形式存在。

## 约定

- 一个功能一个目录： `.scratch/<feature-slug>/`
- spec 是 `.scratch/<feature-slug>/spec.md`
- 实现 issue 是一个工单一个文件，放在 `.scratch/<feature-slug>/issues/<NN>-<slug>.md`，从 `01` 编号，绝不用一个合并的 tickets 文件
- triage 状态记录为靠近每个 issue 文件顶部的一行 `Status:`（角色字符串见 `triage-labels.md`）
- 评论和对话历史追加在文件底部、`## Comments` 标题下

## 当某个 skill 说 “发布到 issue tracker” 时

在 `.scratch/<feature-slug>/` 下创建一个新文件（必要时创建目录）。

## 当某个 skill 说 “获取相关工单” 时

读取所引用路径处的那个文件。用户通常会直接传入路径或 issue 编号。

## 寻路操作

由 `/wayfinder` 使用。**地图**是一个文件，每个**子**工单一个文件。

- **地图**： `.scratch/<effort>/map.md`（Notes / Decisions-so-far / Fog 正文）。
- **子工单**： `.scratch/<effort>/issues/NN-<slug>.md`，从 `01` 编号，正文里是那个问题。一行 `Type:` 记录工单类型（`research`/`prototype`/`grilling`/`task`）；一行 `Status:` 记录 `claimed`/`resolved`。
- **阻塞**：靠近顶部的一行 `Blocked by: NN, NN`。当它列出的每个文件都是 `resolved` 时，一张工单就是未阻塞的。
- **前沿**：扫描 `.scratch/<effort>/issues/` 中开放的、未阻塞的、未被认领的文件；编号最小的胜出。
- **认领**：设置 `Status: claimed` 并在任何工作前保存。
- **解决**：在 `## Answer` 标题下追加答案，设置 `Status: resolved`，然后向 `map.md` 中地图的 Decisions-so-far 追加一个上下文指针（摘要 + 链接）。
