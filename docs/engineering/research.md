## 它做什么

`research` 通过阅读拥有答案的来源来回答一个问题，然后在仓库里留下一份带引用的 Markdown 文件。它只从**[一手资料](https://www.aihero.dev/ai-coding-dictionary/primary-source)**出发：官方文档、源代码、规格、第一方 API。它把每一条论断都追溯到拥有它的来源，所以当 API 自己的文档可达时，它不会转述一篇博客文章对那个 API 的说法。

它不在对话里回答你。输出是一份文件，写在该仓库本来就存放这类笔记的地方，每条论断上带一个链接。你得到的是一份可以回应、可以交给另一个 agent 或可以丢掉的文档，而不是一个随[会话](https://www.aihero.dev/ai-coding-dictionary/session)结束就消失的答案。

## 何时使用

输入 `/research`，或者当任务变成阅读跑腿时，[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 会自动使用它。

当下一步是从工作目录之外*弄清某件事*（某个第三方 API 的行为、某份规格怎么说、某个版本说法是否成立），而你不想让自己的线程停下来做阅读时，就使用它。你需要什么决定用哪个 skill：

| 你需要什么 | 使用 |
| --- | --- |
| 一个决策正等着某个外部事实 | `research` |
| 一个*与*你一起、通过访谈做出的决策 | [grilling](https://aihero.dev/skills-grilling) |
| 一个写进 `GLOSSARY.md` 和 ADR 的持久架构决策 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 弄清某个方法在你的代码库里是否可行 | [prototype](https://aihero.dev/skills-prototype) |
| 一份大到单个会话装不下的计划 | [wayfinder](https://aihero.dev/skills-wayfinder) |

`research` 和 `grill-with-docs` 的分界线是**带回来的东西的保质期**。research 产出短命的事实，比如这个库的认证机制本周的行为。ADR 记录的是你要保留的决策。如果你要产出的是决策而不是事实，那你是在 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling)，而不是在做 research。

## 委派的跑腿

阅读以一个**后台 agent** 的形式进行。当它把每条论断追溯到一手资料、写下一份 Markdown 文件并回报时，你继续自己的工作。research 是你委派出去的跑腿，不是你外包出去的思考。你得到一份可以用来 grilling、规划或设计的文档，而决策仍由你来做。

没有什么能阻止后台 agent 再生出一个它自己的后台 agent。这是这个 skill 记载最充分的问题。

仓库决定文件放哪，而不是 skill。它遵循已有的笔记约定。如果没有约定，它挑一个合理的地方并告诉你。每次运行写一份文件。

## 常见问题

**它派生出了第二个 research agent。这是预期行为吗？**

不是。这是一个开放的 bug，[issue #530](https://github.com/mattpocock/skills/issues/530)。这个 skill 告诉调用方启动一个后台 agent，却没有限制 agent 类型。于是调用方派生出一个 `general-purpose` agent，它有 `Agent` 工具和同样的指令，然后把指令又执行了一遍。一位报告者测到，一项 research 任务在三次重叠的运行中花掉了大约 450k [token](https://www.aihero.dev/ai-coding-dictionary/token)，而重复的那份在半小时后才完成，完成的地方用户还看不见。这在 Claude Code 之外也会发生。用户确认在 Codex 配 GPT-5.6-sol 时有同样的嵌套。没有已发布的修复。用户给自己的安装副本打过一个补丁，加了一行告诉已经是[子 agent](https://www.aihero.dev/ai-coding-dictionary/subagent) 的 agent 自己干活。这有帮助，但只是一条指令，不是结构性的修复。调用这个 skill 后，盯着你的后台任务列表，把重复的停掉。

相反的失败也会发生。如果你自己的全局指令禁止 agent 重新委派工作，后台 agent 会拒绝任务，而这个 skill 什么都不做，也不告诉你。

**文件该放哪，我该提交它吗？**

这个 skill 把文件放在仓库本来就存笔记的地方，没有进一步的意见。社区的看法基本定了：留 ADR，不留 research 文件。这个话题上一个 Discord 帖子说得最清楚："ADR 留。其他一切做完就归档或删掉。否则它会变成工作的杂物，如果你已经偏离了规格或研究，还可能污染未来对仓库的读取。" research 文件记录的是写下它那天为真的东西，所以一份过时的比没有更糟。总的来说，这些文件不属于 git，它们也没有标准归宿。人们用 Obsidian、一个独立的知识仓库，或者 issue tracker 来代替。

**什么算 "高可信" 的一手资料，谁来定？**

[模型](https://www.aihero.dev/ai-coding-dictionary/model)来定。这个 skill 点出合格的来源*种类*（官方文档、源代码、规格、第一方 API），没有白名单、没有域名关卡，也没有验证环节。这是这个 skill 最初被提出时最响亮的反对意见，而至今没有人在公开场合回答它："五个 research 子 agent 指向垃圾，只会更快给你五个自信的错误答案。你怎么对什么算高可信来源做把关？" 你唯一的保护是每条论断上的引用。随便挑两三条跟进去。如果它们落在对某件事的总结上，而不是那件事本身，这次运行就失败了。

**后面的会话会复用之前运行发现的东西吗？**

不会。没有任何东西会自动加载过去的 research 文件。文件留在仓库里，直到人或 skill 指向它。这是对该设计早期最强烈的质疑："价值在于那份 markdown 变成 agent 以后重读的上下文，而不是抓取本身。一个写完就死的文件只是花哨的搜索。" 已发布的 skill 没有解决这个问题。实际上，只有你自己把它喂进下一步时它才有用：把它附到规格上、引用进一次 grilling 会话、让一张[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)指向它。

**为什么不直接让 agent 去读文档？**

可以，而一句正是这么说的两行提示词，就是这个 skill 取代的做法。这个 skill 给你两样提示词给不了的东西。它在后台运行，所以你会话的[上下文](https://www.aihero.dev/ai-coding-dictionary/context)保持干净。而且一手资料的约束和带引用的文件输出每次都一样，不取决于你怎么措辞提示词。与某个[框架](https://www.aihero.dev/ai-coding-dictionary/harness)自带的深度研究模式相比，差别在于文件和一手资料规则，而不在搜索本身。如果一个两行的提示词在一个小问题上就能给你想要的，那就用那两行提示词。

**它什么时候停止阅读？**

这个 skill 没有停止标准。这表现为两种看似相反、实则同源的抱怨：有的 agent 钻得太深，有的 agent 广泛覆盖一个主题却漏掉了那一个重要的细节。一位实践者这么说："深度研究的 skill 有时候太深了。而让 agent 去研究，通常又会导致漏掉关键细节。" 你必须自己设定范围。一个狭窄、可回答的问题（一个 API、一种行为、一个版本说法）带回来的结果，远比 "去研究 X" 好。

**`/wayfinder` 创建了 research 工单。我要自己解决它们吗？**

不用，它现在会替你触发它们。在 v1.1 之后尚未发布的改动里，一次制图会话会为每张 research 工单派生一个 `/research` 子 agent，并让它们并行运行。每个都把发现记录到一条一次性的 `research/<name>` 分支上，工单上留一个[上下文指针](https://www.aihero.dev/ai-coding-dictionary/context-pointer)指向它。research 工单是 wayfinder "每次会话一张工单" 规则的唯一例外，因为它们是 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk)：没有任何东西在等你。一个已知问题：之后删除分支会破坏工单里的上下文指针。

## 见效的标志

- 你自己的会话继续进行。如果你正坐着看它阅读，说明委派没有发生。
- 恰好出现一个新的后台任务。第二个名字近乎相同的，就是嵌套 bug。
- 出现一份新的 Markdown 文件，在仓库本来就用来放笔记的文件夹里，而且 agent 告诉你路径。
- 其中每条论断都带一个链接，随机挑两个跟进去，落在官方文档、规格或源文件本身上，而不是某人对它们的转述。
- 你能仅凭这份文件做出原先卡住的决策，而不用自己再回到来源。

## 它在流程中的位置

`research` 是一个随时可用的独立 skill。它喂养思考类的 skill，本身不是构建链里的一步。你带着它的文件*进入*流程。[grilling](https://aihero.dev/skills-grilling) 和 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 在已有事实时能问出更尖锐的问题，[to-spec](https://aihero.dev/skills-to-spec) 可以对照它来做综合。[wayfinder](https://aihero.dev/skills-wayfinder) 是唯一直接调用它的 skill，它用 `/research` 子 agent 解决总览图上的每张 research 工单。关于整张图，见 [ask-matt](https://aihero.dev/skills-ask-matt)。
