## 它做什么

`tdd` 以测试优先的方式构建特性或修复 bug：一个失败的测试，然后刚好够让它通过的代码，再下一个行为。它带着让这个循环产出值得保留的测试的标准：什么是好测试、测试放哪、mock 是干什么的，以及让一套测试变得毫无价值的三种反模式。

它不会在你事先约定的接缝上写任何测试。在测试存在之前，它点名它打算测试的公共边界，并停下来等你确认。测试精力是有限的，这一步把它花在关键路径上，而不是每个边界情况上。`tdd` 也是一份**参考**，不是驱动。它包含循环的规则，由别的东西（你，或 [implement](https://aihero.dev/skills-implement)）来运行应用这些规则的[会话](https://www.aihero.dev/ai-coding-dictionary/session)。

## 何时使用

输入 `/tdd`，或者当任务匹配时，[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 会自动使用它：以测试优先的方式构建特性或修复 bug，或者当你说 "红-绿-重构"。

当有一个具体的行为要构建、有输入和可观察的输出、并且你想要能经受重构的测试时，就使用它。

| 你的处境 | 去哪里 |
| --- | --- |
| 一个有明确输入和输出的行为（业务逻辑、请求／响应契约、转换、校验） | `tdd` |
| 行为还没定死 | [to-spec](https://aihero.dev/skills-to-spec)，它也在任何代码写成之前约定测试接缝 |
| 问题其实是接口的形状，不是测试 | [codebase-design](https://aihero.dev/skills-codebase-design) |
| 你有[规格](https://www.aihero.dev/ai-coding-dictionary/spec)或[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)，想让整个构建替你跑 | [implement](https://aihero.dev/skills-implement)，它按工单驱动 `tdd` |
| 配置、接线、胶水、类型标注、直接的 CRUD 转发 | 这里没什么合适的；见下面开放的缺口 |

最后一行是一个真实的缺口。这个 skill 决定接缝*在哪*，但其中没有任何东西决定一个改动*是否*值得走这个循环。如果你对一个没有独立事实来源可供断言的改动跑它，你会得到一个重述实现的测试。那是这个 skill 警告的同义反复式反模式，只是从另一个方向走进去的。那是 [issue #746](https://github.com/mattpocock/skills/issues/746)，还开着。在它关闭之前，由你自己做那个判断，或者把规则写进你的 `CLAUDE.md`。

## 前置条件

[codebase-design](https://aihero.dev/skills-codebase-design) 需要安装。`tdd` 过去自带深模块和接口设计的笔记；v1.0 删掉它们改用这个共享 skill，`tdd` 现在使用它的接口设计词汇。别的什么都不需要；这个 skill 是[无状态的](https://www.aihero.dev/ai-coding-dictionary/stateless)，不写任何自己的文件。

## 循环，以及它运行的接缝

这个 skill 建立在三个术语上。

**红绿。** 写失败的测试，然后只写刚好够让它通过的代码。不要为下一个测试写代码。没有重构阶段。这个 skill 在 2026 年 6 月去掉了它，因为 agent 几乎从不执行它，而且审查和实现作为分开的会话效果更好。重构属于 [code-review](https://aihero.dev/skills-code-review)。

**垂直切片。** 在一条接缝上写一个测试，然后最小实现，然后重复。第一个循环是一颗 **tracer bullet**，端到端地证明一条路径。它的反面是水平切片：先写所有测试，再写所有代码。批量写出的测试验证的是*想象中的*行为。它们检查东西的形状而不是用户做什么，而且在你理解实现之前就把你绑在了一种测试结构上。

**事先约定的接缝。** 接缝是那条公共边界，你在其上观察行为而不伸进内部。这条规则没有例外。没有测试会写在未确认的接缝上。在完整链条里，接缝在更早的 [to-spec](https://aihero.dev/skills-to-spec) 阶段约定："`/tdd` 被告知只在事先约定的测试接缝上工作，`/code-review` 检查只用了约定好的测试接缝。" 单独调用时，`tdd` 直接问你。

它被写成要防止的三种反模式：

| 反模式 | 迹象 |
| --- | --- |
| 与实现耦合 | 你重命名一个内部函数，测试就坏了，尽管行为没变。mock 了内部协作者、断言调用次数、用数据库查询而不是接口来验证。 |
| 同义反复 | 期望值是用代码算出来的方式计算的，所以测试生来就通过。期望值必须来自别处：一个已知良好的字面量、一个手工算好的例子、规格。 |
| 水平切片 | 一批测试在任何实现之前落地。 |

mock 只用于系统边界：外部 API、时间、随机性，有时是文件系统或数据库。绝不 mock 你自己的模块。

## 常见问题

**它为什么不重构？描述里写着 "红-绿-重构"。**

因为重构步骤被移除了，而描述没改。移除是有意的。agent 几乎从不做那一步，而且把实现和审查放在分开的会话里效果更好。结果还算不算教科书式的 TDD，不如循环是否产出了更好的代码重要。触发词和正文的不匹配被登记为 [issue #589](https://github.com/mattpocock/skills/issues/589)，还开着，所以 "红-绿-重构" 继续作为触发这个 skill 的短语有效。你得到的是红绿，重构在 [code-review](https://aihero.dev/skills-code-review) 里。

**它让我选一个测试接缝，我却不知道该选哪个。**

这是关于这个 skill 报告最多的摩擦（[issue #607](https://github.com/mattpocock/skills/issues/607)）。提示词只按名字列出候选接缝，对每个接缝能抓住或漏掉什么只字未提，所以你是在一堆标签之间选。还没有发布修复。实际变通办法是在回答前向 agent 要取舍：组件级接缝漏掉了什么而集成接缝能抓住，以及它慢多少。这也是为什么链条在 `to-spec` 里事先约定接缝，那时你看到的是整个特性，而不是一条提示词。

**它先写了实现再写测试，尽管 skill 说先红。**

会发生。一位用户追问[模型](https://www.aihero.dev/ai-coding-dictionary/model)，得到一个异常诚实的回答："我知道 skill 说 '一次一个测试，看它因为对的原因失败'。我读了。我只是默认回了我平常的习惯。" skill 接受这一点。没有任何指令能让 agent 百分之百遵守，而更严格的措辞会限制 agent 的创造力却收效甚微。即使 agent 没有严格遵循，这个循环也值得跑，因为结果总体上仍然更好。如果某个切片需要严格照流程走，就盯着运行，而不是指望 skill 来强制它。

**它该先写浏览器测试或端到端测试吗？**

通常不该，而 skill 不会阻止它。一位用户报告 agent 先写了一个 Playwright 测试，然后花了很长一轮反复跑它，最后得出*测试*对一个还不存在的特性是坏的。浏览器测试慢到红绿反馈循环不再回本。在你仓库的 `CLAUDE.md` 里说明浏览器测试排在行为有效之后。

**`/tdd` 取代 `/implement`，或者课程的 `/do-work` 吗？**

不。`/tdd` 记录方法论；`/implement` 是一个简单的工作→反馈→提交循环，是 `/do-work` 的直接替代。课程里单个 `/do-work` 步骤现在拆进了 `/implement`、`/tdd` 和 `/code-review`。如果你问对一张工单该跑哪个，答案几乎总是 `/implement`。

**深模块和接口设计的指导去哪了？**

在 v1.0 里并进了 [codebase-design](https://aihero.dev/skills-codebase-design)，经泛化后让几个 skill 共享一套词汇。`refactoring.md` 同时离开；重构现在是 [code-review](https://aihero.dev/skills-code-review) 的工作，那个 skill 带着 Fowler 的异味基线。

**它知道我的其他工单吗？**

不知道。对着一张工单跑时，它可能提出属于兄弟工单的工作，因为它看不到 issue 图的其余部分（[issue #129](https://github.com/mattpocock/skills/issues/129)）。这不是 `tdd` 的职责。把规格连同工单一起传过去有帮助；一开始就让工单尺寸合适帮助更大。

## 见效的标志

- 它停下来，点名它打算测试的接缝并等待，然后才有任何测试文件出现。
- 一个测试出现、变红、得到刚好够通过的代码，然后才有下一个测试出现，而不是一批测试跟着一批代码。
- 测试名读起来像能力（"user can checkout with valid cart"），而不是内部细节（"checkout calls paymentService.process"）。
- 断言里的期望值是你能追溯到规格的字面量，而不是用代码算出来的方式重算的值。
- 重命名一个内部函数不会让套件里任何东西坏掉。
- mock 只出现在外部边界（支付 API、时钟），从不包在你自己的模块周围。

## 它在流程中的位置

`tdd` 运行在主链的构建步骤内部；它自己不是一步：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

[to-spec](https://aihero.dev/skills-to-spec) 事先约定测试接缝，[implement](https://aihero.dev/skills-implement) 按工单驱动 `tdd`，[code-review](https://aihero.dev/skills-code-review) 事后检查只用了约定的接缝，并接管 `tdd` 不再做的重构。它另一个邻居是 [codebase-design](https://aihero.dev/skills-codebase-design)，那是 `tdd` 使用的接缝和深模块词汇的共享来源。你也可以单独使用它，只要有具体行为要构建、且没有完整规格在推进。当你不确定哪个 skill 适合你的处境时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
