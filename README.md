<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 给真正工程师用的 Skills

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

这些是我每天用来做真正工程工作的 agent skills，而不是凭感觉写代码（vibe coding）。

开发真正的应用很难。像 GSD、BMAD 和 Spec-Kit 这类方法试图通过接管流程来帮忙。但它们在接管的同时，也拿走了你的控制权，让流程里出现的 bug 难以定位。

这些 skill 的设计目标是小而精、易于改造、可自由组合。它们适用于任何模型，基于数十年的工程经验。尽管去折腾它们，把它们变成你自己的东西，尽情享受。

如果你想跟进这些 skill 的更新，以及我新创建的 skill，可以加入约 60,000 名开发者，订阅我的 newsletter：

[订阅 Newsletter](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒搞定）

插件会自动更新。[skills.sh](https://skills.sh/mattpocock/skills) 则把可编辑的文件复制进你的项目，需要你手动更新。每个 agent 只选一种安装方式，因为两种都装会让每个 skill 出现两次。

### 1. 获取 skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，只需一次，在 `~/.copilot/settings.json` 中加入：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中，运行 **Chat: Install Plugin From Source** 并输入 `https://github.com/mattpocock/skills`。它每天更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令来更新。

</details>

<details>
<summary><strong>其他任意 agent，或需要可编辑文件</strong>（手动更新）</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

当安装程序询问要安装哪些 skill 时，务必包含 `setup-matt-pocock-skills`。要更新时运行 `npx skills@latest update`，并重新运行 `add` 以获取新 skill。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的 agent 里，每个仓库运行一次。它会：

- 询问你想用哪个 issue tracker（GitHub、GitLab、本地文件，或你描述的任何其他方式）
- 询问你在 triage 时给工单打上哪些标签（`/triage` 会使用标签）
- 询问你想把我们创建的文档保存在哪里

### 3. 搞定，可以开始了

## 为什么需要这些 Skills

我创建这些 skill，是为了解决我在 Claude Code、Codex 和其他编码 agent 身上看到的常见失败模式。

### #1：Agent 没有按我想要的方式做事

> "没有人能确切知道自己想要什么"
>
> David Thomas & Andrew Hunt，[The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**：软件开发中最常见的失败模式是认知不对齐。你以为开发者知道你想要什么，然后你看到他们做出来的东西，才意识到他们根本没理解你。

在 AI 时代也是如此。你和 agent 之间存在沟通鸿沟。解决办法是一次**拷问式访谈（grilling session）**，让 agent 就你要构建的东西向你提出详细问题。

**解决办法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md)：用于非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)：与 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 相同，但增加了更多好用的功能（见下文）

这些是我最受欢迎的 skill。它们帮你在动手之前与 agent 达成一致，并深入思考你要做的改动。每次想做改动时都使用它们。

### #2：Agent 太啰嗦

> 有了通用语言，开发者之间的对话和代码中的表达都源自同一个领域模型。
>
> Eric Evans，[Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题**：在项目开始时，开发者和为软件买单的人（领域专家）通常说着不同的语言。

我和我的 agent 也有同样的张力。agent 通常被直接丢进一个项目，被要求边做边搞懂行话。所以它们会用 20 个词去表达 1 个词就够的意思。

**解决办法**是建立一门共享语言。它是一份帮助 agent 解码项目中行话的文档。

<details>
<summary>
示例
</summary>

这里有一个来自我 `course-video-manager` 仓库的[术语表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)示例（在那个固定的 commit 上仍叫 `CONTEXT.md`，那是 skill 重命名约定之前的事）。哪个更容易读？

- **之前**：“当课程中某个章节里的一节课被设为『真实』（即在文件系统中占有一个位置）时，就会出现问题。”
- **之后**：“物化级联（materialization cascade）出了问题。”

这种简洁会在一次次会话中持续带来回报。

</details>

这内置在 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 中。它是一次拷问式访谈，但同时帮你与 AI 建立共享语言，并把难以解释的决策就地记录到 ADR 中。

很难解释这有多强大。它可能是这个仓库里最酷的技巧。试试看。

> [!TIP]
> 共享语言除了减少啰嗦，还有很多其他好处：
>
> - **变量、函数和文件的命名保持一致**，都使用共享语言
> - 因此，agent **更容易浏览代码库**
> - agent 在思考时**消耗的 token 也更少**，因为它能使用更简洁的语言

### #3：代码跑不起来

> "始终采取小而审慎的步骤。反馈的速度就是你的速度上限。永远不要接手太大的任务。"
>
> David Thomas & Andrew Hunt，[The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**：假设你和 agent 就构建什么达成了一致。当 agent **依然**产出垃圾时，会发生什么？

是时候检查你的反馈回路了。如果对你产出的代码实际如何运行没有反馈，agent 就是在盲飞。

**解决办法**：你需要一整套常见的反馈回路：静态类型、浏览器访问和自动化测试。

对于自动化测试，红-绿-重构（red-green-refactor）循环至关重要。agent 先写一个失败的测试，然后修复它。这为 agent 提供稳定的反馈，从而产出好得多的代码。

我构建了一个 **[`/tdd`](./skills/engineering/tdd/SKILL.md) skill**，你可以把它接入任何项目。它鼓励红-绿-重构，并给 agent 大量关于什么算好测试、什么算坏测试的指导。

对于调试，我还构建了 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** skill，它把最佳实践的调试方法包装成一个有纪律的循环，并逐阶段设卡。

### #4：我们做成了一坨泥球

> "每天都要投资于系统的设计。"
>
> Kent Beck，[Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "最好的模块是深的。它们让大量功能可以通过一个简单的接口访问。"
>
> John Ousterhout，[A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题**：大多数用 agent 构建的应用都很复杂，难以修改。因为 agent 能极大加速编码，它们也加速了软件熵增。代码库以前所未有的速度变得越来越复杂。

**解决办法**是一种全新的 AI 驱动开发方式：关心代码的设计。

这渗透在这些 skill 的每一层：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 在创建 spec 之前会追问你要改哪些模块

而关键的是，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 会审视代码库中的深化机会，并把候选清单交给你。我建议每隔几天就在你的代码库上运行一次。它是一次勘察，不是一次救援：对于一个真正陈旧的代码库，它会找到真实的候选点，但不会替你把泥球解开。

### 总结

软件工程的基本功比以往任何时候都重要。这些 skill 是我把这些基本功浓缩成可重复实践的最大努力，帮你交付职业生涯中最好的应用。尽情享受。

## 参考

这些 skill 在一个维度上划分：谁能调用它们。**用户调用（User-invoked）**的 skill 只有当你输入它们时才可触达（例如 `/grill-me`）；它们的工作是编排。**模型调用（Model-invoked）**的 skill 既可以由你调用，也可以在任务合适时被 agent 自动使用；它们承载可复用的纪律。用户调用的 skill 可以调用模型调用的 skill，但绝不能调用另一个用户调用的 skill。

### Engineering（工程）

我每天用于代码工作的 skill。

**用户调用**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：询问哪种 skill 或流程适合你的处境。它是本仓库中所有用户可调用 skill 的路由器。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：拷问式访谈，同时构建你项目的领域模型，打磨术语，并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：让 issue 在一系列 triage 角色组成的状态机中流转。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库寻找深化机会，以可视化的 HTML 报告呈现，然后对你选中的那个进行拷问式梳理。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为本仓库配置工程类 skill（issue tracker、triage 标签、领域文档布局）。在使用其他工程 skill 之前，每个仓库运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：把当前对话变成一份 spec 并发布到 issue tracker。不做访谈，只综合你已经讨论过的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：把任意计划、spec 或对话拆分成一组环环相扣的工单，每张工单都声明其阻塞依赖，可以写成文本文件，也可以在真正的 tracker 上写成原生的阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：构建由 spec 或一组工单描述的工作，在预先约定的接缝处驱动 `/tdd`，并在提交前用 `/code-review` 收尾。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一个集成分支上实现整份 spec。把工单当作任务图来处理，在就绪前沿上运行实现者子 agent 以获得最大并发，最后用 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：规划一大块单个 agent 会话装不下的工作，把它变成 issue tracker 上由决策工单组成的共享地图，然后一次解决一张，直到通往目的地的路清晰起来。
- **[retro](./skills/engineering/retro/SKILL.md)**：在一次会话之后，对编码 agent 的环境提出改进建议（导航、自动检查、编码标准、引导文件、工具），最严重的排在最前。

**模型调用**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一个一次性的原型来回答某个设计问题，要么是一个可分享的、用于回答状态/逻辑问题的单 HTML 文件，要么是几个可以从同一路由切换的、截然不同的 UI 变体。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能退化的有纪律的诊断循环：建立一个针对该 bug 会变红的反馈回路 → 最小化 → 提出假设 → 插桩 → 修复 → 回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：针对高可信度的一手来源调查一个问题，并把发现以带引用的 Markdown 文件形式记录在仓库里，作为后台 agent 运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：测试驱动开发，采用红-绿-重构循环。一次一个垂直切片地构建功能或修复 bug。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动构建并打磨项目的领域模型：用术语表校验术语，用边界场景做压力测试，并就地更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：设计深模块的共享纪律和词汇：小接口背后承载大量行为，放在干净的接缝处，可通过该接口测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)**：对某个固定点之后的 diff 做两轴评审：**标准**（是否遵循仓库的编码标准，外加 Fowler 坏味道基线？）和 **Spec**（是否忠实实现了最初的 issue/spec？），以并行子 agent 运行，让两者互不污染。
- **[pr](./skills/engineering/pr/SKILL.md)**：PR 正文应该采用的形态：一个能让改动一目了然的最小可视化摘要、能证明其可用的前后证据，以及一个合并风险判断（单向门还是双向门，外加影响范围）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成一个交互式 bash 向导，引导人完成只有人才能执行的步骤：配置基础设施、设置凭据或 CI 密钥、走过陌生的第三方面板，或运行一次性的迁移或切换。

### Productivity（生产力）

通用的工作流工具，不针对特定代码。

**用户调用**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：对一个计划或设计进行不留情面的访谈，直到设计树的每个分支都被解决。
- **[handoff](./skills/productivity/handoff/SKILL.md)**：把当前对话压缩成一份交接文档，让另一个 agent 能接手工作。
- **[teach](./skills/productivity/teach/SKILL.md)**：在多个会话中教用户一项新技能或概念，把当前目录当作有状态的教学工作区。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：把你无法独自回答的决策变成一份 Markdown 问卷，交给唯一能回答的人，异步填写，或在会议上一起填。它拷问你的是发送环节（发给谁、你需要拿回什么），而非主题本身。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：当一条信息没被理解时立刻触发。agent 用你缺失的上下文、用大白话、用你 `GLOSSARY.md` 里的词汇重新表述它。

**模型调用**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：对一个计划、决策或想法进行不留情面的访谈，直到设计树的每个分支都被解决。它是 `grill-me`、`grill-with-docs`、`triage`、`wayfinder` 和 `improve-codebase-architecture` 背后可复用的访谈原语。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：为 agent 写文档：skill、AGENTS.md/CLAUDE.md，以及 agent 通过指针触达的任何文档。
