## 它做什么

`implement-spec` 接住一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec)和它的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)，在一次运行里把整件事落地。担任编排的[agent](https://www.aihero.dev/ai-coding-dictionary/agent)把每张工单交给一个在自己 git worktree 里工作的实现者[子 agent](https://www.aihero.dev/ai-coding-dictionary/subagent)，把每条完成的分支合并进一条单一的**集成分支**，对结果运行 [code-review](https://aihero.dev/skills-code-review)，并解决掉工单。

它把工单当成一张**任务图**来读，而不是一份清单。阻塞边决定什么可以开始，所以在任一时刻都存在一个**前沿**：由那些阻塞项都已落地的工单构成，前沿上的每张工单同时运行。这就是和逐张处理工单的区别。图的形状决定节奏，而不是工单在 tracker 上的顺序。

## 何时使用

你通过输入 `/implement-spec` 来调用它；agent 不会自己使用它。

| 你的处境 | 使用 |
| --- | --- |
| 一份规格，拆成了带阻塞边的工单，你想在一次运行里全部落地 | `/implement-spec` |
| 一次一张工单，在你自己的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)里，工单之间[清空](https://www.aihero.dev/ai-coding-dictionary/clearing) | [implement](https://aihero.dev/skills-implement) |
| 一份还没拆成工单的规格 | 先 [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一小块工作，没什么真正的图可言 | 直接用 [implement](https://aihero.dev/skills-implement) |

## 前置条件

- **一个 issue tracker。** skill 从 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置的 tracker 读取工单并在其上解决工单。如果没配置过，它会停下并告诉你先跑那个，而不是猜测。
- **带阻塞边的工单**，就像 [to-tickets](https://aihero.dev/skills-to-tickets) 写的那样。没有边，图就是平的，所有工单同时开始。
- **一个能在后台运行子 agent、并给每个子 agent 一个 git worktree 的[框架](https://www.aihero.dev/ai-coding-dictionary/harness)。** 这个 skill 的存在就是为了同时跑工单，所以在一个一次只跑一个子 agent 的框架上，它只是一个更慢的 `implement`。

## 集成分支

一切都落在一条分支上。每个实现者：

1. 在开始前确认自己的 worktree 基于集成分支，
2. 用 [tdd](https://aihero.dev/skills-tdd) 构建它的工单，一片一片地红绿推进，
3. 在报告完成前把集成分支的顶端合并进自己的分支，这样落地它就是一次快进。

有没有 PR 由 tracker 决定。如果你的 tracker 通过 PR 关闭工作，或者你要求了 PR，skill 在第一次合并后开一个草稿 PR。结束时它重写 PR 正文，把 code review 的报告作为评论贴到 PR 上，并标记为就绪。否则，运行停在集成分支上，每张工单按你的 tracker 关闭工作的方式被解决，这对一个本地 markdown tracker 是完全离线可行的。

实现者通过[上下文指针](https://www.aihero.dev/ai-coding-dictionary/context-pointer)（规格、工单、共享的探索笔记、更早的 commit）与编排者交流，而不是粘贴摘要。这让每个子 agent 的提示词保持小，也为编排者的窗口留出空间装那张图。

## 常见问题

**这和我自己对每张工单跑 `/implement` 有什么不同？**

这正是这个 skill 存在要回答的问题。在它发布之前，人们一直在造自己的版本，一位用户这样描述需求：他们想要 "子 agent 实现工单"，而不是 "逐张地新建会话、告诉它们一张一张实现，而一份规格可能有 5 张以上的工单"。用 `implement`，你是调度员：每张工单一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)，中间清空，自己跟踪哪些工单已经解除了阻塞。`implement-spec` 把这份工作交给一个编排会话。代价是你不再随着每张工单落地而读它的工作；你在最后审查集成分支。要启动一次运行，清空上下文并输入 `/implement-spec`，带一个指向规格的指针（一个 issue 号或文件路径）。对于一个没有真正图的小改动，跳过它，直接用 `implement`。

**它需要 GitHub 吗？我希望它停在分支上。**

不需要了，不再需要。一位喜欢 in-progress 版本的用户正是有这个抱怨："它最后会创建一个 PR，那需要一个像 GitHub 这样的在线仓库。我希望它能离线做同样的工作，停在所有工作都合并好的那条分支上。" 现在运行结束在集成分支上。只有当配置的 tracker 通过 PR 关闭工作、或者你要求一个 PR 时，才会开 PR，所以在本地 markdown tracker 上，运行以每张工单都被解决、工作都合并到分支上而结束。

**它的审查和修复循环跑了好几个小时，或者一直 "修" 那些还没构建的工单。**

这两种情况都发生在 `code-review` 在 skill 指定的那一点之外的任何地方运行时。它把代码和整份规格比较，所以只有在每张工单都落地之后才有意义。如果它在运行中途跑，每个还没构建的工单都会被读成失败。agent 于是构建那张工单，又触发另一轮审查。最后，skill 跑一次 `code-review` 并把每条发现发给一个修复子 agent，但它还没说在那次修复之后何时停。一位用户报告一个五张工单的特性 "审查和修复循环花了大约四个小时"。如果你看到第二轮宽泛的审查开始，告诉它改为对已修复的发现跑聚焦检查，然后停止。预期第一次审查会发现真问题。运行的输出是一份由审查补全的草稿，不是能直接交付的东西。

**它像 implement 那样驱动 tdd 吗？**

现在会，虽然一开始不会。跑 in-progress 版本的用户注意到 "实现者子 agent 没有继承 /tdd 指令"，所以当他们从一个工单扩展到一整份规格时，红绿就停了。现在每个实现者都用 `tdd` 构建它的工单。仍然没有一个像 `implement` 会话里那样由你交互式约定接缝的步骤，所以如果你要接缝被钉死，就在规格或工单里点名它们。

**两个并行运行的实现者在同一文件上撞车，或者给同一个东西起了不同的名字。**

worktree 不消除碰撞；它只是把碰撞推迟到合并时。从工单文字里写出的阻塞边，是对每张工单会碰哪些文件的猜测，而两张声称在 "代码库不同部分" 的工单，仍然共享一个消息目录、一个配置注册表或一个类型。每个实现者只看自己的工单和共享笔记，从看不到对方进行中的工作，于是一位用户的 web 工单和 mobile 工单都加了同一个字符串，一个叫 `blockedSince` 一个叫 `blockedOn`。当两个前沿工单碰到同一个共享文件时，要么在它们之间加一条阻塞边让它们一前一后跑，要么让探索笔记钉死每张工单要加的准确名字。

**被阻塞的工单永远不开始，即使它们的阻塞项已经合并了。**

这是 GitHub 上的一个已知问题。tracker 的 blocked-by 计数只在阻塞项*关闭*时下降，而工单通常在 PR 合并时关闭，那是运行的结尾。tracker 是起始那张图的正确来源，但在运行中途它是过时的。告诉编排者自己跟踪哪些工单已经合并进集成分支，并据此计算前沿。

**这取代 Sandcastle 或一个 AFK 脚本吗？**

不取代。人们问，是因为 skill 现在伸到了实现里："Sandcastle 还有意义吗？你们的 skill 现在好像也能处理实现了。" `implement-spec` 把一个 agent 放在一个框架会话内部负责编排，不需要基础设施，也让你能观看和引导。对于真正[脱手](https://www.aihero.dev/ai-coding-dictionary/afk)的工作，一个确定性的循环（[Sandcastle](https://github.com/mattpocock/sandcastle)、一个 shell 脚本、一个 CI 作业）更快、更便宜、更可靠，因为编排决定不由任何 agent 做出。

**一张工单的关键测试在它的 worktree 里被跳过了，而它报告说绿了。**

worktree 只装 git 跟踪的东西。读取被 gitignore 的 fixture、本地数据库或凭据的测试，在那里可能静默跳过。对于验证依赖未被跟踪材料的工单，告诉编排者改在主检出里跑它。

## 见效的标志

- 只要图允许，就有几个实现者同时运行，而不是一个接一个。
- 一张工单在它最后一个阻塞项落到集成分支上时就开始了，而不是等整个运行结束。
- 每张工单的轨迹都显示 `tdd` 在运行，代码之前先有失败测试。
- 合并进集成分支都是快进，不是冲突解决。
- 运行结束在一条分支上，每张工单都被解决，只有当你的 tracker 想要时才有一个 PR。

## 它在流程中的位置

`implement-spec` 是主链的构建步骤，作为逐张跑 [implement](https://aihero.dev/skills-implement) 的并行替代方案：

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

它的邻居是 [to-tickets](https://aihero.dev/skills-to-tickets)（声明它当作任务图读取的阻塞边）和 [code-review](https://aihero.dev/skills-code-review)（它在收尾前对集成分支运行）。当你不确定自己在哪个流程里时，[ask-matt](https://aihero.dev/skills-ask-matt) 是整个集合的路由器。
