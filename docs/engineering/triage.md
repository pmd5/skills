## 它做什么

`triage` 处理你项目 tracker 上的 issue。它把每一个 issue 推过一个小状态机，状态由**分流角色**构成（一个类别角色和一个状态角色）。每个 issue 最终要么成为一份 agent 可直接用的简报，要么变成一个给报告者的具体问题，要么成为一个记录了原因的已关闭 issue。

它只用于**不是你创建的** issue。也就是说原始 bug 报告、涌进来的特性请求，或者一个不请自来的外部 pull request：那些从外部进入 tracker、保持着报告者丢下时的模样的东西。来自 [to-tickets](https://aihero.dev/skills-to-tickets) 的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)已经是 agent 可直接用的，所以如果你对它们跑 `triage`，就浪费了工作。规则很简单：`/triage` 只用于进来的 issue，不用于你自己创建的 issue。

它也不同于手工打标签，因为它先推荐、再等待。它给你它的类别和状态判断以及理由，加上它在代码库里发现的东西，而在你告诉它之前，它什么都不会应用。

## 何时使用

你通过输入 `/triage`、然后用平实的语言描述你想要什么来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自己使用它。例如："给我看所有需要我关注的"、"我们来看看 #42"、"把 #42 移到 ready-for-agent"。

| 你有什么 | 去哪里 |
| --- | --- |
| 一个满是别人原始报告的 tracker | `/triage` |
| 你自己的一个粗略想法，什么都没写下 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 一场已敲定的对话，要变成一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec) | [to-spec](https://aihero.dev/skills-to-spec) |
| 一份要拆成 agent 可直接用工单的规格 | [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一个已确认、需要根因而非标签的 bug | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |

## 前置条件

`triage` 读写你的 issue tracker，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先配置那个 tracker 和它的标签词汇表。下面的角色名字是**规范的**。你 tracker 里的标签字符串可以不同，setup 提供映射。如果你的 tracker 恰好用了规范名字，你就没什么要映射、也没什么要设置的。

tracker 配置还决定外部 pull request 算不算一种请求来源，以及谁算外部。那个标志默认关闭，setup 不再问它。要把 PR 纳入范围，在 `docs/agents/issue-tracker.md` 里打开它。

## 状态机

每个被分流的条目最终都恰好有一个类别角色和一个状态角色。类别有两个：`bug`（有东西坏了）和 `enhancement`（新特性或改进）。状态有五个：

| 状态 | 含义 |
| --- | --- |
| `needs-triage` | 你需要评估它。一个未打标签的 issue 通常先落在这里。 |
| `needs-info` | 等待报告者。他们回复后回到 `needs-triage`。 |
| `ready-for-agent` | 已完整定义，附了一份 agent 简报。一个 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) agent 可以领取它。 |
| `ready-for-human` | 同样的简报，外加为什么 agent 做不了：需要判断、外部访问、手工测试。 |
| `wontfix` | 已关闭，记录了原因。 |

这就是全部词汇表。每个条目恰好一个状态角色的规则让查询保持简单。这些状态也是这个[skill](https://www.aihero.dev/ai-coding-dictionary/skill)被要求得最多的部分。用户要过一个表示"已定义但被另一个 issue 阻塞"的状态、一个为等待未来触发器的工作准备的 `deferred` 状态、以及一个终态 `implemented`。这些都没发布。见下面的问题。

`wontfix` 有三种情形。区别很重要，因为只有其中一种会写进知识库：

| 你为什么关闭它 | 会发生什么 |
| --- | --- |
| 已经实现了 | 一条评论，指向这个特性已经在哪。什么都不进 `.out-of-scope/`，因为那是一个已构建的特性，不是一个被拒绝的特性，在那里建文件会破坏去重检查。 |
| 被拒绝的 bug | 礼貌的解释，然后关闭。 |
| 被拒绝的增强 | `.out-of-scope/` 里的一个文件，从关闭评论里链接过去，然后关闭。 |

`.out-of-scope/` 为每个被拒绝的**概念**存一个 markdown 文件，而不是每个 issue 一个。每个文件是一份简短的设计文档，不是数据库的一行。它说出被拒绝的是什么、为什么，并列出每一个要求过它的 issue。`triage` 在评估任何东西之前先读整个目录。它按概念匹配，而不是按关键词，所以 "night theme" 能匹配 `dark-mode.md`。当它找到匹配时，它把旧的决定展示给你，问你是否仍同意，而不是从头再把请求争论一遍。

## 先核实，再写简报

在任何[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling)之前，`triage` 先核实那个说法成立。对一个 bug，它按报告者的步骤复现。对一个 PR，它检出分支并运行相关测试。然后它报告三种结果之一：

- 确认了，附上代码路径。
- 没能复现。
- 细节不足以尝试。这是最强的 `needs-info` 信号。

在同一遍里，它还对代码库跑两项额外的检查。**冗余**检查问这个特性是否已经实现，按领域概念而非报告者的措辞搜索。**先前拒绝**检查问 `.out-of-scope/` 是否已经说过不。两项检查都很便宜，其中任何一项命中都会产生一个 `wontfix`。

所有的工作都为了让一样东西变好：**agent 简报**。这是一个结构化的评论，当 issue 移到 `ready-for-agent` 时由 `triage` 贴出。`triage` 贴出它之后，简报就是契约，而原始报告只是上下文。简报追求**持久**而非精确，因为一个 issue 可以在 `ready-for-agent` 里待上几周，而代码一直在变。所以简报点名类型、签名和行为契约，绝不写文件路径或行号。一次确认过的复现，比一次猜测能造出强得多的简报。

## PR 是一个附了代码的 issue

如果 tracker 把外部 pull request 当作一种请求来源，它们走同样的状态机，用同样的类别、状态和转换。状态适用于那个 diff。`ready-for-agent` 意味着附了一份简报、agent 应该对代码采取下一步。`ready-for-human` 意味着一个人可以合并它。PR 上的简报描述现有 diff 还剩下什么要做，而不是如何从零构建那个东西。

发现只显示*外部* PR，因为协作者进行中的分支不是分流工作。那个过滤只适用于发现。如果你点名一个 PR，`triage` 处理它，不管是谁写的。

## 常见问题

**我跑了 `/to-spec` 和 `/to-tickets`，现在那些工单堆在那没分流。我要对它们跑 `/triage` 吗？**

不要。它们已经 agent 可直接用了。`to-tickets` 在发布时应用 `ready-for-agent` 标签，所以 AFK runner 不用再过一遍就领取它们。碰到这个的用户跑了规格流程，在产物上看到 `needs-triage`，于是 AFK runner 忽略了所有东西。`triage` 是为从外面进来的工作准备的入口。规格流程是你自己发起的工作的车道。两者在 `ready-for-agent` 汇合，而不是在那之前。

**现在有了 `to-spec` → `to-tickets` → `implement` 流程，`triage` 还有意义吗？**

只有当你有流入的工作时才有。`triage` 比那条流程更早，做的是不同的事：它处理别人提交上来的报告。如果你的 tracker 里的一切都来自你自己的规划，你很少会用它。如果你维护任何公开的东西，或者你的团队向你提 bug，那就是这类工作的起点。主要用途是接收外部贡献者 issue 的开源仓库。

**agent 试图应用 `ready-for-agent`，`gh` 说标签不存在。**

这是一个已知未修的 bug（[#616](https://github.com/mattpocock/skills/issues/616)）。`setup-matt-pocock-skills` 把标签词汇表写进 `docs/agents/triage-labels.md`，但不在你的 tracker 里创建标签。你自己用 `gh label create` 或 tracker 的 UI 创建五个状态标签和两个类别标签，一次即可，错误就停了。那个 issue 链接到一个尚未合并的社区修复分支。

**五个状态不够。被阻塞的、延期的、已实现的呢？**

这是关于这个 skill 提交得最多的缺口。它有三种形式：

- 一个已完整定义、但等待另一个 issue 关闭的 issue（[#139](https://github.com/mattpocock/skills/issues/139)）。报告者说 `ready-for-agent` 在那里 "技术上是对的" 但有误导性，于是 agent 领取它然后卡住。
- 有意要做、但等待某个触发器、所以还不可操作的工作（[#297](https://github.com/mattpocock/skills/issues/297)）。
- 一个表示 "已实现、等待验证" 的终态。没有它，AFK runner 会把完成的工单再排一次。

被阻塞的情形被接受为真实存在，但名字未定（`blocked` 还是 `paused`）。这些都没发布。变通办法是人们在类别旁边加一个仓库本地的额外标签。状态槽于是持有一个准确的值，但 skill 不知道那个额外标签。一个社区分叉走得更远，加了 `needs-slicing`、`tracking` 和 effort 标签。那能用，但属于那个分叉，不属于这个 skill。

**它和 `/diagnosing-bugs` 有什么不同？**

这里的核实步骤刻意很浅。它回答 "这是不是真的、大致在哪"，不找根因。如果一个 bug 按报告者的步骤几分钟内没复现出来，用 `needs-info`，或者如果你想现在就调查，用 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)。两个 skill 的文字都还没提到对方。一位用户报告了这个缺口，还开着。

**我能把它指向整个 backlog 让它跑吗？**

你可以要求，但留意它读了什么。"显示需要关注的" 那一遍是廉价的列表，用于*选择*。你选一个 issue，然后 `triage` 收集关于那个 issue 的完整[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。如果你让它一次跨二十个 issue 跑，agent 可能把那个廉价列表当成唯一证据，而不告诉你。那个列表返回 issue 正文但不返回评论。一位用户正好碰到这个。三个 issue 已经有一条评论说 "已经修了，建议关闭"，而三个都拿到了新的 agent 简报。批量跑时，明确说它必须读每个 issue 的评论。

**它支持 Linear，或者 GitHub Issues 之外的东西吗？**

支持。tracker 是配置，不是硬编码的假设。人们对着 Linear（通过 `linear` CLI）、GitLab 和 `.scratch/` 下的纯 markdown 文件跑它。一种常见分工是 Linear 管 issue 和规划，GitHub 管代码和 PR。说 "issue tracker" 的 skill 于是映射到 Linear，说 "PR" 的映射到 GitHub。本地 markdown tracker 有一个开放的模板 bug：生成的文件可能把验收标准写两次，一次在顶层，一次在 agent 简报里（[#200](https://github.com/mattpocock/skills/issues/200)）。

## 见效的标志

- 它触碰的每个条目最终都恰好有一个类别角色和一个状态角色，绝不为零，也绝不出现两个冲突的状态。
- 它给你一个带理由的推荐然后停下。它不会给 issue 重新打标签然后往下走。
- 在任何东西到达 `ready-for-agent` 之前，它复现了 bug，或者检出并运行了 PR。
- 它写的简报点名类型和行为，不含文件路径和行号。
- 当你六个月前拒绝的一个请求再次出现时，它告诉你并引用旧理由，而不是再分流一遍。
- 它贴出的每条评论都以 `> *This was generated by AI during triage.*` 开头。

## 它在流程中的位置

`triage` 是一个**入口**，不是主链里的一步。主流程从你有的一个想法开始（grilling、规格、工单、实现、评审）。`triage` 是为来自别人的工作准备的平行车道。两条车道终止于同一个地方：一个贴了简报、标了 `ready-for-agent` 的 issue。[implement](https://aihero.dev/skills-implement) 领取它，就像领取一张来自 [to-tickets](https://aihero.dev/skills-to-tickets) 的工单一样。当一个请求在 `triage` 能写简报之前需要更多细节时，`triage` 一起运行 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling)，一次一轮问题，这样决定做出时就被记进 `GLOSSARY.md` 和 ADR。当你不确定自己在哪条车道上，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
