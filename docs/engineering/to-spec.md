## 它做什么

`to-spec` 把你刚刚进行的对话变成一份**[规格](https://www.aihero.dev/ai-coding-dictionary/spec)**，并作为单个 issue 发布到你的 issue tracker。

它不对你访谈。当你使用它时，决策已经做完了。所以它综合已知的东西（来自线程、代码库、你的 `GLOSSARY.md` 和 ADR），不开启新一轮提问。规格记录的是你已经做出的决定。它不是做新决定的地方。

## 何时使用

你通过输入 `/to-spec` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自己使用它。

当构建规模大到单个 agent [会话](https://www.aihero.dev/ai-coding-dictionary/session)装不下、必须拆成几个会话时，就使用它。这就是全部的触发条件：

| 你所处的位置 | 该跑什么 |
| --- | --- |
| 你还没决定任何事 | 先 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 已决定，且工作装得进一个[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window) | [implement](https://aihero.dev/skills-implement)：跳过规格 |
| 已决定，且工作跨多个会话 | `/to-spec`，然后 [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一张 [wayfinder](https://aihero.dev/skills-wayfinder) 总览图已清空 | `/to-spec #<map_issue>` |

## 前置条件

`to-spec` 把规格作为 issue 发布，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先在仓库里配置好一个 tracker 和分流标签词汇表。任何一种 tracker 都行：真实的 tracker 比如 GitHub，或者 `.scratch/` 下的本地 Markdown 文件，后者无需额外设置。

## 规格是一份决策记录

规格的存在是因为上下文窗口会结束。你在 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 中敲定了很多东西：解决方案的形状、你争论过的选择、以及你刻意拒绝的东西。所有这些都在一段你即将清空的对话里。规格把它留住。

所以规格不验证也不决定任何东西。它用你项目自己的词汇记录你决定的东西，让一个全新会话不用你再解释就能接手工作。如果规格陈述了你从没说过的事，那是一个缺陷。

## 先写接缝，再写其余

在写任何东西之前，`to-spec` 先勾画出这个特性将被测试的**接缝**，并和你核对。它偏好已有的接缝而不是新的，并选取它能找到的最高接缝。一次改动理想的接缝数是一条。

其他 skill 稍后会用这些约定好的接缝。[tdd](https://aihero.dev/skills-tdd) 只在事先约定的接缝上工作。[code-review](https://aihero.dev/skills-code-review) 对照规格审查 diff，所以一条没人约定过的接缝会作为评审发现浮现出来。两处连接都经过这份文档。这就是为什么你应该在这里认真对待接缝对话，而不要把它留到实现阶段。

## 常见问题

**`/writing-great-skills` 去哪了？**

就是这个 skill，在 v1.1 改了名。现在 "Spec" 是通篇使用的唯一术语，旧的 `to-prd` 标识不再有效，所以用新名字重新安装。旧词汇被 *spec* 和 *tickets* 这一对取代。规格是终点，[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)是把它切开的手段。如果你改变方向，删掉未完成的工单，保留规格。

**为什么规格拿到 `ready-for-agent` 标签？我不想让 agent 照着它实现。**

这个标签的意思是 "无需进一步分流"：这份文档完整到 agent 可以照着干活。它标记的是一份输入，不是一张工单。但轮询 `ready-for-agent` 的 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) agent 看不出这个区别。它们会试图在一次运行里构建整份规格，而不是去领取切好的工单。这是这个 skill 报告最多的问题。在它改变之前，在你的 AFK agent 提示词里明确排除父规格，或者在 `/to-tickets` 运行后去掉这个标签。

**为什么不直接从 grilling 到 `/to-tickets`，跳过规格？**

很多时候就应该这样。规格只在多会话的工作上才值它那一步。它的价值在于工单可丢弃而规格不可。每张工单都按一个全新的上下文窗口来定尺寸，然后被删除或关闭，而规格留下来作为唯一记录它们背后推理的地方。在单会话的改动上，这什么也带不来，你还多付了一次综合步骤的代价，而[模型](https://www.aihero.dev/ai-coding-dictionary/model)在其中可能漂移。直接从 grilling 到 `/implement`。

**我刚完成一张 wayfinder 总览图。该喂给它什么？**

给它主图 issue，也就是 `/to-spec #<map_issue>`，而不是那些单独的决策工单。[wayfinder](https://aihero.dev/skills-wayfinder) 产出的是散布在一张图上的决策，而不是可交付物。`to-spec` 把它们收拢成一份你可以照着构建的文档。如果你把图直接输进 `/implement`，就丢了这一步。

**规格是给我看的，还是只给 agent 看的？**

主要给 agent 看，读起来也是这样：完整、密集、满是引用。读一读接缝和范围外章节。在这两处，错误的决定现在抓住最便宜，以后发现最昂贵。人们确实抱怨通读全文，而且没有摘要模式。但如果规格让你意外，那是 grilling 太浅了，不是规格太长。

**工单开始后，我要把规格冻起来，还是让 agent 重写它？**

没有什么让它保持同步。实际上它是那一刻你所知的快照，实现第一次教会你东西时它就过时了。工作交付后把它当作可丢弃的。你的 `GLOSSARY.md` 和 ADR 才是为长久保留而写的文件。如果你在实现中学到某样应该长久保留的东西，放到那里，而不是放进一份被编辑过的规格。

**我的工作是重构或者模块边界，不是一个特性。模板合适吗？**

不太合适，这是一个已知局限。模板严重依赖用户故事，而用户故事不适合架构工作。你最终会在一些实际上是关于接口和不变量的决策周围，写出没人要的故事。改用 implementation-decisions 和 testing-decisions 章节。把持久的架构决策通过 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 记录成 ADR，而不是写在规格里。

**它会检查 tracker 里有没有相关工作，或引用它遵守的 ADR 吗？**

都不会。它会读取并遵守它所触及领域的 ADR，但不会链接它们。它在写之前也不会搜索 tracker 里有没有重叠的 issue，所以一份规格可能重复别人已经提交的工作，而没有任何东西提醒你。如果那个领域很热闹，先自己搜一下 tracker。

**`/to-tickets` 读不了我的规格：它一直在截断。**

tracker 的 issue 可能不会完整返回一份非常大的规格，而且没有本地副本可以替代。要修这个，在 `/to-spec` 和 `/to-tickets` 之间不要 [clear](https://www.aihero.dev/ai-coding-dictionary/clearing) 或 [compact](https://www.aihero.dev/ai-coding-dictionary/compaction)。在同一个窗口里运行它们，`/to-tickets` 就永远不必再去抓规格。

## 见效的标志

- 它开始写，而不是问你新一轮问题。
- 它在写之前把接缝展示给你，并提议尽可能少的接缝。
- 它用的是你项目的名词，而不是泛泛的产品管理套话。
- 你记得里面每一个决定都是你做的。它没有为了填某个章节而发明东西。
- 范围外章节列的是真实的东西。你拒绝掉的东西通常是整页里最有用的一行。

## 它在流程中的位置

`to-spec` 是主构建链中的一步，但只在多会话那条分支上：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

上游，[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 做出这个 skill 只负责记录的决策，一张完成的 [wayfinder](https://aihero.dev/skills-wayfinder) 总览图也在这里接入链条。下游，[to-tickets](https://aihero.dev/skills-to-tickets) 把规格切成 tracer-bullet 工单，交给 [implement](https://aihero.dev/skills-implement) 去构建。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
