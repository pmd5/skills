## 它做什么

`to-tickets` 接住一份计划、一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec)，或者你正在进行的对话，把它拆成 issue tracker 上的一组[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)。每张工单声明它的**阻塞边**：在它开始之前必须完成的其他工单。

每张工单都是一颗 **tracer bullet**：一条狭窄但完整的路径，穿过改动的每一层（schema、API、UI、测试），一旦落地就能单独演示。这正是这个 skill 和那种显而易见的拆法不同的地方，后者一次切一层、最后再集成。它还把每张工单的尺寸定到能装进单个全新的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)，因为一个从没见过你规格的[会话](https://www.aihero.dev/ai-coding-dictionary/session)会来领取这张工单。

## 何时使用

你通过输入 `/to-tickets` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自己使用它。

| 你所在的位置 | 该跑什么 |
| --- | --- |
| 你有一个规格 issue，构建跨几个会话 | `/to-tickets`，或 `/to-tickets #<spec_issue>` |
| 计划只在对话里，从没写下来 | `/to-tickets` 直接读线程，不需要规格 |
| 整个改动装得进一个上下文窗口 | [implement](https://aihero.dev/skills-implement)，跳过工单 |
| 还没决定任何事 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，然后 [to-spec](https://aihero.dev/skills-to-spec) |
| 一张 [wayfinder](https://aihero.dev/skills-wayfinder) 总览图已清空 | 先 [to-spec](https://aihero.dev/skills-to-spec) 收拢图，然后 `/to-tickets` |

`to-tickets` 产出的工单天生就是 agent 可直接用的。不要对它们跑 [triage](https://aihero.dev/skills-triage)。triage 是为别人发来的工作准备的。

## 前置条件

`to-tickets` 发布到一个 tracker，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须已经为这个仓库配置了一个，连同分流标签词汇表。任一种都行：一个真实的 tracker 比如 GitHub 或 Linear，或者 `.scratch/` 下的本地 markdown 文件，后者无需额外设置。

## Tracer bullet，而非分层

一个**水平**切片交付改动的一层。在每一层都落地之前，什么都跑不起来，而每张工单的验收标准都得伸进另一张工单拥有的工作里。一个**垂直**切片（tracer bullet）一次性交付穿过所有层的一条细路径，所以它能单独验证，并拥有它评分的一切。

这是人们最常违反的规则。一个团队跑了一叠按层切分的 26 张工单（corpus、producer、aggregator、selector），每关闭一张工单大约要跑二十次 agent，其中约四分之三是返工。他们自己的复盘把每一类失败都追溯到水平切分，而不是实现本身。

在发布任何东西之前，会发生两件事。`to-tickets` 寻找预重构（"先让改动容易，再做容易的改动" 这条原则）并把那部分工作排在最前。然后它把拆分作为一个带编号的列表呈现给你，并就它考问你：粒度对不对、阻塞边是不是真的、有没有该合并或该拆的。在你批准之前，什么都不会到达 tracker，而那场考问正是该反驳的地方。

## 阻塞边

这些边是这份产物的要点。它们以两种方式工作，取决于 tracker：

| Tracker | 边在哪 | 你怎么处理它们 |
| --- | --- | --- |
| 本地 markdown | 在 `.scratch/<feature>/issues/<NN>-<slug>.md` 每个工单一文件的文字里，按阻塞者优先编号 | 从上到下，手工 |
| 真实 tracker（GitHub、Linear） | 原生阻塞链接，或 tracker 支持时的子 issue | 任何阻塞项都完成的工单就在**前沿**上，可以领取 |

无论哪种，边都活在工单里。tracker 只决定是否有东西能并行对它们采取行动。`to-tickets` 产出产物；运行它（一次一个会话，或者一支舰队）是你的工作，不是 skill 的。

## 大范围重构的例外

有一种形状打破了 tracer-bullet 规则。**大范围重构**是一个单一的机械改动（重命名一列、重定义一个共享符号），它的**影响范围**覆盖整个代码库。一次编辑破坏成千上万个调用点，所以没有任何垂直切片能绿着落地。

`to-tickets` 改为把它排成**扩展－收缩**：

- **扩展**：在旧形式旁边加上新形式，这样什么都不破。
- **迁移**：按影响范围定尺寸的批次把调用点搬过去（按包、按目录），每批一张工单，每张都被扩展阻塞。因为旧形式还在，CI 保持绿。
- **收缩**：一旦没有调用方剩下，删掉旧形式，放在一张被每个迁移批次阻塞的工单里。

在连批次都无法单独保持绿的地方，它们共享一条集成分支，并全部阻塞最后一张集成与验证工单。CI 只需在那张工单上是绿的。

## 常见问题

**一个三行的改动它产出了十二张工单。**

过度拆分是关于这个 skill 报告最多的问题，很多用户都遇到。[模型](https://www.aihero.dev/ai-coding-dictionary/model)默认拆成原子单元，丢掉了让它们有意义的分组。考问那一步就是你修它的地方。让它合并工单，它就会合并。还有一个下限。如果整个改动装得进一个上下文窗口，你根本不需要这个 skill。直接去 [implement](https://aihero.dev/skills-implement)。

**工单层出来了：schema 全在一张，API 全在另一张。**

这正是垂直切片规则要防的失败，而 skill 有时仍会产出它。在考问那一步抓住它，每张工单问一个问题：这个做完我能演示什么？没有答案的工单就是一个水平切片。有些人因此给每张工单加一行 "demo 路径"，报告说这会把模型推向垂直切片。

**在 GitHub 上工单没有被创建成规格 issue 的子 issue。**

这被跨十几次运行、几个模型报告过，[最完整的是 issue #554](https://github.com/mattpocock/skills/issues/554)。已修复：`to-tickets` 现在把每张工单做成它来源 issue 的子 issue，GitHub tracker 模板给出命令（`gh issue create --parent <n>`，`gh` 2.94+）。重跑 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 来刷新较旧的 `docs/agents/issue-tracker.md`。

**"Blocked by" 被写进了 issue 正文，而不是真正的阻塞链接。**

这是同一类问题，[报告在 issue #513](https://github.com/mattpocock/skills/issues/513)，那里 agent 甚至声称 GitHub 根本没有原生阻塞关系。它有：`gh issue create --blocked-by 12,15`。因为 skill 先发布阻塞项，它们的编号在创建时总是已知的。正文文字本意是给没有原生边的 tracker 做后备，而不是默认。工单模板现在在边是原生的时候省略 `## Blocked by`。

**本地工单放哪？v1.1 的说明写的是根级 `tickets.md`。**

确实写过，那是个 bug。单个共享文件在并行 agent 写入时还造成了竞态。本地模式现在把每张工单写成 `.scratch/<feature-slug>/issues/<NN>-<slug>.md` 下的一个文件，按依赖顺序，与本地 tracker 模板已经描述的布局一致。`NN` 前缀是真正的工单 ID，所以 `/implement 03` 可用，不用重新敲一个长标题。

**它读我的规格时一直截断。**

一份非常大的规格可能超出 tracker issue 能干净返回的内容。没有本地副本可以退回，于是 agent 花[工具调用](https://www.aihero.dev/ai-coding-dictionary/tool-call)反复抓片段，永远读不完。不要在 `/to-spec` 和 `/to-tickets` 之间 [clear](https://www.aihero.dev/ai-coding-dictionary/clearing) 或 [compact](https://www.aihero.dev/ai-coding-dictionary/compaction)。在同一个上下文窗口里运行它们，agent 就永远不用把规格抓回来。

**验收标准没有评分作用：有些在工作开始前就通过了。**

模板要求写标准，却对它们能否失败只字未提，所以这会发生。三种形状反复出现：在某个基准 commit 上已经为真的标准、只有另一张工单的工作才能满足的标准、以及重述请求而非从产物推导出的标准。垂直切片能防住大部分，因为一个交付新行为的切片在基准 commit 上生来就会失败。手工检查仍然值得。对每条标准，说出能显示它为假的观察，并确认它在实现者开始的那个 commit 上失败。

**工单发布好了。我到底怎么运行它们？**

skill 停在产物处，没有自动调度模式。调度是手工的：看板，数出没有未解决阻塞项的工单，开那么多个 agent 会话。给每张工单一个全新的上下文，并在它们之间清空。[implement](https://aihero.dev/skills-implement) 在完成时不会可靠地关闭或勾选工单，无论 GitHub 还是本地 markdown，所以你自己更新工单状态。

## 见效的标志

- 每张工单都能回答 "这个做完我能演示什么？"，而且答案是行为，不是一层。
- 列表带编号回到你手里，每张上面有一行 "Blocked by"，然后才有任何东西被发布。
- 最上面那张工单没有阻塞项，可以立即开始。
- 工单正文里除了原型产出的片段，没有任何文件路径或行号。
- 每张工单读起来都像是一个全新会话能在你不在场时完成的东西。
- 预重构（如果有）排在顺序的最前面，而不是混在特性工单里。

## 它在流程中的位置

`to-tickets` 是主构建链中的一步：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

上游是 [to-spec](https://aihero.dev/skills-to-spec)，它交给你一份敲定好的规格来切。两者保持在同一个上下文窗口里，中间不要 clear。下游是 [implement](https://aihero.dev/skills-implement)，它每个新会话构建一张工单，用 [tdd](https://aihero.dev/skills-tdd) 驱动测试，以 [code-review](https://aihero.dev/skills-code-review) 收尾。[implement-spec](https://aihero.dev/skills-implement-spec) 是另一条下行路线，它把同样的阻塞边读成任务图，在一条集成分支上并行构建每张就绪工单。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
