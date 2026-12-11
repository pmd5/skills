## 它做什么

`domain-modeling` 在你做设计的过程中构建并打磨一个项目的**通用语言**。它质疑与词汇表冲突的术语，在你用了含糊的词时要求一个精确的词，并用一个具体场景检验一种关系，直到边界精确为止。

它是**主动**的纪律，不是被动的。任何 skill 都能读 `GLOSSARY.md` 来借用它的词汇。这个 skill 用于你正在*改变*模型的时候，这就是它打断你的原因。它在你敲定一个术语的当下、在对话中途，就把它写进 `GLOSSARY.md`，而不是最后产出一份整洁的词汇表。最后写出的词汇表是一场[会话](https://www.aihero.dev/ai-coding-dictionary/session)的总结；内联的版本才是会话的产物。

## 何时使用

输入 `/domain-modeling`，或者当任务匹配时，agent 会自动使用它。实际上，自动调用是这个 skill 最弱的部分。当 `grill-with-docs` 或 `wayfinder` 说要加载它时，[模型](https://www.aihero.dev/ai-coding-dictionary/model)常常加载了 `grilling` 而跳过了这一个。如果一场[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 会话跑完，`GLOSSARY.md` 却没变，那就是发生了这种情况。和另一个 skill 一起按名字调用它。

当*词*是问题时使用它：

| 处境 | 动作 |
| --- | --- |
| 两个人对 "cancellation" 理解不同 | `domain-modeling`：选定规范术语，把另一个列在 `_Avoid_` 下 |
| "Account" 在三个文件里干三件事 | `domain-modeling`：把它拆成 Customer 和 User |
| 你刚做了一个难以逆转的架构选择 | `domain-modeling`：如果这个选择够格，它提供一条 ADR |
| 问题在模块的*形状*：接缝在哪、接口有多深 | [codebase-design](https://aihero.dev/skills-codebase-design) |
| 你想在构建前把整个计划盘问一遍 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，它在底下驱动这个 skill |
| 你想查一个术语，而不是改它 | 什么都不用。读 `GLOSSARY.md`。它就是个文件。 |

## 前置条件

前期什么都不需要。这个 skill 写进两个地方，两者都懒创建：

- 仓库根目录的 **`GLOSSARY.md`**。当你敲定第一个术语时，skill 创建它。在一个根目录有 `GLOSSARY-MAP.md` 的仓库里，术语改而进入该图指向的按上下文的 `GLOSSARY.md`。
- **`docs/adr/`**。skill 在第一条够格的 ADR 出现时创建它。

开始之前不需要任何东西存在，skill 也不提前创建任何东西。

## 两种产物，两道门槛

词汇表和 ADR 的门槛不同。这个 skill 的大部分麻烦来自把它们搞混。

| | `GLOSSARY.md` | `docs/adr/NNNN-slug.md` |
| --- | --- | --- |
| 容纳 | 术语。一个东西**是**什么，一两句话，被拒绝的同义词列在 `_Avoid_` 下 | 一个决定，一到三句话：上下文、选择、理由 |
| 写入门槛 | 一个含糊的术语变得规范 | **三者齐备**：难以逆转、缺少上下文会令人意外、是一个真实取舍的结果 |
| 何时写 | 内联，在术语敲定的当下 | 提供，而非假定 |
| 绝不容纳 | 实现细节、一份[规格](https://www.aihero.dev/ai-coding-dictionary/spec)、草稿本、通用编程概念 | 这场会话里每个选择的日记 |

ADR 的三个测试缺一个，就没有 ADR。一个容易逆转的决定只会被逆转；一个不令人意外的决定没人在意；一个没有真实备选的决定，记录的只是你做了显而易见的事。

`GLOSSARY.md` 的规则最重要，因为它是实践中会被打破的那条。**它是一份词汇表，仅此而已。** 如果不加约束，模型会把 "写到 `GLOSSARY.md`" 当成把你给的每一个答案都持久化下来的许可，于是文件变成一份不断增长的规格。这是这个 skill 在多个模型上报告最多的问题。

## 交叉引用，以及它的边界

当你陈述某样东西如何工作时，skill 检查代码并指出任何矛盾。"你的代码取消的是整个 Order，但你刚说部分取消是可能的，哪个对？" skill 在改动语言或代码之前，先把两者大声地对齐。

它只交叉引用**代码**和已提交的 `GLOSSARY.md` 与 ADR，别的都不引用。它不搜索你的 issue tracker。如果你的团队几个月前在一张已关闭的 issue 里争论出一个命名冲突并解决了，skill 会当作新鲜事再次提出。[有一份开放的请求](https://github.com/mattpocock/skills/issues/717)要修这个。在那之前，变通办法是把指令放进你自己的 `docs/agents/domain.md`，那些 skill 本来就会读它。

## 常见问题

**我的 `GLOSSARY.md` 有 500 行、1000 行、3000 行。怎么办？**

篇幅是一个症状。原因是文件吸收了本不属于词汇表的实现细节和决定。修复是一条直接指令：`/grill-with-docs make my GLOSSARY.md more concise and remove any implementation details from it`。对一个臃肿的文件跑它，大部分会消失。只有当文件已经精简、却仍覆盖读者不想同时记住的两个领域时，才用 `GLOSSARY-MAP.md` 拆分它。拆一个臃肿的文件，只会得到几个臃肿的文件。这个 skill 在这方面的指导还不足以从一开始就防止增长，跟踪这件事的 issue 还开着。

**我需要一个 `GLOSSARY.md` 还是一个 `GLOSSARY-MAP.md`？**

先用一个 `GLOSSARY.md`。数[限界上下文](https://martinfowler.com/bliki/BoundedContext.html)，而不是数包：一个有二十个包的 monorepo 可以共享一种语言。当同一个词在仓库的两个部分含义不同、而且两种含义都对时，改用 `GLOSSARY-MAP.md`。要拆，就运行 `/domain-modeling split GLOSSARY.md by bounded context`。每个上下文得到自己的 `GLOSSARY.md`，根目录的图链接到它们。

**为什么叫 `GLOSSARY.md` 而不是 `CONTEXT.md`？**

在 1.3.0 之前它叫 `CONTEXT.md`（以及 `CONTEXT-MAP.md`）。这个文件是一份词汇表、仅此而已，所以 `GLOSSARY.md` 说明了这一点，而且正如一位读者所说，"对 AI agent 来说，一切都是[上下文](https://www.aihero.dev/ai-coding-dictionary/context)"。如果你的仓库还有 `CONTEXT.md`，重新跑 `/setup-matt-pocock-skills`：它会提议 `git mv` 这个文件并更新 `docs/agents/domain.md`。整套 skill 里的每一个都找 `GLOSSARY.md`，所以保留旧名字意味着要给它们全部打补丁。

**`/ubiquitous-language` 去哪了？**

它被移除了，不是被弃用。它的工作并进了 `domain-modeling`，后者持续维护整个模型，而不是从一场会话里倒出一份词汇表。词汇的强制现在更重要了，而不是更不重要。它运行在 grilling、triage 和制图之下，而不是一个你得记着去跑的独立步骤。

**怎么为一个没有词汇表的代码库搞出一份？**

明确要求，而不是等它积累。`/grill-with-docs help me scaffold my existing repo with a GLOSSARY.md` 是有文档记载的路径。预期一场很长的盘问。一位用户报告在文件成形前被问了 50 多个问题。在一个遗留代码库上，顺带使用会把词汇表建得非常慢。

**我能保留领域模型而用自己的 ADR 格式吗？**

今天不太干净。词汇表那一半和 ADR 那一半装在一个 skill 里，所以一个已有 ADR 约定（不同模板、不同位置、不同命名）的团队，会拿到与自家风格冲突的指令。当前的选项是本地复制这个 skill 再编辑它，或者在仓库自己的 agent 文档里覆盖 ADR 约定。把两者拆开是[一份开放的请求](https://github.com/mattpocock/skills/issues/557)。

**词汇表真的值得吗？它又多一个要审的产物，还会过时。**

有时不值得。DDD 越靠近实现，用处越小。回报在上游，在命名和概念对齐，而不在聚合和分层仪式。同义词控制在命名边界上才重要：模块名、表名、状态枚举、issue 标题、CLI 命令。而在普通散文里则没那么重要。还有一种反对意见说，领域术语压缩的是*已经共享它们的人之间*的沟通，而 agent 对平实英语描述的反应是一样的。按这种读法，词汇表的价值在于让你和评审者与 agent 所做的事保持一致，而不是让 agent 更好。在一天就能完成的构建上，跳过它。而一份未经评审、由 agent 写出的词汇表比没有更糟：它塞满自信的论断，后面的会话把它们当成真的。

**它能把我含糊的提示词变成领域语言吗？**

不能，也没有做一个能这么做 skill 的计划。一份你自己都不理解的领域语言，写下来也毫无意义。这个 skill 在你已经理解之后强制精确；它不发明你没有的词汇。相关的陷阱是用了领域词却没做建模。在错误的概念之上放上对了的名词，产出的东西读起来正确，其实不然。

## 见效的标志

- 它在你说到一半时拦住你，问你指的是两个东西里的哪一个，而不是选一个继续往下走。
- `GLOSSARY.md` 在对话*过程中*变化，而不是在结尾集中爆发一次。
- 它拒绝为你明天就能撤销的事情写 ADR，并说明三个测试里哪个没过。
- 新条目用一两句话定义一个东西*是*什么，并在 `_Avoid_` 下点名你放弃的词。
- 当你的代码和你的话不一致时，它把你的代码引用给你看。
- `GLOSSARY.md` 变短和变长的频率一样高。

## 它在流程中的位置

`domain-modeling` 是一个**模型调用的参考**，它*在*其他 skill *之下*运行的时候，比它单独运行的时候更多。[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 通过一场 grilling 会话驱动它，[wayfinder](https://aihero.dev/skills-wayfinder) 在制图时加载它，[triage](https://aihero.dev/skills-triage) 用它让[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)保持项目自己的措辞，[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 在决定敲定时调用它。它最亲近的兄弟是 [codebase-design](https://aihero.dev/skills-codebase-design)。两者合起来是其他一切底下的词汇层：这一个管*领域*，那一个管模块的*形状*。它也可直接到达，当你想要这套纪律、却不想承诺走那个通常会加载它的 skill 的步骤时。当你不确定该用哪个 skill，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
