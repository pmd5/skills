## 它做什么

`retro` 回看一段编码[会话](https://www.aihero.dev/ai-coding-dictionary/session)，提出对 agent **[环境](https://www.aihero.dev/ai-coding-dictionary/environment)**的改进，让下一次运行更顺。它读会话自己的记录（默认是当前会话，或者你指向会话日志里的某一个）。它找出 agent 挣扎过的时刻，给你一份按严重程度从高到低排的候选修复清单。

它改变的是环境，不是代码。以 agent 带出去的 bug、它花了二十次[工具调用](https://www.aihero.dev/ai-coding-dictionary/tool-call)才找到的文件、或者评审者漏掉的一条规则为例。`retro` 不直接修其中任何一个。它问仓库里是什么让这些发生，并提出下次能防止它们的检查、指针或标准。它也只做提议。在你选中某个候选之前，什么都不会改变。

## 何时使用

你通过输入 `/retro` 来调用它；agent 不会自己使用它。

在一段比本该如此更艰难的会话结束时用它。例如 agent 找某样东西找了太久、犯了一个本可以被工具抓住的错误，或者需要一条它拿不到的信息。顺利的会话没什么可教的，发现来自那些艰难的会话。如果你想要对会话产出的代码下一个结论，改用 [code-review](https://aihero.dev/skills-code-review)。

## 发现落在哪里

每个候选属于一个类别，类别决定修复去哪里：

| 会话里哪里出了问题 | 用什么修 |
| --- | --- |
| agent 花了很久才找到一个文件或事实 | 从它已经在读的某个文件出发的一条**导航指针** |
| 它犯了本可以被工具抓住的错误 | 一条**[自动检查](https://www.aihero.dev/ai-coding-dictionary/automated-check)**：lint 规则、类型、测试、pre-commit hook、CI 作业 |
| 评审者漏掉了一个需要判断的错误 | `CODING_STANDARDS.md` 里给评审者 agent 的一条规则 |
| `AGENTS.md` 或 `CLAUDE.md` 太大 | 把其中的引导移出去，放进标准或检查 |
| 一次工具调用相对它的回报太昂贵 | 精简这个工具，或替换掉它 |
| 一个引导文件满是毫无作用的条目 | 删掉这些**空操作** |
| agent 需要一条它够不到的信息 | 拓宽它的访问：把开发服务器日志同时写进文件，给某个服务只读访问 |

核心想法是标准属于**评审者**，而不是实现者。实现中的 agent 上下文压力最大，因为它要探索、写代码、调试失败。评审的 agent 只拿到一个 diff，别的什么都没有。所以新规则去的是有空间应用它的地方，也就是评审。它绝不进 [AGENTS.md](https://www.aihero.dev/ai-coding-dictionary/agents-md)，后者不管相关与否都会加载进每个会话的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)。

在 `retro` 写任何规则之前，它先给违规分类。**机械性**违规（被禁用的 API、某种 import 形态、文件位置规则）得到一条确定性检查，因为检查可以失败，而标准文件里的一句话不能。只有真正需要判断、没有 linter 能强制的事情才变成文字。如果仓库根本没有护栏（没有 pre-commit hook，也没有跑 lint、typecheck 和测试的 CI 作业），`retro` 会把这一点本身作为一条发现报出来。

## 常见问题

**它自己写 lint 规则，还是等一个 yes？我能把它接成每次会话后自动运行吗？**

它等。`retro` 只提议。在你选中候选之前什么都不会变，所以它不亲手编辑任何东西，也不会自动安装 hook。这是有意的。有一位用户正是因为 "被那些挡住好改动的自动 hook 坑过" 而要求正是这样。判断什么值得一条永久检查需要判断力，所以这个 skill 保持[人在回路](https://www.aihero.dev/ai-coding-dictionary/human-in-the-loop)且由用户调用。有些用户确实在每次实现运行后跑它。但顺利的会话没什么可教，所以每次会话后跑一轮，大多只会产出没人需要的规则。没有 dry-run 模式。一条被提议的检查和其他代码一样，所以在让它阻断合并之前，先在仓库里试一试。

**这不会让 lint 规则永远堆积下去吗？它会建议删掉某条吗？**

部分会，而这是它最弱的地方。它能删文字：引导文件里的空操作，以及 `AGENTS.md` 或 `CLAUDE.md` 里本属于标准或检查的引导。当这些文件很大时，它标记出待删项。它只根据它读的那一会话来判断，所以把每一条都当作删除测试的候选，而不是一个定论。它不审计上个月它提议的 lint 规则、hook 或 CI 作业。它只看一场会话，所以无法告诉你某条规则现在是不是触发太频繁，或者它背后的 bug 是不是已经没了。你仍然必须自己修剪检查。一条在好代码上不停触发的规则，就是该移除它的信号。

**它会不会为了填满自己的类别而编出些泛泛的建议？**

这是对它最强烈的批评。一位用户发现 "一旦工作完成，AI 往往忘了会话中途的挣扎，然后编出些泛泛的建议来满足 retro 的各个类别"。每个候选都必须来自那场会话自己的记录，所以建议是针对那场会话的。这既有好处也有代价。它很少编出不相干的东西，但可能过度看重这一场会话恰好是关于什么的。任何你追不到某个具体时刻的候选，都丢掉。严重程度的排序也当作初稿，因为一个安静而昂贵的错误，排名可能低于一个响亮而便宜的。

**我的会话很长。现在跑，还是重新开始？**

默认它审查当前会话。这是最好的情形，因为挣扎还在上下文窗口里。如果会话已经移出[智能区](https://www.aihero.dev/ai-coding-dictionary/smart-zone)，就 [clear](https://www.aihero.dev/ai-coding-dictionary/clearing) 它，然后让一个新的 `/retro` 在会话日志里指向前一场会话。

**agent 一直在犯同一个错。我该往 `CLAUDE.md` 里加一行吗？**

通常不该，而 `retro` 对此的反对胜过其他任何事。`CLAUDE.md` 里的一行会加载进每个会话，降低文件里其他一切的分量，并且随代码变化而过时。如果错误是机械性的，修复是一条会失败的检查。如果是需要判断的，它进评审者读的编码标准。`AGENTS.md` 和 `CLAUDE.md` 只放导航指针，别的几乎不放。出于同样的原因，`retro` 不是一个[记忆系统](https://www.aihero.dev/ai-coding-dictionary/memory-system)。它不存储发生过什么。它改变环境，让那个错误无法再发生。

**我的配置里提到了 `CODING_STANDARDS.md`，但我没有这个文件。它从哪来？**

没有任何 skill 附带这个文件。当某场会话第一次发现一条给评审者的判断型规则时，`retro` 会提议创建它。你接受之后，[code-review](https://aihero.dev/skills-code-review) 会读它。你已有的任何其他标准文档，比如 `CONTRIBUTING.md`，用法相同。

**它和 `improve-codebase-architecture` 有什么不同？**

输入不同。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 只需要代码，寻找对它的结构性改进。`retro` 需要一段会话历史，改进的是 agent 工作的环境，而不是代码。两者都用；谁也不取代谁。

## 见效的标志

- 每个候选都指回会话里的某个具体时刻，而不是一条泛泛的最佳实践。
- 重复的错误变成失败的检查，而你的 `AGENTS.md` 随时间变短，不是变长。
- 如果某条检查本来就存在只是没接上，发现是把它接上，而不是提议建一条新的。
- 下一次做同类任务的会话，更快地找到了它需要的东西。

## 它在流程中的位置

`retro` 是主链条的最后一步，你在那里回看整条链条走得如何：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

在一次值得学习的构建之后运行它，可以在同一场会话里，也可以指向那场会话的日志。顺利的构建之后可以跳过。

- [code-review](https://aihero.dev/skills-code-review) 是 `retro` 最常调节的评审者 agent。新编码标准去的是它的 Standards 轴读取的地方。
- [writing-for-agents](https://aihero.dev/skills-writing-for-agents) 为 `retro` 提议的每个引导文件和 skill 设定写作风格，`retro` 开工前会加载它。

当你不确定当下需要哪个 skill 时，[ask-matt](https://aihero.dev/skills-ask-matt) 在整个集合里为你指路。
