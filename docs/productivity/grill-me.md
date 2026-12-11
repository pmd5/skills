## 它做什么

`grill-me` 接住一个**模糊的想法**，不断向你追问，直到你能为它拍板。你不需要一份成型的计划才能开始，因为这个[会话](https://www.aihero.dev/ai-coding-dictionary/session)的存在就是为了产出一份。它按**轮次**提问。每一轮就是整个**前沿**，也就是所有前提你都已经敲定的问题。所以它绝不会问你某个依赖于它还没听到的答案的问题。

它是[**无状态的**](https://www.aihero.dev/ai-coding-dictionary/stateless)。它不写任何文件，不留任何工作区。唯一的成果是你脑子里那个更清晰的想法。

## 何时使用

你通过输入 `/grill-me` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自己使用它。在一个**全新的对话**里启动它，不要在你已经让 agent 写好的计划之上叠加。

一旦你有一个值得认真对待的想法（一个功能、一个产品方向、一个商业决定、一篇写作），就用它，而且要远早于你想清楚它涉及什么。模糊不是等待的理由，因为会话的存在就是为了消除模糊。如果你已经能精确地说清这件事，就不用 grilling 它了。

三个 grilling skill 该用哪个，取决于你面前是什么：

- **任何事，任何地方。** 用 `grill-me`。它不需要仓库，不写文件，主题也不必是代码。
- **有一个要对齐的代码库。** 用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)。它是同一场访谈，但[有状态](https://www.aihero.dev/ai-coding-dictionary/stateful)：它读你的代码，把学到的东西保存在 `GLOSSARY.md` 和 ADR 里。
- **大到一次会话装不下。** 用 [wayfinder](https://aihero.dev/skills-wayfinder)。它把工作绘成一张总览图，并在其中运行 grilling 会话。

把[计划模式](https://www.aihero.dev/ai-coding-dictionary/agent-mode)关掉。计划模式会让 agent 急着产出一份计划，而你要的是它继续提问。

## 这是一场对话，不是一次面试

skill 负责提问，但**你**掌管范围。人们常常忽略这一点。这是一场把想法变成决策的会话，和一场产出自信的胡说的会话之间的区别。

失败模式是**被动**：四十个问题都回答 "同意、同意、同意"，最后拿到一份 agent 写的、你点了头的计划。它感觉很有成效，因为它很长。但你什么都没决定，而结果看起来比它实际更确定。

主动意味着掌舵。对一个没有细到你需要的程度的问题，反驳回去。范围漂移时说出来。回答 "我不知道" 并且是真这么想。这个 skill 辅助工程师，而不取代工程师。结果的质量取决于你回答的质量，而不是问题的数量。

相反的错误也存在，但更少见：待在访谈里太久，始终没走到代码。

## 可 grilling 与不可 grilling

有些问题靠说话就能回答。有些不能，再多的 grilling 也到不了那里。

"用一个长表单还是三个页面？" 和 "这个交互该是什么感觉？" 是**不可 grilling 的**。你需要有东西可以反应，才能回答它们。碰到这类问题时，停止 grilling。用 [prototype](https://aihero.dev/skills-prototype) 做出临时版本，看着它，然后回来用一句话回答。

当你试图靠谈论解决一个不可 grilling 的问题时，会话就会变得过长。agent 不停换说法，你不停猜，范围随着不确定性一起膨胀。

## 见效的标志

- 你有不同意见。一场你没有反驳过的会话，是一场你本不需要的会话。
- 问题分几轮到来，而不是长时间一次一个，而且后面的轮次明显建立在前面的回答之上。
- 你到了一个没料到的地方，因为某个问题让你看见自己一直在不知不觉中做的一个决定。
- 结束时，你能向一个不在场的人为每一个选择辩护。

## 常见问题

**我该预期多少个问题，怎么知道它什么时候结束？**

数轮次，不数问题。四轮四十六个问题是一场普通的会话。当前沿为空时结束：它走过了每一个分支，没有什么还留作未言明的假设。

**它问了我两百个问题。哪里出错了？**

通常是范围太大。让 agent 先把工作拆成更小的块，再逐块 grilling。特别长的会话还会滑进[**迟钝区**](https://www.aihero.dev/ai-coding-dictionary/smart-zone)，也就是[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)已经满到问题开始变差的程度。

**我能回到一次一个问题吗？**

可以。把这句加进你的全局 `CLAUDE.md`：

```
When grilling, ask one question at a time.
```

**如果我真的不知道答案呢？**

说出来。"我不知道" 是一个真实的答案，而一个你答不上来的问题，通常是该做原型而不是该猜的信号。

**写规格之前我要开一个新会话吗？**

不用。这个会话的价值正是你刚建立起来的[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。把同一段对话直接交给 [to-spec](https://aihero.dev/skills-to-spec)。

**模型重要吗？**

比大多数 skill 更重要。grilling 依赖[模型](https://www.aihero.dev/ai-coding-dictionary/model)自身关于系统如何出问题的知识，所以用你手边最好的那个。实现主要跟着上下文走，所以用便宜的模型就行。

## 它在流程中的位置

`grill-me` 是一个**你在任何地方、对任何事都能运行的独立 skill**。因为无状态，它可移植。它不需要仓库、工作区或设置，也不假定这个想法是关于软件的。人们用它做商业决策、做写作，以及决定下一步做什么：任何他们无法独自想清楚的事。

可移植性是它和 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 的唯一区别。后者运行同样的访谈，但会读一个代码库来对齐，并把学到的东西记录成 `GLOSSARY.md` 和 ADR。两者底下都用 [grilling](https://aihero.dev/skills-grilling) skill。`grill-me` 是不保留任何状态的用户调用入口。

如果你 grilling 的东西最终确实是软件，你可以把同一段对话交给 [to-spec](https://aihero.dev/skills-to-spec)，继续进入构建流程（这是一个选项，不是这个 skill 的目的）。当你不确定该用哪个流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
