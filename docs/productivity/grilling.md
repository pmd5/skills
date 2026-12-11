## 它做什么

`grilling` 是那个在任何人行动之前，对一份计划、一个决定或一个想法做压力测试的访谈循环。它把主题绘成一棵**设计树**：每个决定都分叉出挂在它下面的决定，然后一根枝一根枝地访谈你，直到没有任何假设还悬而未说。

它既不是一次问一个问题，也不是一次问所有问题。每一**轮**问的是整个**前沿**：所有前提已经敲定、因而现在可问的决定，仅此而已。两个问题若一个依赖另一个，绝不会进同一轮；一个取决于某个还悬着的答案的问题，属于后面的一轮。你的答案敲定决定，前沿向外推进，下一轮问的是由此解除阻塞的东西。十三个问题通常落在大约三轮里，而不是十三轮。

## 何时使用

输入 `/grilling`，或者当任务匹配时，[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 会自己使用它。它是 grilling 家族里唯一模型调用的[skill](https://www.aihero.dev/ai-coding-dictionary/skill)，所以你很少亲手输入它。通常是一个你*确实*输入了的 skill 替你运行它。

直接输入 `/grilling`，你得到的只是朴素的访谈，别的什么都没有。当你想要更多时：

| 你有什么 | 使用 |
| --- | --- |
| 你不在工作目录里 | [grill-me](https://aihero.dev/skills-grill-me)：同样的[会话](https://www.aihero.dev/ai-coding-dictionary/session)，挂在一个 agent 永远不会自己触发的名字下 |
| 你在工作目录里 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)：同样的会话，而且边走边写 `GLOSSARY.md` 和 ADR |
| 一项大到一场会话装不下的 effort | [wayfinder](https://aihero.dev/skills-wayfinder)：它绘一张图，并在决策工单里运行 grilling |
| 一个靠谈论解决不了的问题：某样东西该长什么样、什么感觉 | [prototype](https://aihero.dev/skills-prototype)：做出临时版本，再回来 |
| 你自己的一个需要访谈的 skill | 从它里面调用 `/grilling`，而不是另写一套访谈 |

## 轮、前沿，以及谁来决定

这个 skill 建立在三个想法上。

**设计树**是主题的模型：决定，以及挂在决定上的决定。**前沿**是前提都已敲定的决定的集合：agent 此刻唯一能问的问题。一**轮**就是一个前沿，问完整、答完整。

在一轮之内，每个问题都有固定的格式：编号并冠以一个 `❓` 标题，然后是正文，然后单独一行 `➡️` 放 agent 推荐的答案。这个格式让你按编号回答一轮（"1 是，2 第二个选项，3 否，理由是……"），而不用把问题复述一遍。这个格式有一个已知问题。推荐答案有时会*反对*问题本身的措辞，于是同意推荐就意味着对那个问题回答 "否"。碰到这种情况，回答那个推荐并说明。

设计的另一半是事实与决定的区分。事实是这个 skill 自己的活。当一个前沿问题需要[环境](https://www.aihero.dev/ai-coding-dictionary/environment)能解决的东西时，agent 派一个[子 agent](https://www.aihero.dev/ai-coding-dictionary/sub-agent)去查，而不是问你。决定是你的，agent 必须等。一个跑 `grilling` 却回答了自己决定的 agent，已经破坏了这个 skill。当前沿为空时会话结束。然后 agent 等你确认理解已经一致，才对你约定的东西采取行动。

前沿有一个局限。agent 靠判断来选择它，而不是从一张图里计算出来。所以它可能把两个问题放进同一轮，后来才发现一个答案本应改变另一个。唯一的护栏是告诉它。那会在下一轮重新打开受影响的分支。

## 什么在这里，什么在包装 skill 里

这一页讲机制。包装 skill 的页面回答人们最常问的问题。

| 问题 | 在哪回答 |
| --- | --- |
| 树、前沿、轮次、问题格式、事实与决定 | 这里 |
| 一场会话该跑多久、碰到靠谈论答不了的问题怎么办、如何避免一味点头 | [grill-me](https://aihero.dev/skills-grill-me) |
| 什么写进 `GLOSSARY.md`、什么变成 ADR | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |

## 常见问题

**我能回到一次一个问题吗？**

可以，而且相当一部分用户就是这么做的。把这句加进你的全局 `CLAUDE.md`：

```
When grilling, ask one question at a time.
```

不是每个人都偏好按轮次的默认。读得慢的人、用第二语言工作的人、以及用顺序格式帮助自己集中注意力的人，报告一次一个问题更适合他们。这个退出方式是一个受支持的设置，不是一个变通办法。

**`/batch-grill-me` 去哪了？**

并进了这个 skill。按轮次提问曾短暂地作为一个独立 skill 发布，然后移进了 `grilling` 本身，于是所有建立在这个原语之上的东西（`grill-me`、`grill-with-docs`、`triage`、`wayfinder`）一次都得到了它。没有 `batch-grill-me` 可装，也没有一个独立的顺序版 skill；上面那行 `CLAUDE.md` 就是回到一次一个的方式。

**一次问一整轮，肯定会丢掉我前面的答案本会引出的那些问题。不是吗？**

这是对轮次最常见的反对意见，而前沿回答了它。一轮只包含彼此不依赖的问题，所以一轮里的任何答案都不会让同一轮里的另一个问题失效。你的答案仍然改变紧随其后的东西，因为 agent 从零算出每一轮。你确实丢掉了些东西，但比 "一次问所有问题" 所暗示的要少。见上面前沿的局限。

**它问完了问题，开始构建了。**

确认关卡正是为此而存在。这个 skill 在你说是共同理解了的时候完成，而不是在前沿空了的时候。较弱、较快的[模型](https://www.aihero.dev/ai-coding-dictionary/model)仍然跳过那个关卡。用户报告在低投入或非前沿模型上最常见，它们把 "访谈到共同理解" 塌缩成几个问题加一份提纲。如果你的模型这么做，可靠的修复是在你自己的 `AGENTS.md` 或 `CLAUDE.md` 里加一行，告诉 agent 未经许可不得实现。

**它回答了自己的问题，而不是问我。**

那是运行中的 bug，也正是这个 skill 的文字把事实和决定分开的原因。它最常发生在另一个 skill 跑 `grilling` 来解决一张工单时，agent 把那项任务当成了继续推进的许可。同样的约束也是没有异步模式的原因。人们要求过一个变体，读一张 GitHub issue 然后贴一份合并好的决定备忘录，那是另一个 skill，因为一场没人回答的 grilling 会话产出的是 agent 的意见，而不是你的。

**我能限制问题数量吗？**

不能，而上限是刻意排除在范围之外的。有些计划需要三个问题，有些需要五十个；一个固定的上限要么把难题截断，要么在容易的事情上显得武断。预期的控制方式是平实语言。告诉它收尾，或者停下、接受计划当前的样子。如果一场会话跑得特别长，原因通常是范围太大；把工作拆开，一块一块 grilling。

**我只装了 `grill-me`，什么都没发生。**

`grill-me` 是一个一行的 skill，全部正文就是 "跑一场 `/grilling` 会话"，所以它需要这个 skill 也装上。`grill-with-docs` 也一样，它额外需要 [domain-modeling](https://aihero.dev/skills-domain-modeling)。装整套避免这个问题；选择性安装意味着连原语也要装。

**`grill-with-docs` 跑了，但从没加载 `grilling`。**

这是一个真 bug，还没修，用户在[框架](https://www.aihero.dev/ai-coding-dictionary/harness)和模型上都报告过。一个点名另一个 skill 的 skill，并不能可靠地导致那个 skill 被加载，而 `grill-with-docs` 点名了两个。迹象是一场一次抛出所有问题、却没有推荐的会话。那意味着模型在即兴编一场访谈，而不是在跑这一场。直接问 agent 它有没有加载 `grilling` 和 `domain-modeling`，通常能恢复。

## 见效的标志

- 一轮以一个编号列表到达，每个问题的推荐答案单独放在一行 `➡️` 上，你能按编号回答整轮。
- 一轮里没有任何问题需要先回答同一轮里的另一个问题。
- 后面的轮次问第一轮不可能问的东西。
- 它去查事实（读文件、派子 agent），而不是问你它本可以自己查到的东西。
- 它在结尾停下，请你确认理解已经一致，而不是开始干活。
- 问题数保持高，而轮次数保持低。

## 它在流程中的位置

`grilling` 是一个**原语**，不是你安排的一步：访谈技术的唯一事实来源，放在一个地方，这样每个需要访谈的 skill 都去够它，而不是自己发明一套。[grill-me](https://aihero.dev/skills-grill-me) 和 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 是它的两扇用户调用的前门，而 `grill-with-docs` 是主构建链开始的地方，在 [to-spec](https://aihero.dev/skills-to-spec) 之前。[wayfinder](https://aihero.dev/skills-wayfinder) 跑它来解决决策工单，[triage](https://aihero.dev/skills-triage) 用它把一份模糊的报告 grilling 成可用的，[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 在你选定一个要加深的候选后用它走那棵树。当你不确定哪个入口合适，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
