## 它做什么

`code-review` 沿两条轴审查你的工作树与一个你指定的固定点（一个 commit、一个分支、一个 tag、`main`、`HEAD~5`）之间的差异。**Standards** 问代码是否遵循本仓库写代码的方式。**Spec** 问代码是否做了最初那个 issue 或[规格](https://www.aihero.dev/ai-coding-dictionary/spec)要求的事。每条轴在各自的[子 agent](https://www.aihero.dev/ai-coding-dictionary/subagent)里运行，这样两者都看不到对方的推理。

这个 skill 从不合并两条轴，也不给它们重新排序。报告以每条轴各一个最严重问题结尾，拒绝在两者之间选出唯一赢家。一个改动可以通过一条轴而通不过另一条。遵循了每条约定却实现了错误东西的代码，通过 Standards、通不过 Spec。恰好做了[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)要求的事却破坏了仓库约定的代码，情况相反。一份混合的结论会让通过的那条轴掩盖失败的那条。

## 何时使用

输入 `/code-review`，或者当你要求审查一个分支、一个 PR、进行中的工作或任何 "自 X 以来" 的东西时，agent 会自动使用它。

| 你的处境 | 使用 |
| --- | --- |
| 存在一个 diff，你想知道它是否构建得正确*且*是正确的事 | `code-review` |
| 你想在 diff 里猎杀 bug：空值路径、竞态、差一错误 | Claude Code 自带的内置审查，不是这个（见下面的名字冲突） |
| 还没写任何东西，你想以测试优先的方式写出来 | [tdd](https://aihero.dev/skills-tdd) |
| 需要构建一整份规格，包括审查 | [implement](https://aihero.dev/skills-implement)，它自己会调用这个 skill |
| 是整个代码库漂移了，不是一个 diff | [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) |
| 有东西坏了，你不知道为什么 | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |

你必须提供那个固定点。如果你不提供，skill 会要求一个，而不是猜测。在派生任何东西之前，它先检查 ref 能否解析、diff 是否非空，这样打错的分支名会当着你的面失败，而不是在两个子 agent 内部失败。

## 前置条件

Standards 轴什么都不需要。它读仓库记录的任何东西（`CODING_STANDARDS.md`、`CONTRIBUTING.md` 之类），当仓库什么都没记录时退回一条内置基线。

Spec 轴需要一份规格存在且可找到。它按这个顺序查找：

1. commit message 里的 issue 引用（`#123`、`Closes #45`、GitLab 的 `!67`），通过 tracker 文档抓取。
2. 你作为参数传入的一个路径。
3. `docs/`、`specs/` 或 `.scratch/` 下匹配分支或特性名的规格文件。
4. 问你。

第 1 步依赖 tracker 文档，那是 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 写的。没有它，只要你给它一个路径，这条轴仍然工作。完全没有规格时，skill 跳过 Spec 子 agent，报告写 "no spec available"，而不是编造需求。

## 两条轴

| | Standards | Spec |
| --- | --- | --- |
| 问题 | 它构建得正确吗？ | 它是正确的事吗？ |
| 读什么 | 仓库记录的标准，加上异味基线 | 最初的 issue 或规格 |
| 报告什么 | 有据可查的违规（可以是硬性的），以及异味（永远是判断问题） | 缺失或部分实现的需求、范围蔓延、实现错了的需求 |
| 每条发现引用 | 标准文件和规则，或点名的异味加上 hunk | 规格的那一行 |

这个设计是为了避免一个不了解你标准的通用审查 skill。那样的 skill 会把你代码库里刻意的设计标成问题，又漏掉你代码库依赖的不变量。所以在 Standards 轴上，仓库自己的文档是[一手资料](https://www.aihero.dev/ai-coding-dictionary/primary-source)，**仓库永远优先**。

**异味基线**位于仓库标准之下。它是 Fowler 的 _Refactoring_ 第三章里的十二种代码异味：Mysterious Name、Duplicated Code、Feature Envy、Data Clumps、Primitive Obsession、Repeated Switches、Shotgun Surgery、Divergent Change、Speculative Generality、Message Chains、Middle Man、Refused Bequest。每一种都是带标签的启发式判断（"可能的 Feature Envy"），绝不是硬性违规。每一种都说明异味是什么、怎么修，于是一条发现带着修复而来，而不只是一句抱怨。两条轴都跳过你的 linter 已经在强制的东西。

## 常见问题

**它和 Claude Code 自带的 `/code-review` 撞名了。我该怎么办？**

这是这个 skill 报告最多的问题，而且没修。Claude Code 自带一个 `/code-review`，它做的事不一样：它在 diff 里猎杀 bug，而这个检查的是规格合规和仓库标准。当你安装这个库时，两者会有一个胜出，哪个胜出取决于你的安装方式：

- **插件市场。** 每个 skill 都得到一个 `mattpocock-skills:` 前缀，内置的就很难再用无修饰的名字访问。
- **普通 skill 安装。** 本地文件胜出，这个 skill 遮蔽内置的。

推荐的答案是关掉 Claude Code 的内置 skill：在 `~/.claude/settings.json` 里设 `"disableBundledSkills": true`。这省下大量[上下文](https://www.aihero.dev/ai-coding-dictionary/context)，撞名变得无关紧要，而按名字调用 `code-review` 的 skill（[implement](https://aihero.dev/skills-implement)、[implement-spec](https://aihero.dev/skills-implement-spec)）会到达这一个。遮蔽本身可以说是一个 Claude Code [框架](https://www.aihero.dev/ai-coding-dictionary/harness) bug（skill 作者应该可以自由给 skill 起任何名字），所以另一个答案是把本地副本改名。`npx skills update` 会撤销对 frontmatter 的编辑或改名的目录。用户报告的持久变通办法是把 skill 分叉成一个新名字，并把 `code-review` 从受管理的集合里去掉。记下你分叉自哪个 commit，以便手动重新同步。

**它的子 agent 不断再次调用 `/code-review` 并派生更多 agent。**

这是一个已知未修的 bug。几个人复现过，在不止一个框架里。Standards 和 Spec 的提示词没有禁止委派，所以子 agent 能再次找到这个 skill，然后再次扇出。一份报告达到了 50 多个 agent。人们在分叉上应用的修复是在两份子 agent 简报末尾各加一行："不要调用 `/code-review` 或派生额外 agent：直接执行这次审查。" 有些人更愿意在框架层处理，让每个 skill 都继承这道护栏。两者都还没进入发布的 skill。如果你无人值守地跑它，盯着 agent 数量。

**我该在写代码的那场[会话](https://www.aihero.dev/ai-coding-dictionary/session)里跑它吗？**

更该用一个全新的会话。正如一位读者所说："同一个上下文审查自己不是审查，是带着斜杠命令的确认偏误。" 在创作会话里审查的 agent，上下文里带着塑造了代码的每一个假设。一个独立的评审者不会有那些上下文。这也是为什么人们要一个不带内置审查步骤的 [implement](https://aihero.dev/skills-implement)，因为那一步是在刚写出 diff 的会话里跑审查。独立版本是你自己从一个干净的会话里调用 `/code-review`。

**每张工单后跑一次，还是最后跑一次？**

两者都行，skill 不替你决定。每张工单后跑，能让每个 diff 小到 Spec 轴只有一份清晰的规格可查，这也是 `implement` 用的模式。攒到分支末尾再跑，能抓住逐张工单都漏掉的工单之间的相互作用。如果你拿不准，就每张工单后审查，再针对分支起点跑最后一遍。

**这些发现可信吗？**

不核实就不可信。子 agent 的输出是一个假设，不是证据。一个团队报告了十几处文字审查漏掉的破坏性改动。这个 skill 按原样合并两份报告，或略作清理。它不会拿文件逐条重新验证每个论断，所以一条发现可能引用错误的位置，或夸大影响。行动之前先读每条发现上的引用。这个 skill 要求每条发现都带引用（一条标准规则、一个异味加上它的 hunk，或规格的一行），正是这一点让发现可被检查。

**为什么我每次跑它都发现新问题？**

每次修复都加入新代码供审查，而 Standards 轴里需要判断的那一半每次运行给出的结果也不同。一位读者这样描述这个循环："`/code-review` 和 `/improve-code-architecture` 每次总能找到新东西。我实现修复，重跑这些 skill，一次又一次。" 没有收敛保证。把一次通过当成一张线索清单。只对有引用规则支撑的那些采取行动，然后停下。不要把它循环跑到干净为止，因为它永远不会干净。

**它审查我未提交的工作吗？**

审查。它审查自你与固定点的 merge-base 以来的一切：commit、已暂存和未暂存的改动，以及 git 不忽略的新文件。工作树里无关的改动也会被审查，所以先把那些 stash 起来。

## 见效的标志

- 在派生任何子 agent 之前，它拒绝从一个坏的 ref 或一个空 diff 开始。
- 报告以 `## Standards` 和 `## Spec` 下两个独立的块到达，而不是一份合并的清单。
- 每条 Standards 发现都点名你某个仓库文件里的一条规则或十二种异味之一，并引用 hunk；每条 Spec 发现都引用规格的一行。
- 结尾的总结给每条轴各一个最严重问题，并拒绝选出总体赢家。
- 没有规格可用时，Spec 块如实说明，而不是列出它从代码里推断出的需求。

## 它在流程中的位置

`code-review` 是构建链尾部的审查步骤：`grill-with-docs → to-spec → to-tickets → implement → code-review → retro`。它也能独立运行在你指向的任何分支或 PR 上。

- [implement](https://aihero.dev/skills-implement) 是最亲近的邻居。它驱动构建，并在提交前把这个 skill 作为自己的收尾审查调用。[implement-spec](https://aihero.dev/skills-implement-spec) 在整个集成分支上做一次同样的事。
- [retro](https://aihero.dev/skills-retro) 在它之后，并调节它。当一场会话显示审查漏掉了某一类错误时，`retro` 提出检查或 `CODING_STANDARDS.md` 规则，Standards 轴随后读取它。
- [pr](https://aihero.dev/skills-pr) 在审查过的工作提交上去后写 PR 正文。
- [to-spec](https://aihero.dev/skills-to-spec) 和 [to-tickets](https://aihero.dev/skills-to-tickets) 产出 Spec 轴核对的文档，所以一份模糊的规格会让那条轴也模糊。
- [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 是面向整个代码库的对应物，因为这个 skill 只看一个 diff。

当你不确定当下需要哪个 skill 时，[ask-matt](https://aihero.dev/skills-ask-matt) 在整个集合里为你指路。
