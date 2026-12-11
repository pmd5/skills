## 它做什么

`ask-matt` 是本仓库 skill 的路由器。你描述你所在的处境（一个无法开始的想法、一堆涌进来的 bug 报告、一段已经拖了很久的[会话](https://www.aihero.dev/ai-coding-dictionary/session)），它点出合适的 skill 或 skill 序列，外加序列中人的决定落在哪里。

它只推荐，然后停下。它不 grilling、不写[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、不开文件，也不触发它刚点名的 skill；你拿回来的是下一个该输入的东西，由你去输入。它也是本仓库 skill 的一份手写地图，而不是对你已安装内容的扫描，所以它不会把你自己的 skill 或别人的作者的 skill 路由给你。

## 何时使用

你通过输入 `/ask-matt` 来调用它；agent 不会自己使用它。

| 你的处境 | 路由器给回什么 |
| --- | --- |
| 有一个想法，却不知从何下手 | 主流程的开端，以及构建是否小到可以跳过规格 |
| bug 和请求从别人那里涌来 | [triage](https://aihero.dev/skills-triage) 的入口，以及为什么你自己生成的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)不属于那里 |
| 两个看起来可以互换的 skill | 它们之间的界线，而且通常是一条具体的测试，而不是口味问题。[grill-me](https://aihero.dev/skills-grill-me) 还是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，取决于你是否在工作目录里；[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 还是 [wayfinder](https://aihero.dev/skills-wayfinder)，取决于这项努力是否装得进一场会话 |
| 一段很长的会话，和一个关于[上下文](https://www.aihero.dev/ai-coding-dictionary/context)的决定 | 阶段边界上五个选项的有序决策树 |
| 一个你已经选好的 skill | 没什么有用的。直接调用那个 skill。 |

## 前置条件

路由器点名 skill；它不安装它们。它指向的一切都必须已安装，推荐才可操作，而它只知道本仓库里提升过的 skill。

依赖 tracker 的路由（triage、`to-spec`、`to-tickets`、`implement`）假定 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 已经在仓库里配置好了一个 issue tracker。即使在那之前，路由器也会推荐它们。

## 流程，而非 skill

这个 skill 的前导词是 **flow**，是一条*穿过* skill 的路径，而不是单个 skill。当你说出你的处境时，路由器把你放在某个流程的一个步骤上。这给出的答案不同于 "这里是匹配你关键词的 skill"。有五类路由，skill 自己完整描述了它们：

- **主流程**，从想法到交付。grilling、规格、工单、实现（一次一张工单，或者用 [implement-spec](https://aihero.dev/skills-implement-spec) 并行跑整张任务图）、评审，然后 [retro](https://aihero.dev/skills-retro)，后者把构建教到的东西反馈回 agent 的环境。它有两条分支。一条是原型绕道，用于某个问题需要可运行代码才能解决时。另一条是规格与工单的拆分，只有在构建跨不止一场会话时才值它的成本。
- **入口**，用于会产生工作、然后汇入主流程的处境：涌进来的 bug 报告、某个东西坏了、或者一项太模糊太大而无法装进一场会话的努力。
- **代码库健康**，是维护而非特性工作。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 勘察代码里的深化机会，每一个发现都作为一个想法重新进入主流程。
- **独立工具**，位于所有流程之外，你单独使用：原型、问卷、research 运行。
- **底下的词汇层**，其他 skill 在问题出在词而不是流程上时拉进来的两份参考。

## 阶段边界

这个 skill 的另一个关键想法是**阶段边界**。阶段是会话内的一大块工作（[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling)、实现、QA），两者之间的边界是唯一该问 "我该拿这份上下文怎么办" 的地方。阶段中途没什么要决定的：要么继续，要么把剩下的拆给[子 agent](https://www.aihero.dev/ai-coding-dictionary/subagent)。

| 选项 | 何时采用 |
| --- | --- |
| **继续** | 下一阶段原样需要这一阶段的上下文，或者你还有[智能区](https://www.aihero.dev/ai-coding-dictionary/smart-zone)余量。这是唯一能把会话作为[一手资料](https://www.aihero.dev/ai-coding-dictionary/primary-source)保留下来的动作，所以先把它排除掉 |
| **`/clear`** | 你身后的一切都可丢弃。最便宜的选项，但如果你判断错了就无法撤销 |
| **[handoff](https://aihero.dev/skills-handoff)** | 有东西要移动：一个新[框架](https://www.aihero.dev/ai-coding-dictionary/harness)、一个新目录、一位同事、一个阶段中途分叉的支线任务 |
| **子 agent** | 任务范围收得足够紧，可以让你[离开键盘](https://www.aihero.dev/ai-coding-dictionary/afk)时运行 |
| **`/compact`** | 以上都不是。这是默认值，决策树常常落在这里 |

人们常把其中两个搞错，所以路由器给的是顺序而不只是列表。`/handoff` 看上去是跨上下文窗口移动的一般方法，但不是。它给你的只是可移植性。`/compact` 是决策树的最后一个选项，不是第一个，因为它上面的四个选项都更便宜或更精确。

## 常见问题

**难道不该有一份按正确顺序列出 skill 的清单吗？**

人们一直在 README 里要这样一份清单。这个 skill 就是那份清单。一张静态表会说 `wayfinder → to-spec → to-tickets → implement → code-review → retro`，而在大多数情形下这是错的。重要的是那些分支：有没有代码库、构建是否跨会话、靠谈论能不能解决这个问題。代价是路由器是手工维护的，所以落后于仓库。`/grilling` 早在路由器点名它之前就发布了。

**它告诉我一半 skill 没安装。**

这是一个已知 bug，还没修。路由器路由经过的大多数 skill 都设了 `disable-model-invocation: true`，这意味着框架把它们排除在注入 agent 上下文的 skill 列表之外。agent 把那份列表当成完备的，于是报告它们缺失。在一次报告的会话里，它宣称整套规格与工单流程都不存在，然后改道到光秃秃的 `/grilling` 和 `/tdd`。插件的二十七个 skill 里有十六个带这个标志，所以这是常见情形而不是边缘案例。它们是装好了的。照样输入斜杠命令，或者检查 `.claude-plugin/plugin.json`，那才是存在与否的权威。

**它描述了一个 skill 的行为，而那个 skill 并不那么做。**

这也是真 bug，也没修。路由器根据自己对每个 skill 的一行摘要作答，而不是根据 skill 本身。一份详细报告在一次会话里追踪到三处，其中一处仅凭 "把线程变成规格" 这条摘要就推荐跳过 [to-spec](https://aihero.dev/skills-to-spec)。路由器从未打开 `to-spec/SKILL.md`。每一种情形都只在用户反驳后才核实，从不主动。在那里跳过 `to-spec` 代价是一次真正的接缝检查，产出的工单也低估了工作。当路由器就另一个 skill 的行为做出你要据以行动的陈述时，要求它先打开那个 `SKILL.md`。对于地图完全没覆盖的问题也一样，比如是否用[计划模式](https://www.aihero.dev/ai-coding-dictionary/agent-mode)：那个答案是[模型](https://www.aihero.dev/ai-coding-dictionary/model)的推断，不是这里写下的东西。

**为什么它是散文而不是一份编号清单？**

这是一个公允的抱怨。一个开放的 issue 认为大部分路由是确定性的，而叙述让它难以扫读。没有什么阻止你要压缩形式："只给我顺序" 就会给你顺序。散文承载的是条件部分：分支、哪里预期有人的决定、步骤之间哪里该 clear 或 compact。一张扁平的清单恰恰把那些丢掉了。

**它能路由到我自己的 skill 或别人的 skill 吗？**

不能。有三份独立的提议要求做一个读取你本地 `skills/` 目录、从已安装内容里推荐的路由器。`ask-matt` 不是那个。它是一套 skill 的地图，手工维护，对你自己写的或从别处安装的 skill 一无所知。

**它让我去改一个 SKILL.md。**

那个建议常常是对的，但修改很少能持久。有人问它怎么让 [implement](https://aihero.dev/skills-implement) 关闭工单，被告知给那个 skill 加一行，然后立刻看出了问题。`npx skills update` 会覆盖文件，而插件安装是只读的。把常驻行为放进你自己的 `CLAUDE.md` 或 `AGENTS.md`，或者在调用时说出来。你在提示词里做的改动能经受更新。人们就是这样把流程指向 Linear 而不是 GitHub，或者让它指出哪些未完成的工单可以并行。

**它点了一个我没有的 skill，或者漏了一个我有的。**

先查变更日志有没有改名，再假设它没了。`writing-great-skills` 变成了 [writing-for-agents](https://aihero.dev/skills-writing-for-agents)，没有别名；`to-prd` 变成了 [to-spec](https://aihero.dev/skills-to-spec)；`pathfinder` 变成了 [wayfinder](https://aihero.dev/skills-wayfinder)。四个 skill 被彻底退役，并入吸收它们的 skill：`ubiquitous-language`、`design-an-interface`、`qa` 和 `request-refactor-plan`。如果它漏了你有的 skill，那是路由器自身的滞后，如上所述。

## 见效的标志

- 它以点名该输入什么结束，并停在那里，而不是自己开始干活。
- 它给回的路由提到哪里该 clear 或 compact 上下文、哪里预期你评审，而不只是一串 skill 名。
- 两个 skill 接近时，它说明是哪一个以及为什么另一个不适合你。
- 它就另一个 skill 行为做的任何陈述，在轨迹里都表现为它读了那个 skill 的 `SKILL.md`。
- 你从它交回的东西里认出了自己的处境，而不是最接近的通用场景。

## 它在流程中的位置

`ask-matt` 是一个**独立路由器**，位于整个集合之上。它绝不是链条里的一步。它指向每一条链，而其他文档页都链接回它，这样谁都不必重画那张图。从这里你最常落到 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)（主流程的开端），或者 [triage](https://aihero.dev/skills-triage)（为已到达的工作而非你发起的工作准备的入口）。

它是它所描述 skill 的一份[二手资料](https://www.aihero.dev/ai-coding-dictionary/secondary-source)。当路由器和某份 `SKILL.md` 不一致时，以 `SKILL.md` 为准。
