Skills 按 bucket 文件夹组织在 `skills/` 下：

- `engineering/`：日常代码工作
- `productivity/`：日常非代码工作流工具
- `misc/`：保留但很少使用，不推广
- `in-progress/`：beta：故意公开，征求反馈，不随插件发布
- `deprecated/`：不再使用

`engineering/` 或 `productivity/` 中的每个 skill（**推广** bucket）都必须在顶层 `README.md` 中有引用，并在 `.claude-plugin/plugin.json` 的 `skills` 数组中有条目（Claude Code 插件只发布推广的这一组）。`misc/`、`in-progress/` 和 `deprecated/` 中的 skill 不得出现在其中任何一个里。

安装命令逐字复制自 [.agents/install-block.md](./.agents/install-block.md)。`.claude-plugin/marketplace.json` 是本仓库自己的 marketplace。除 Claude Code 之外的每个 agent 都从它安装以获得自动更新，Claude Code 则使用 `claude-plugins-official`。改动任一 manifest 后运行 `claude plugin validate . --strict`。[ADR 0002](./.agents/adr/0002-ship-as-a-claude-code-plugin.md) 记录了原因。

顶层 `README.md` 中的每个 skill 条目都必须把 skill 名称链接到它的 `SKILL.md`。

每个 bucket 文件夹都有一个 `README.md`，用一行描述列出该 bucket 中的每个 skill，并把 skill 名称链接到它的 `SKILL.md`。推广 bucket 的 `README.md` 和顶层 `README.md` 把条目分为**用户调用（User-invoked）**和**模型调用（Model-invoked）**两组；非推广 bucket 的 `README.md`（`misc/`、`in-progress/`）使用扁平列表。

`engineering/` 和 `productivity/` 中的 skill 还在 `docs/<bucket>/<skill-name>.md` 有一个面向人的文档页（docs 树镜像 `skills/` 下这两个 bucket 文件夹）。无论哪个 bucket，发布 URL 都是 `https://aihero.dev/skills-<skill-name>`：docs 路径只是仓库组织方式。当你新增、重命名或改变 `engineering/` 或 `productivity/` 中某个 skill 的行为时，按照 [.agents/writing-docs.md](./.agents/writing-docs.md) 创建或重新同步它的文档页。一个完成的页面包含四节：**What it does**、**When to reach for it**、**Common questions** 和 **It's working if**。`writing-docs.md` 保存模板、章节顺序，以及去哪里挖掘问题。非推广 bucket（`misc/`、`in-progress/`、`deprecated/`）中的 skill **没有**文档页。唯一的例外是被彻底移除的推广 skill：它的页面保留下来，标记为归档（见 `writing-docs.md`）。

每个 `SKILL.md` 要么用户调用（`disable-model-invocation: true` 加上 `agents/openai.yaml` 中的 `policy.allow_implicit_invocation: false`，只有人能触达），要么模型调用（模型或用户都可触达）。见 [.agents/invocation.md](./.agents/invocation.md)。

[`ask-matt`](./skills/engineering/ask-matt/SKILL.md) 是一个路由器，映射每个用户可触达的 skill 以及它们之间的关系。重新同步文档页的触发条件同样适用于它：每当新增、重命名、移除用户可触达的 skill，或改变它如何融入各流程时，重新阅读 `ask-matt` 的 `SKILL.md` 并更新，让映射保持准确：一个它从未提到的新 skill，或一个它仍在路由的过时 skill，都是一个说谎的路由器。

要把 `deprecated/` 和 `misc/` 之外的每个 skill（重新）链接到本地 harness skill 目录（`~/.claude/skills`、`~/.agents/skills`），运行 `scripts/link-skills.sh`。每个条目都是指向本仓库的符号链接，所以 `git pull` 会让已安装的 skill 保持最新；新增、移除或重命名 skill 后重新运行脚本。

本仓库的散文（prose）中任何地方都不使用破折号（em-dash）（`SKILL.md` 文件、docs、`README.md`、`CHANGELOG.md`、ADR、changeset、代码注释）。当一个句子想用破折号时，改写为逗号、冒号、句号、括号或连词，取决于句子真正需要哪个；永远不要做盲目的字符替换。

每个派发子 agent 的 skill 都要求以全新的上下文窗口启动它。有些 harness（例如 Codex）默认 fork 父对话，而 fork 会继承父上下文，这正是子 agent 本应摆脱的东西。

## Agent skills

### Triage 标签

规范名称，保持不变。见 `docs/agents/triage-labels.md`。Issue 依据 [`SCOPE.md`](./SCOPE.md) 判定。
