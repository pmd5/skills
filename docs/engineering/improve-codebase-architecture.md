## 它做什么

`improve-codebase-architecture` 勘察一个代码库里的**加深机会**：那些浅模块（接口几乎和它隐藏的东西一样复杂）可以变成深模块的地方。它把它们写成一份自包含的 HTML 报告，然后就你选中的那一个对你[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling)。

它从不改代码。整个运行产出一场对话和你操作系统临时目录里的一个 HTML 文件。重构由你稍后在另一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)里、通过正常的构建流程去做。这使它成为一次勘察，而不是重构工具，所以你可以在一个还没准备动手的代码库上跑它。

两道过滤器阻止报告变成泛泛的清理建议。第一，每个候选都必须通过**删除测试**：如果你移除这个模块，它的复杂度是会移到一个更小的接口背后，还是会扩散到调用方？只有第一种情况得到一张卡片。第二，除非你把它指向某个具体领域，它先读最近的 commit 历史，把扫描聚焦在经常变动的路径上。在没人碰的代码里做加深，是一笔永远收不回本的重构。

## 何时使用

你通过输入 `/improve-codebase-architecture` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自己使用它。

它不是主构建循环里的一步。你定期跑它来排队更多改善代码库的工作。人们在四种情形下使用它：

| 情形 | 怎么用 |
| --- | --- |
| 日常维护 | 每隔几天、或有空时跑一次，让结构不会在特性之间退化。 |
| 大构建之前 | 把它指向[规格](https://www.aihero.dev/ai-coding-dictionary/spec)并问 "我们怎么能让这个改动容易做？" 这是对它最有效的提示词。 |
| 遗留代码审计 | 在一个庞大、无结构或[凭感觉写出来的](https://www.aihero.dev/ai-coding-dictionary/vibe-coding)仓库上跑，弄清它处于什么状态。 |
| 遗留测试工作 | 在你对不可测的代码写测试之前，用它找出缺失的接缝。 |

容易和兄弟 skill 混淆的地方：

- 要设计你已经选定的某个模块，用 [codebase-design](https://aihero.dev/skills-codebase-design)。这个 skill 找出要动手的模块，`codebase-design` 是你设计它的地方。
- 对于大到一场会话装不下的整项工作，用 [wayfinder](https://aihero.dev/skills-wayfinder)。
- 对于 "这个具体的东西坏了"，用 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)。当真正的发现是没有好接缝来锁定 bug 时，它会把你送回这里。

## 前置条件

跑它不需要任何前置条件。如果 `GLOSSARY.md` 或 `docs/adr/` 下的 ADR 存在，它读它们并使用你领域自己的名词。于是一个候选读起来像 "加深 Order 接入模块"，而不是 "重构 FooBarHandler"。

它写两个地方。报告去 `<tmpdir>/architecture-review-<timestamp>.html`，在仓库之外。在 grilling 循环期间，它在 `GLOSSARY.md` 里添加或打磨术语，如果文件不存在就创建它。它还提议把一个被拒绝的候选记录成 ADR，这样未来的运行不会再建议它。

## 深度，以及寻找它的报告

这个 skill 建立在一个想法上：**深度**。深模块把大量行为放在一个小而稳定的接口背后。浅模块通过一个几乎和底下代码一样宽的接口暴露它的实现。报告寻找三种浅：

- 纯函数只是为了可测性而被抽出来，而真正的 bug 在调用方如何使用它们上（没有**局部性**）。
- 跨**接缝**泄漏的模块。
- 一个你不开五个文件就无法理解的概念。

对每一种，它提出能修好它的加深方案。

每个候选是一张卡片，包含涉及的文件、摩擦点、一段平实英语的解决方案、以**局部性**和**杠杆**计的收益、一张前后对比图，以及一个强度徽章。

| 徽章 | 对你意味着什么 |
| --- | --- |
| `Strong` | 删除测试清楚地通过，摩擦是真实的。认真对待这些。 |
| `Worth exploring` | 合理的加深，但回报取决于代码接下来往哪走。 |
| `Speculative` | 为完整性而列入。这些你大多可以忽略。 |

报告以一条 **Top recommendation** 结尾，也就是它第一个会做的候选。然后 skill 停下，问你想探讨哪个候选。到那一刻，你还没决定任何事，也没有代码被改动。

## 你选中一个之后会发生什么

当你选中一个候选，一场[grilling](https://aihero.dev/skills-grilling) 会话就在它上面开始。它覆盖约束、什么放在接缝背后、哪些测试能留存，以及加深后的接口该长什么样。那场会话的产物是一个决定，不是一个 diff。从那里适用正常流程：把决定带进 [to-spec](https://aihero.dev/skills-to-spec)，然后 [to-tickets](https://aihero.dev/skills-to-tickets)，然后 [implement](https://aihero.dev/skills-implement)。

## 常见问题

**它用一个想法 grilling 了我一个小时，而不是给我看选项。我能关掉它吗？**

可以。在调用时说明（"别 grilling 我，只显示报告"）。这是关于这个 skill 最常见的抱怨。一位用户喜欢它作为 "获得彻底改进分析的便捷方式"，但在 grilling 循环加上之后，觉得它 "几乎没法用"。在他们的会话里，它提出一个单一方案，然后问了 "10 个或 100 个问题"。设计意图是报告先来，grilling 只在你选定的候选上开始。但较弱的[模型](https://www.aihero.dev/ai-coding-dictionary/model)会直接跳到关于它们第一个想法的访谈。那个帖子里的结果因模型而异很大。这是一个开放 issue，skill 还没有一个文档记载的无 grilling 模式。

**报告以无样式的原始 HTML 打开，没有图。发生了什么？**

报告从 CDN 加载 Tailwind 和 Mermaid，所以打开时需要网络访问。如果有东西拦住那些脚本，页面会在没有报错的情况下坏掉。在报告的案例里，一个安全 hook 要求 SRI 哈希。agent 加上了，但 CDN 给浏览器的字节和给计算哈希的 `curl` 的字节不同，于是浏览器拦住了脚本。离线和锁死的环境有同样的问题。agent 看不到，因为它从不渲染页面。变通办法是要求内联 CSS 和手工构建的 SVG 图，而不用 CDN 设置。这是一个开放 issue。

**它给了我十二个候选。我要在同一场会话里逐个处理，还是开一个新的？**

每个会话用一个候选。如果你在一场对话里处理好几个，[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)会同时被报告、grilling、领域模型编辑和代码改动填满。报告只是临时文件，所以往前带的是候选，不是文件。选一个，grilling 它，把决定带进 `/to-spec`。其余的变成你可以稍后单独领取的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)。把选中的改进放进规格，而不是直接去实现。人们常问这个，而 skill 自己没有为它记载任何工作流。

**我该怎么提示它？**

用你接下来要构建的东西提示它。如果一次大构建要来了，把它指向规格并问 "我们怎么能让这个改动容易做？" 一次没有提示的运行会自己找热点。日常维护那样就行，但一个方向会让报告可操作。

**它在大型遗留代码库上管用吗？**

部分管用。它在缺乏一致结构的大型现存代码库上表现良好，而且在任何一次性结构设置之后，它是推荐的维护工具。但项目失控的用户报告它 "有点帮助，但似乎还是不够"。一位有八年历史遗留代码库的开发者报告模型兜圈子，尽管同一个 skill 在整洁的仓库上能产出干净的图。目前还没有针对那种情况的专门 `/refactor` skill。如果代码库没有共享词汇，先跑 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 造一个。那通常会让这个 skill 的输出好很多。

**它和 `/codebase-design` 有什么不同？**

`/codebase-design` 是一份参考，不是会话驱动。它提供词汇（module、interface、depth、seam、adapter、leverage、locality），这个 skill 使用它。如果你把一个全新的 agent 的 `/codebase-design` 任务给它，它会以一种已知的方式失败。它没有自己的流程可循，于是 agent 发明一个，重新探索代码，在问你任何事之前跑很久。跑这个 skill，让它去用那个。

**它会告诉我代码库没问题吗？**

很少，所以开始前知道这一点。这个 skill 的存在是为了输出发现，所以它倾向于产出候选，而不是得出没问题的结论。用强度徽章来纠正这一点。如果一份报告里每个候选都是 `Speculative`，说明 skill 什么都没找到。

**它在 Codex 或其他框架里管用吗？**

部分管用。探索步骤直接点名 Claude Code 的 `Agent` 工具和 `subagent_type=Explore`。一个没有那个工具的[框架](https://www.aihero.dev/ai-coding-dictionary/harness)可能会跳过并行探索，而不用自己的等价物。skill 仍然运行，但扫描不那么彻底。有人提议过一个框架中立的重写，但没合并。

**我到底怎么在 TypeScript 里实现深模块？**

这个 skill 没有附带好答案。人们常要求一个 `TYPESCRIPT.md`，包含这些原则的具体文件和模块布局，而它不存在。skill 告诉你某个加深属于哪里、接缝背后放什么。你必须自己把它变成包或目录结构。

## 见效的标志

- 候选点名的是你领域的概念，而不是自造的类名："Order 接入模块"，而不是 "FooBarHandler"。
- 候选在你最近编辑过的文件里，而不是在没人碰的仓库角落。
- 运行期间没有代码改动。唯一的新文件是你临时目录里的 HTML 报告。
- 它在报告之后停下，问你要哪个候选。它不会自己继续。
- 每张卡片把收益解释成局部性或杠杆，并说明哪些测试变简单了，而不只是 "这更干净了"。
- 当你出于一个长久的理由拒绝一个候选时，它提议记录一条 ADR，这样下次运行不会再建议它。

## 它在流程中的位置

`improve-codebase-architecture` 是**周期性维护**。你每隔几天在链条之外跑它，来排队工作，而不是执行工作。它的邻居：

- [codebase-design](https://aihero.dev/skills-codebase-design) 拥有每个候选都使用的深度与接缝词汇。
- [grilling](https://aihero.dev/skills-grilling) 在你选中候选后走那棵决策树。
- [domain-modeling](https://aihero.dev/skills-domain-modeling) 在你做决定时保持 `GLOSSARY.md` 和 ADR 是最新的。

它的产物是一个想法，这个想法在 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 或 [to-spec](https://aihero.dev/skills-to-spec) 处回到主构建流程。它在主流程末端的对应物是 [retro](https://aihero.dev/skills-retro)。这个 skill 改善 agent 工作的代码，`retro` 在一次构建后改善它周围的环境（检查、标准、引导文件）。至于哪种情形适合哪个 skill，[ask-matt](https://aihero.dev/skills-ask-matt) 是整个集合的路由器。
