## 它做什么

`implement` 构建已经决定好的工作。你把它指向一张[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)、一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec)，或者你刚在对话里达成的计划，它就写代码、在接缝处驱动 [tdd](https://aihero.dev/skills-tdd)、边走边做类型检查、最后运行 [code-review](https://aihero.dev/skills-code-review)，并提交到当前分支。

它从不重开计划。没有访谈、没有澄清轮次、没有提出不同的做法。上游敲定的一切就是输入，这个 skill 的全部工作就是把它变成一个 commit。这就是它和在一个全新的[agent](https://www.aihero.dev/ai-coding-dictionary/agent)里输入 "构建这个" 的区别，后者常常一边构建一边重新设计工作。

## 何时使用

你自己通过输入 `/implement` 来调用它；agent 不会自己使用它。它随附 `disable-model-invocation: true`，所以其他任何 skill 也不能调用它。凡是 [ask-matt](https://aihero.dev/skills-ask-matt) 或 [to-tickets](https://aihero.dev/skills-to-tickets) 说 "然后按工单 `/implement`"，那是给你的指令，不是 agent 会未经提示去做的事。

工作目前在哪，决定这是不是对的 skill：

| 工作…… | 使用 |
| --- | --- |
| tracker 上的一张工单 | `/implement #42`，每个[会话](https://www.aihero.dev/ai-coding-dictionary/session)一张工单，工单之间[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)上下文 |
| 一份规格，还没拆分，构建跨多个会话 | 先 [to-tickets](https://aihero.dev/skills-to-tickets)，再按工单 `/implement` |
| 一份规格，构建很小 | 直接对着规格 `/implement` |
| 只存在于你刚进行的对话里，而且仍然很小 | 就在同一个窗口里 `/implement` |
| 还没写在任何地方 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，如果没有代码库则用 [grill-me](https://aihero.dev/skills-grill-me) |
| 一个你想测试优先的具体行为，没有规格 | 直接用 [tdd](https://aihero.dev/skills-tdd) |
| 已经构建好，你想检查它 | 直接用 [code-review](https://aihero.dev/skills-code-review) |

同会话那种情形值得点名，因为 skill 自己的第一行没覆盖它。`SKILL.md` 说的是 "规格或工单"，这会推着[模型](https://www.aihero.dev/ai-coding-dictionary/model)去找一个并不存在的文件。如果计划只活在线程里，在调用时说明。

## 前置条件

`implement` 提交到你当前所在的分支。它不创建分支，也不问。开始前确认你在想让工作落上去的分支上。

如果工单来自 [to-tickets](https://aihero.dev/skills-to-tickets)，那么它们所在的 tracker 是 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置的。`code-review` 读同一份配置，以便在收尾时找到最初的规格。

## 一次运行做什么

一次运行有五步，按顺序：

1. 读工单及其规格（如果有），并弄清楚接缝。
2. 在事先约定的接缝处驱动 [tdd](https://aihero.dev/skills-tdd)，一次一个红绿切片。
3. 频繁做类型检查，边走边跑单个测试文件。
4. 最后跑一次完整测试套件。
5. 运行 [code-review](https://aihero.dev/skills-code-review)，然后提交到当前分支。

一次运行覆盖一张工单。[to-tickets](https://aihero.dev/skills-to-tickets) 产出的工单是 tracer-bullet 式的垂直切片，尺寸正好装进一个全新的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)，所以预期的节奏是：清空上下文、实现一张工单、提交、再清空。每次运行只需要它的工单和规格，所以你可以丢弃上一张工单的上下文。

## 事先约定的接缝

这个 skill 的核心想法是**接缝**，也就是那条公共边界，你在其上观察行为而不伸进内部。测试活在接缝上。当接缝在任何代码存在之前就被约定，测试就能持久，你可以在下面重写实现而不改测试。

"事先约定" 这部分很重要，而它也是这个 skill 最弱的地方。`implement` 内部没有任何东西去约定接缝。`tdd` 才是那个提问的 skill，它拒绝在未确认的接缝上写测试。所以实践中，约定要么在上游的规格里发生，要么在运行的第一轮问答里发生。如果哪里都没发生，运行就变成 "只管写代码"，而没有任何东西警告你。在规格里点名接缝，就能阻止这种情形。

## 常见问题

**它完成了，但我的工单还开着，验收标准还没勾。**

这是对的，也是预期的。`implement` 没有完成步骤。它在 commit 处结束，从不碰工作项。这在 GitHub Issues 和本地 markdown tracker 上一样，所以不是 tracker 集成问题。它也不对 `code-review` 产出的发现采取行动，也不勾选最初 issue 上的 `- [ ]` 框。自己关闭工单并核对标准。这在依赖链上最重要，因为 `to-tickets` 把前沿定义为阻塞项都已关闭的工单。如果没有东西被关闭，就永远没有东西可见地解除阻塞。

**我能一次性指向我所有工单，或者并行跑几个吗？**

用 `/implement` 不行：一次调用，一张工单。要在一次运行里构建整份规格，用 [implement-spec](https://aihero.dev/skills-implement-spec)，它把就绪前沿上的每张工单交给一个在自己 worktree 里的[子 agent](https://www.aihero.dev/ai-coding-dictionary/subagent)，然后把结果合并到一条集成分支上。在同一个检出里并排跑几个 `/implement` 会话，比起不受支持更糟。一份现场报告描述了一个会话里的 `git commit --amend` 落到了另一个会话的 commit 上，一个 stash 从 `refs/stash` 消失，还有 commit 落到了错误的分支，全在一个下午、跨三个 issue 发生。这些会话共享一个工作目录、一个索引和一个 HEAD。用户用 git worktree 来变通，但 `refs/stash` 在 worktree 之间也是共享的，所以 worktree 单独也修不了 stash 那种情况。

**它能开一个 pull request 而不是提交吗？**

没有内置。它直接提交到当前分支。有些人觉得这太急了，因为代码在他们能验证它有效之前就落地了。没有配置标志，也没有 PR 模式。人们在调用时覆盖它（"提交到一个分支并开一个 PR"），或者编辑他们本地的 skill 副本。当 agent 确实写了 PR 时，[pr](https://aihero.dev/skills-pr) 塑造它的正文。

**我能把审查排除在运行之外吗？**

可以。有些人不想要它，因为一个 agent 审查自己刚写的代码会偏向自己的方案。在一个全新会话里对着一个固定点运行 [code-review](https://aihero.dev/skills-code-review) 是一个有效的替代。同样的偏差也是那个 skill 把两条轴放进不同子 agent 的原因。

**一张工单烧了 150k token。是我用错了吗？**

大概不是。更可能是工单太大了。一次运行要做代码库探索、每个接缝一次红绿循环、完整套件和一次审查，所以一个不简单的工单超过 100k [token](https://www.aihero.dev/ai-coding-dictionary/token) 是正常的，而不是什么东西坏了的标志。修复在上游。在 [to-tickets](https://aihero.dev/skills-to-tickets) 里把工单尺寸调对，让每张正好装进一个新窗口。如果一张工单持续超，就拆开它，而不是提高[投入](https://www.aihero.dev/ai-coding-dictionary/effort)级别。

**在一个新会话里 `/implement #2` 却做了完全不相关的事。**

agent 把 `#2` 解析成了上下文里另一份带编号的列表，比如一个 todo 文件或清单，而不是配置好的 tracker。`implement` 现在从 issue tracker 抓取传入的引用（及其规格，如果有），在开始前陈述工单标题，并在引用有歧义时提问。检查那个标题是否匹配你要的工单；传 issue URL 或 `owner/repo#2` 可以完全消除歧义。

## 见效的标志

- 会话以读工单或规格并重述它将构建什么开始，而不是问你要构建什么。
- 你能在轨迹里看到一个真实的 `tdd` Skill 工具调用，而不只是 diff 里冒出测试。
- 运行期间类型检查和单个测试文件反复运行，完整套件在接近结尾时跑一次。
- 运行到达在你当前分支上的一个 commit，无需你提示它继续。
- diff 是一张工单的量：穿过每一层的一个垂直切片，而不是把几张工单扫在一起。

## 它在流程中的位置

`implement` 是主链的构建步骤：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

它的邻居是 [to-tickets](https://aihero.dev/skills-to-tickets)（产出它消费的工单，并声明决定它们顺序的阻塞边）、[tdd](https://aihero.dev/skills-tdd)（它在每个接缝内部驱动）和 [code-review](https://aihero.dev/skills-code-review)（它在提交前运行）。它位于规划 skill 的下游并信任它们。它不重新验证交给它的东西的形状，所以一张结构糟糕的图或一个水平分层的工单会被照原样构建。

那份信任正是 [wayfinder](https://aihero.dev/skills-wayfinder) 在 [to-spec](https://aihero.dev/skills-to-spec) 处汇入链条、而不是把它的图直接输进 `implement` 的原因。只有当一项工作最后证明很小，才直接从图走向 `implement`。

当你不确定自己在哪个流程里时，[ask-matt](https://aihero.dev/skills-ask-matt) 是整个集合的路由器。
