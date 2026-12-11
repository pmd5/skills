## 它做什么

`setup-matt-pocock-skills` 回答关于一个仓库的三个问题：issue 放在哪、分流标签叫什么、领域文档放在哪。它把答案记录成 `docs/agents/` 下的 markdown 文件。

那些文件是各个仓库之间唯一不同的东西。skill 本身在任何地方都完全一样。它们在运行时读 `docs/agents/issue-tracker.md` 并按它说的做。这就是为什么这套 skill 不绑定 GitHub，也是为什么你从不编辑 skill 文件来把它指向另一个 tracker。用 "link the skills to a custom issue tracker" 调用它，适用于任何你能以编程方式连接的东西，而无需改动 skill。

它是一个提示词驱动的 skill，不是确定性的脚本。它读你的 `git remote`、`CLAUDE.md` 和 `GLOSSARY.md`，提出它发现的东西，并在写任何东西之前等你确认。

## 何时使用

你通过输入 `/setup-matt-pocock-skills` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自己使用它。它的元数据刻意把它标记为不可由模型调用，所以其他任何 skill 都不能替你触发它。

每个仓库用一次，在使用任何其他工程类 skill 之前。如果 [triage](https://aihero.dev/skills-triage)、[to-spec](https://aihero.dev/skills-to-spec)、[to-tickets](https://aihero.dev/skills-to-tickets) 或 [wayfinder](https://aihero.dev/skills-wayfinder) 开始猜测你的 issue 放哪，或者应用你的 tracker 里并不存在的标签，说明这个仓库还没设置。你可以在一个项目进行到一半的仓库里跑它。skill 读已经存在的东西，所以之前的工作不会丢。

## 前置条件

它写进你运行它的那个仓库：

| 它写什么 | 写在哪 |
| --- | --- |
| `issue-tracker.md` | `docs/agents/` |
| `domain.md` | `docs/agents/` |
| `triage-labels.md` | `docs/agents/`，仅当安装了 `triage` skill 时 |
| 一个 `## Agent skills` 块 | `CLAUDE.md` 或 `AGENTS.md` 中已经存在的那个 |

你把所有这些作为 markdown 提交。没有用户级或全局模式。配置活在仓库里，所以每个仓库都有自己的一份。

## 三个决定

它每一节都以推荐的答案开头，并跳过任何它的探索已经回答了的问题。大多数运行只需要两次确认。

| 决定 | 它提议什么 | 何时问 |
| --- | --- | --- |
| **Issue tracker** | 与你的 `git remote` 匹配的那个 | 总是，因为这是唯一真正的选择 |
| **分流标签** | 保留五个规范名字（`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`） | 仅当安装了 `triage` skill 时 |
| **领域文档** | 单上下文：根目录一个 `GLOSSARY.md` 加 `docs/adr/` | 仅当它发现多个限界上下文时，然后它提供一个多上下文的 `GLOSSARY-MAP.md` |

tracker 选项：

| 选项 | issue 放在哪 | 需要 |
| --- | --- | --- |
| **GitHub** | 仓库的 GitHub Issues | `gh` CLI |
| **GitLab** | 仓库的 GitLab Issues | `glab` CLI |
| **本地 markdown** | 本仓库 `.scratch/<feature>/` 下的文件 | 什么都不需要，连 remote 都不需要 |
| **其他** | 你说的任何地方 | 你写一段描述工作流的文字 |

前三个作为模板随 skill 发布，开箱即用。本地 markdown 是一个完整选项，不是退路。skill 支持没有 remote 的单人项目。一个提醒：如果你用 GitHub，就不要用本地 markdown。它们是互斥的，选一个。

"其他" 也是一个完整选项。Jira、Linear、Azure DevOps 和 Beads 都是这么工作的。你描述工作流，skill 把你的文字记录在 `docs/agents/issue-tracker.md` 里，下游的 skill 遵循那些文字。用户已经造出了这样的东西：一个基于 [MCP](https://www.aihero.dev/ai-coding-dictionary/mcp) 的 Jira 变体、一个长得像 `gh` 的 Gitea CLI、一个手工搭建的本地看板。

## 常见问题

**我必须用 GitHub 吗？**

不用。GitHub、GitLab 和 `.scratch/` 下的本地 markdown 都作为现成模板发布，其他任何东西都走 "其他" 路径。这是被重复得最多的问题，大致措辞是：*"hard locked to github"*、*"can I use GitLab / Jira"*、*"what about Azure DevOps"*。答案始终是：是 setup 选择 tracker，不是 skill。

**更新 skill 后我需要重跑它吗？**

v1.1 之后的直接答案是需要。skill 自己的结束语更温和。它告诉你只在切换 tracker 或推倒重来时才重跑。两种说法都有道理。种子模板在版本之间会变，所以旧版本留下的 `docs/agents/issue-tracker.md` 相对现在读它的 skill 可能过时。如果一个下游 skill 做的事和文档描述的不同，就重跑 setup。它很便宜。

**它写到了 `CLAUDE.md`，但我用的是 Codex。**

这是一个已知的缺口，还开着。文件选择规则是 "如果 `CLAUDE.md` 存在就编辑它，否则编辑 `AGENTS.md`"。它检查哪个文件存在，而不是哪个[框架](https://www.aihero.dev/ai-coding-dictionary/harness)在运行。在一个残留了 `CLAUDE.md` 的仓库里，skill 把它的 `## Agent skills` 块写进了一个 Codex 从不读的文件。用户有两个变通办法：手工把块移到 `AGENTS.md`，或者让 `AGENTS.md` 作为权威、`CLAUDE.md` 成为指向它的一行指针。如果两个文件都不存在，skill 会问你要创建哪个，而不是自己选一个。这让那些以为它会做决定的人感到困惑。

**它没有创建我的分流标签。**

它确实不创建。`docs/agents/triage-labels.md` 是一份*映射*：它告诉 `/triage` 你的 tracker 里哪些字符串对应五个规范角色。它不运行 `gh label create`。在一个全新的 GitHub 仓库里，标签还不存在，用户不止一次把这个当 bug 提交。两个后果：

- 如果你的 tracker 已经用规范名字，映射就是一张恒等表，没什么要配置的。那是预期的常见情形，不是漏了一步。
- 这个 skill 也不创建 [wayfinder](https://aihero.dev/skills-wayfinder) 的 `wayfinder:map` 和 `wayfinder:<type>` 标签，而 `gh issue create --label <missing>` 会失败，而不是创建标签。在 GitHub 仓库第一次跑 wayfinder 之前，手工创建它们。

**我能在这里配置其他 skill 的行为吗（[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 节奏、问题格式、语气）？**

不能。它配置三件事：tracker、标签、文档布局。用户要求让它成为按用户偏好设置的地方。答案是 skill 保持有自己的主张，不接受按用户配置。偏好作为普通指令放在你的 `CLAUDE.md` 里，每个 skill 本来都会读它。

**我能把配置放在 `~/.claude` 里，而不是提交到每个仓库吗？**

今天不行。一位跨很多仓库使用这些 skill 的用户为此有一份开放请求，但没有用户级模式存在。每个仓库都带着自己的 `docs/agents/`。

**用一个 skill 来配置其他 skill，不奇怪吗？**

一个长期存在的抱怨说是的，原话是：*"having a skill to set up the other skill does not feel right to me: that means the LLM is configuring its own skills."* 这个取舍是真实的。没有设置步骤，每个触及 issue 的 skill 都需要自己那份 tracker 指令。产物是你能读能改的 markdown，这限制了风险。你能读它写的每个文件并手工改它。日常改动用那种方式，而不是再跑一次。

## 见效的标志

- `docs/agents/issue-tracker.md` 和 `docs/agents/domain.md` 存在，如果装了 `triage` 则还有 `triage-labels.md`。
- 你的框架读的那份指令文件里出现一个 `## Agent skills` 段，每个文件都有一条一行的摘要指向它。
- 它提议的 tracker 与你用的 remote 匹配，标签字符串与你的 tracker 里存在的标签匹配。
- 之后，`/to-tickets` 发布时不再问你 issue 放哪，`/triage` 应用标签而不是发明标签。
- skill 文件本身没有任何东西改变。如果 setup 编辑了一个 `SKILL.md`，就出问题了。

## 它在流程中的位置

`setup-matt-pocock-skills` 是工程流程的**一次性设置**，是其他一切所假设的前提，而不是链条里的一步。它的邻居是读它的那些：[triage](https://aihero.dev/skills-triage) 应用这里写下的标签词汇；[to-spec](https://aihero.dev/skills-to-spec) 和 [to-tickets](https://aihero.dev/skills-to-tickets) 发布到这里点名的 tracker；[wayfinder](https://aihero.dev/skills-wayfinder) 读同一个 tracker 文件的 "Wayfinding operations" 段，学习如何存储总览图和子[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)。[domain-modeling](https://aihero.dev/skills-domain-modeling) 稍后填入 setup 记录下的领域文档布局。它只在你敲定一个术语或决定时才创建 `GLOSSARY.md` 和 ADR，所以设置后一个没有领域文档的仓库是正常的。至于接下来该用哪个 skill，[ask-matt](https://aihero.dev/skills-ask-matt) 为整个集合指路。
