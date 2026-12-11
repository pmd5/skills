## 它做什么

`grill-with-docs` 围绕一份计划或设计对你访谈，直到你和 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 对它有了共同的理解，并在此过程中把词汇和艰难的决定写进你的仓库。它和 [grill-me](https://aihero.dev/skills-grill-me) 跑的是同一场访谈（一轮问题，然后等待，再下一轮），只是对准了一个代码库。

它是[**有状态的**](https://www.aihero.dev/ai-coding-dictionary/stateful)。其他每个 grilling skill 都把[会话](https://www.aihero.dev/ai-coding-dictionary/session)留在你脑子里；这一个在磁盘上留下文件。当一个术语被敲定，skill 立刻把它写进 `GLOSSARY.md`，而不是最后批量写。当一个决定通过三道关卡，skill 把它写成一条 ADR。这就是全部区别，它也带来了人们使用这个 skill 时的大部分麻烦。产物是真实仓库里的真实文件，所以它们可能在你以为有的时候缺失，也可能在多人同时写的时候发生漂移。

## 何时使用

你通过输入 `/grill-with-docs` 来调用它；agent 不会自己使用它。

在一个改动刚开始时、在仓库里使用，此时计划仍然模糊、指称那件事的词还没定下来。它是单会话的工具。该用哪个 grilling skill 取决于你面前是什么：

| 你拥有什么 | 使用 |
| --- | --- |
| 你根本不在工作目录里工作 | [grill-me](https://aihero.dev/skills-grill-me) |
| 一个仓库，和一个能在一场会话里敲定的改动 | `grill-with-docs` |
| 一项大到一场会话装不下的工作（绿地构建、一个大特性） | [wayfinder](https://aihero.dev/skills-wayfinder) |
| 一个完全没有领域文档的仓库，也没有具体特性想法 | `grill-with-docs`，对准仓库而不是某个改动 |
| 一个卡在别人脑子里某个知识上的决定 | [to-questionnaire](https://aihero.dev/skills-to-questionnaire) |

wayfinder 的分野归结为会话数：`/grill-with-docs` 用于单会话规划，`/wayfinder` 用于多会话规划。

## 前置条件

这个 skill 要写进你的仓库，所以你需要在一个写入安全的地方。敲定的术语进根目录的 `GLOSSARY.md` 词汇表，如果根目录有 `GLOSSARY-MAP.md` 把仓库标成多上下文，则进相关上下文的 `GLOSSARY.md`。决定进 `docs/adr/`。skill 只在需要时才创建这两者。在第一个术语或决定敲定之前，什么都不存在，所以你无需提前设置任何东西。

它还需要另外两个 skill 在场，因为它自己的 `SKILL.md` 是一行委派。[grilling](https://aihero.dev/skills-grilling) 提供访谈，[domain-modeling](https://aihero.dev/skills-domain-modeling) 提供写作。只安装 `grill-with-docs` 会得到一个不工作的 skill。

## 留下的痕迹

一场会话产出三样东西，它们并不平等。

| 敲定了什么 | 落在哪里 |
| --- | --- |
| 一个术语：项目自己对某件事的叫法 | `GLOSSARY.md`，内联，敲定的当下 |
| 一个难以逆转、缺少上下文会令人意外、且是真实取舍的决定 | `docs/adr/` 下的一条 ADR |
| 其他所有你决定的东西 | 对话里，别无他处 |

第三行是最容易让人栽跟头的一行。`GLOSSARY.md` 只是词汇表。它不含实现细节、不含[规格](https://www.aihero.dev/ai-coding-dictionary/spec)，也不含草稿笔记。一条 ADR 需要同时满足三个条件，所以大多数决定都不合格，大多数会话一条 ADR 都不产出。一场会话产出了更清晰的词汇表、零条 ADR，是按设计在运行，但这意味着你们约定的大部分东西只存在于约定它们的那个[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)里。把同一段对话交给 [to-spec](https://aihero.dev/skills-to-spec)，而不是 [清空](https://www.aihero.dev/ai-coding-dictionary/clearing)它。

词汇表是主要产物。这个 skill 构建领域语言：项目自己的词，约定一次，这样你、agent 和同事都不必再把它们推演一遍。并非所有人都同意这能改善 agent 的表现。最强烈的反对意见是，一个术语和它的平实英语解释从[模型](https://www.aihero.dev/ai-coding-dictionary/model)那里得到相同的结果，而词汇主要是缩短了共享它的那些人之间的沟通。按这种看法，词汇表仍然有价值，但价值归了人。

## 常见问题

**我该用这个还是 `/wayfinder`？**

范围决定。能用一场会话敲定的，用这个；工作大到一场会话装不下时，用 [wayfinder](https://aihero.dev/skills-wayfinder)，它先把工作绘成一张决策[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)的图。wayfinder 更慢、更密集，在一个范围明确的特性上去够它是常见的错误。它不取代这个 skill，而且它可以为图中适合单会话的部分启动一场 grilling 会话。

**它跑了，但没有 `GLOSSARY.md`，也没有 ADR 出现。**

有两个已知原因。第一是什么都不合格。ADR 需要三道关卡都过，而一场关于某个没有新词汇的改动的会话，没有东西可写。第二个是真 bug。当这个 skill 在另一层编排内部运行时（规格驱动开发的包装器、多 agent 框架、一条把它当作别人流水线中一步来调用的规则），用户报告写文件那一半静默地没发生，而访谈照常运行。这个 bug 已被登记，尚未修复。如果你处在这种设置里，在相信会话输出之前先检查工作目录。

**它一次问了所有问题，没有推荐，也没提 `GLOSSARY.md`。**

那是 skill 没能加载它的两个依赖。因为 `SKILL.md` 是一行委派，一个没接上 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 的 agent 会凭猜测理解 grilling 是什么，于是你得到一次所有问题同时抛出、毫无结构的提问。部分加载更让人困惑。`grilling` 加载了、`domain-modeling` 没有，你会得到一场不错的访谈却没有任何痕迹。它多常发生取决于模型和[投入](https://www.aihero.dev/ai-coding-dictionary/effort)级别，而且这是这个 skill 报告最多的问题。如果你怀疑这一点，直接问 agent 它加载了哪些 skill。

**我其他那些决定都去哪了？**

只进了对话。这是关于这个 skill 最严重的未解决抱怨。词汇表不是规格，大多数答案挣不到一条 ADR，也没有任何记录把每个敲定的答案链接到一份规格、一张工单和一个测试。后续的步骤会把精确的答案（排序保证、否定需求、数值默认值）软化成更弱的文字，结果可能看起来完整，却丢掉了你决定的那个东西。目前，保留会话并把它直接喂给 [to-spec](https://aihero.dev/skills-to-spec)。然后对照你自己的答案重读规格，而不是假定它抓住了它们。

**我能把它指向一个完全没有文档的现有仓库吗？**

可以。对于一个没有 ADR、没有领域语言、没有设计原则的代码库，这就是对的 skill：调用它并说 "帮我把我的仓库文档化"。用户常常把它和 [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 搭配，用来构建或修复 `GLOSSARY.md`。预期要去掌舵。它读代码并就它发现的东西问你，由你决定代码库里现有的哪些词是对的。

**会话结束时我该做什么？**

这个 skill 的结束语往往是开放式的，这是一个已知问题。在主流程里，答案是在同一段对话中走向 [to-spec](https://aihero.dev/skills-to-spec)。如果改动小到可以立即构建，就直接去 [implement](https://aihero.dev/skills-implement)。

**为什么叫这个名字？**

没有人对这个名字满意。有一个开放的提议想把它改名为 `grill-domain-model`，那更准确地描述行为。这件事没有进展。如果某天真改了名，文档页会跟着移动，URL 也会变。

## 见效的标志

- `GLOSSARY.md` 在会话*过程中*一个术语一个术语地变化，而不是最后一次性出现。
- 词汇表读起来是纯粹的词汇（你项目的词，配上紧凑的定义），不含实现细节或规格式的文字。
- 代码库能回答的问题，通过读代码来回答，而不是来问你。
- 你得到的 ADR 很少或没有，而得到的那些都是你不想再争论一遍的决定。
- 它会因为你用了一个词而质疑你，因为你现有的词汇表对它的定义不同。

## 它在流程中的位置

`grill-with-docs` 是主构建链的开端：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

它在任何东西被写成规格之前。它产出共同的理解和敲定的词汇，[to-spec](https://aihero.dev/skills-to-spec) 随后在你不再被访谈的情况下把它们综合起来。它最亲近的邻居是 [grill-me](https://aihero.dev/skills-grill-me)（同一场访谈，没有仓库、没有文件）和 [domain-modeling](https://aihero.dev/skills-domain-modeling)（它所驱动的词汇表与 ADR 纪律）；两者都用 [grilling](https://aihero.dev/skills-grilling) 这个原语来做访谈。在它上游，[wayfinder](https://aihero.dev/skills-wayfinder) 为一场会话装不下的工作绘图，并可以把图中一部分交回给它。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
