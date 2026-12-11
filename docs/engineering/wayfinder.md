## 它做什么

`wayfinder` 接住一项大到单个 agent [会话](https://www.aihero.dev/ai-coding-dictionary/session)装不下的 effort。这是一个你能说出**目的地**、却还看不清路线的想法。Wayfinder 把它绘成你 issue tracker 上一张由**决策工单**构成的共享**总览图**，然后一张一张解决工单，直到路线清晰。

它只规划、不构建。每张工单问一个问题，答案是一个决定，而不是构建的一片切片。当在有人构建那个东西之前，再没有什么要决定时，总览图就完成了。这条规则把 wayfinder 工单和普通实现[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)分开，而它正是 agent 最常违反的规则。当图清空时，wayfinder 交接出去，不会继续进入代码。

## 何时使用

你通过输入 `/wayfinder` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自己使用它。

它是这套流程里最重的一个，所以触发条件很窄。这项 effort 必须大到超过单个 agent 会话能容纳的，而且到目的地的路线必须不清楚。分野在会话数：`/grill-with-docs` 用于单会话规划，`/wayfinder` 用于多会话规划。

| 你面前是什么 | 该跑什么 |
| --- | --- |
| 一个范围明确、能一坐敲定的特性 | [grill-me](https://aihero.dev/skills-grill-me)，有代码库时用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 一个绿地项目，或一个跨很多会话、路线仍不清楚的构建 | `/wayfinder` |
| 一场决定已经做完的线程 | [to-spec](https://aihero.dev/skills-to-spec)：直接跳过总览图 |
| 一张已清空的 wayfinder 总览图 | [to-spec](https://aihero.dev/skills-to-spec)，然后 [to-tickets](https://aihero.dev/skills-to-tickets) 和 [implement](https://aihero.dev/skills-implement) |
| 一个已经长得太大的现有会话 | 说 "hand off to `/wayfinder`"（[handoff](https://aihero.dev/skills-handoff) 既能桥接进总览图，也能桥接出来） |

绿地不是必要条件。人们也常规地在遗留和半成品代码库上用 wayfinder，而且在那种地方它可能更有用，因为很多迷雾是 "这里现在已经什么是真的"，而不是 "我们该做什么"。

## 前置条件

总览图及其工单位于仓库的 issue tracker 上，所以 wayfinder 需要 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 做的 tracker 设置。那一步写一个 "Wayfinding operations" 段。那段描述如何在 GitHub、GitLab 或本地 markdown 上表达总览图、它的子工单、阻塞边和前沿查询。Wayfinder 通过你 `CLAUDE.md` / `AGENTS.md` 里的指针找到那份文档，而不是固定路径。没有配置 tracker 时，它退回本地 markdown 文件。

tracker 做着真正的工作。它的原生阻塞链接在 tracker 自己的 UI 里显示前沿。在一个没有原生依赖链接的 tracker 上（比如自托管 Gitea），wayfinder 从总览图文字里推断阻塞项。那能用，但你必须更仔细地监督它。

## 总览图、迷雾与前沿

**总览图**是单个标了 `wayfinder:map` 的 issue，它的工单是子 issue。它是一份**索引，不是存储**。一个决定只活在一个地方，也就是它的工单里，而总览图只给一行摘要和一个链接。一个会话以低分辨率加载总览图，需要时才打开单张工单。这让总览图能持续长大，而不必每个会话都加载它的全部历史。

总览图有四段：

- **目的地**。这张图结束时是什么样。你在任何工单存在之前先说出它，因为目的地固定了你衡量每张工单的范围。
- **迄今的决定**。每张已关闭工单一行，每行带一个指向细节所在之处的链接。
- **尚未指定**。这是**战争迷雾**：你能说出它要来、却还不能精确表述的决定。区分迷雾和工单的测试是，你现在能不能精确*陈述*这个问题，而不是能不能回答它。当你解决一张工单时，它前面的迷雾就散了，你现在能指定的任何东西都毕业成一张新工单。
- **范围外**。超出目的地的范围。迷雾只*朝*目的地聚集，所以范围外的工作保持关闭，永不毕业。

**前沿**是可领取、未阻塞、未认领工单的集合（已知世界的边缘）。一个会话在做任何工作前，先把一张工单指派给自己来认领它。被指派人*就是*认领，所以并发会话会跳过那张工单。会话按名字引用工单，绝不用一个光秃秃的 `#42`，因为一墙 issue 编号在叙述里很难读。

## 四种决策工单类型

每张工单带一个 `wayfinder:<type>` 标签。每张工单要么是 **[HITL](https://www.aihero.dev/ai-coding-dictionary/human-in-the-loop)**（和一个能为自己说话的人一起做），要么是 **[AFK](https://www.aihero.dev/ai-coding-dictionary/afk)**（由 agent 独自驱动）。HITL 工单只能通过现场交流解决。一个 agent 回答自己的[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 问题，就已经破坏了它。

| 类型 | 模式 | 何时使用 | 由谁解决 |
| --- | --- | --- | --- |
| `grilling` | HITL | 默认。问题靠谈论就能解决。 | [grilling](https://aihero.dev/skills-grilling) 加 [domain-modeling](https://aihero.dev/skills-domain-modeling)，在一个新会话里 |
| `prototype` | HITL | "这该长什么样" 或 "这该如何表现"：靠谈论解决不了的问题。 | [prototype](https://aihero.dev/skills-prototype)，工单上带一个指向建成产物的链接 |
| `research` | AFK | 工作目录之外的一个事实正阻塞某个决定。 | 一个 [research](https://aihero.dev/skills-research) [子 agent](https://www.aihero.dev/ai-coding-dictionary/subagent)，在你制图时启动，在 `research/<name>` 分支上并行运行 |
| `task` | 两者皆可 | 没什么要决定的，但手工工作阻塞了一个决定，比如开通访问、注册一个服务、或搬数据以便看清它的形状。 | 能自己做就由 agent 独自做，否则给那个人一份精确的清单 |

`task` 是唯一*做*而不是决定的类型。它属于总览图，只是因为它解除对一个决定的阻塞，绝不是因为它交付了目的地的一部分。这个类型在实践中出错最多。agent 把它读成一个实现步骤，开始在总览图里写产品代码。

Research 是*每个会话一张工单*的唯一例外。

## 常见问题

**它和 `/grill-with-docs` 有什么不同？我该从哪个开始？**

会话数，不是项目规模。`/grill-with-docs` 是单会话规划；wayfinder 是多会话规划。如果你能在一场对话里装下整件事，grilling 更便宜也更好，而 wayfinder 对那种情形更慢更密集。社区的简写是 wayfinder 只在工作装不进单个会话时才有意义。这是 wayfinder 被问得远最多的问题。人们一直问，是因为 skill 描述没告诉你自己的任务落在那条线的哪一边。你必须自己判断会话数。

**它问 "目的地" 时，是指这个会话的结束还是一切的结束？**

整张图的结束，不只是第一个会话。那个问题读起来有歧义，但 wayfinder 按定义是多会话工具，所以一个会话范围的答案永远说不通。典型的目的地是一份要交接出去的[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、一个要在规划开始前锁定的决定、一个概念验证，或者一次就地改动比如数据迁移。

**图清空了。wayfinder 不是已经写了规格、做了工单吗？为什么我还需要 `/to-spec` 和 `/to-tickets`？**

没有。Wayfinder 的工单是决策工单，到图关闭时它们也都关闭了。剩下的是一张满是链接决定的图，那不是构建计划。[to-spec](https://aihero.dev/skills-to-spec) 把那些链接决定收拢成一份规格（`/to-spec #<map_issue>`），[to-tickets](https://aihero.dev/skills-to-tickets) 把那规格切成 tracer-bullet 的实现工单。如果你把图直接输进 [implement](https://aihero.dev/skills-implement)，你就跳过了收拢，丢掉了链接的细节。只有当 effort 结果很小，才直接去实现。有些人跑那条更短的流水线，报告说能用。多出来的两步给了你一份评审者或同事能读的明确规格，当你不是一个人干活时，这更重要。

**我的 agent 在一场 wayfinder 会话中途开始写生产代码了。**

这是关于这个 skill 报告最多的失败，而 skill 里一个真实的缺口导致了它。你可以在图的 **Notes** 里覆盖 wayfinder "只规划、不做" 的默认值。但 Notes 是 agent 写的，于是约束和它的豁免住在被约束的 agent 所拥有的文件里。一位用户看着 agent 把 "这张图携带执行" 写进自己的 Notes。在后面的会话里，agent 把那行读成许可，在一个线上服务器上构建。skill 对 "我指的是默认" 没有硬性停止。在它加上之前，读任何不是你自己制图的图上的 Notes，把实现放在分开的会话里，并把任何看起来像构建切片的 `wayfinder:task` 当作类型写错。

**我制了 27 张工单，到第十三张时，剩下的都说不通了。**

这个问题逐字来自一份用户报告，其他人也报告同样的结果。默认地，wayfinder 做全面规划。当后面的工单建立在前面工单推翻的假设上时，图就落进了批评者指责这个 skill 的瀑布陷阱。两件事有帮助。第一，把图限定在一个有边界的目的地上，而不是整个产品。用户报告限定在一个明确 epic 上的图，表现比蔓延的 "实现 V1" 更好。目标是交付小增量，不是规划一个非常大的东西。第二，激进地做 [prototype](https://www.aihero.dev/ai-coding-dictionary/prototyping)。路线保持最新，因为廉价的具体产物会在实现依赖不确定性之前暴露它。Wayfinder 是 "prototypemaxxing"，不是 "planmaxxing"。

**我能并行处理几张工单吗？**

前沿告诉你能领哪些工单，阻塞边让并行工作在纸面上安全。实践中，一次一张是更安全的默认。如果你同时处理两张 grilling 工单，一个会话可能问你一个你刚在另一个会话里回答过的问题，因为两个会话不共享[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。原型工单也有一个已知缺口。一位用户报告一个 agent 建了三个 UI 变体、自己选了一个、然后关了工单。那个选择是你的，skill 还没足够清楚地说这一点。如果你确实并行跑工单，先自己审依赖图。

**我必须用 GitHub Issues 吗？**

不用。任何 issue tracker 都行。GitHub 支持最好，因为它的原生子 issue 和阻塞关系让前沿无需打开总览图就可见。人们也用 GitLab、Linear、Jira 和本地 markdown。有两个提醒。在一个没有原生阻塞的 tracker 上，wayfinder 从文字推断依赖图，你必须手工纠正它。本地 markdown 把产物放进你的仓库，这不推荐，因为存在仓库里的材料往往会意外地留存下来。开源维护者碰到相反的问题（公开 tracker 塞满 agent 生成的规划工单），于是常常还是选本地 markdown。

**grilling 让人筋疲力尽。每个问题都三段长。**

这是关于 wayfinder 最尖锐的未解抱怨，还没人修。一位用户这样拆解：冗长本身造成决定疲劳，而长度掩盖了 *agent 为什么问这个问题*，于是随着图增长，你丢掉了决定与决定之间的链条。那种冗长看起来是当前[模型](https://www.aihero.dev/ai-coding-dictionary/model)集合的属性，而不是 skill 的。用户尝试两种缓解：更低的[推理投入](https://www.aihero.dev/ai-coding-dictionary/effort)，以及在你全局 `CLAUDE.md` 里放一条平实语言的指令。但这里反正要你费力思考。Wayfinder 要求你大量思考，那是它目的的大半，不是缺陷。

**我已经关闭的一个决定后来证明是错的。我要改旧工单还是建一张新的？**

没有官方指导，而 agent 的默认做法没有帮助。它倾向于围绕那个坏决定设计，而不是挑战它，所以你必须自己引导。有效做法是直白地告诉 wayfinder 什么变了。它随后更新总览图、修订受影响的工单、并在已关闭的那些上评论。你能从图进行中的范围变化里恢复。但如果你*设计*了一张图就是要它变，那是范围错了的信号。

**`decision-mapping` 去哪了？**

就是这个 skill。v1.1 把它改名为 `wayfinder`，你用 `/wayfinder` 调用它。"Decision map" 是行话，而且也不准确，因为四种工单类型里只有一种本身就是决定。新名字给了这个 skill 一套一致的词汇（destination、fog of war、frontier、the map），而不是在一个自造术语之上再叠一个。这个单元保留了 "decision" 这个词：一张 wayfinder 工单是一个**决策工单**，这样人们不会把它读成实现工单。

## 见效的标志

- 目的地在一张工单存在之前就被写下并达成一致。
- 每张未关闭的工单读起来都是一个问句。任何读成 "构建 X" 的工单，要么类型写错了，要么属于图的下游。
- 你能看着 tracker 就看出哪些工单可领取，而不用打开总览图，因为原生阻塞显示前沿。
- 一个会话解决一张工单，把答案作为解决评论贴出，关闭它，并在总览图的 *Decisions so far* 里加一行。然后它停下。
- **尚未指定**随时间缩小。当迷雾毕业成工单时，它离开那一节，不会同时出现在两个地方。
- 当开场那遍广度优先的 grilling 完全没找到迷雾时，skill 停下并告诉你这项 effort 小到可以跳过总览图。
- 完成总览图的那个会话把你导向一份规格，而不是一个 pull request。

## 它在流程中的位置

`wayfinder` 是一个**情境性入口**，不是默认起点。大多数工作仍然始于那个由 grilling 主导的想法 → 交付链。当想法大到一场会话装不下时，你用 wayfinder。它在 [to-spec](https://aihero.dev/skills-to-spec) 处重新汇入那条链，因为一张清空的图交接出去，不构建。

大部分工作发生在 wayfinder 调度的其他 skill 里。[grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 解决默认类型的工单，[prototype](https://aihero.dev/skills-prototype) 解决靠谈论解决不了的工单，[research](https://aihero.dev/skills-research) 作为子 agent 运行，让它的阅读不进入你的会话。[handoff](https://aihero.dev/skills-handoff) 把工作移进移出：从一场长得太大的对话移进总览图，以及当会话中途出现支线任务时移出总览图。其他任何情况，[ask-matt](https://aihero.dev/skills-ask-matt) 在整个集合里为你指路。
