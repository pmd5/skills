## 它做什么

`codebase-design` 固定你用来设计一个模块的词：**module**、**interface**、**depth**、**seam**、**adapter**、**leverage**、**locality**。它精确定义每一个，禁用松散的替代表达（"component"、"service"、"API"、"boundary"），并陈述由此而来的少量原则。

它是一份参考，不是一个流程。它不跑循环、不产出产物、也从不停下来问你问题。其他每个触及设计的 skill 都用它的词汇。单独使用它，它给你这些词然后就停下。调用前先知道这一点。如果你把一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)指向一个既没有流程也没有停止规则的 skill 并说 "开始"，agent 会自己发明一个流程。下面的问题展示了那会是什么样子。

## 何时使用

输入 `/codebase-design`，或者当设计任务匹配时，agent 会自动使用它。

当你已经知道要重新设计哪部分代码、需要思考它的形状时，就使用它：接缝放哪、接口能小到什么程度、一次抽取是否减少了调用方的复杂度。也可以用它来平息一场关于某个设计词含义的争论。

有几个 skill 和它很接近。按你的问题来选：

| 问题 | skill |
| --- | --- |
| 单个模块的形状：它的接口、接缝、深度 | `codebase-design` |
| *领域本身的词*："account" 有三种含义，两个人对 "cancellation" 理解不同 | [domain-modeling](https://aihero.dev/skills-domain-modeling) |
| 你还不知道要重新设计*哪个*模块 | [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture)（找出候选者的勘察） |
| 你想要设计被争论，而不只是被命名 | [grilling](https://aihero.dev/skills-grilling) |
| 有一个具体行为要构建，你想要能经受重构的测试 | [tdd](https://aihero.dev/skills-tdd) |

## 词汇表

这份词汇表就是这个 skill。skill 用其他术语来定义每一个术语，并给出它替换掉的那个词。

| 术语 | 含义 | 不要说 |
| --- | --- | --- |
| **Module（模块）** | 任何有接口和实现的东西。刻意与规模无关：一个函数、一个类、一个包、一个跨层的切片。 | unit、component、service |
| **Interface（接口）** | 调用方为正确使用它而必须知道的一切：类型签名，加上不变量、顺序约束、错误模式、必需配置、性能特征。 | API、signature |
| **Depth（深度）** | 接口上的杠杆：调用方或测试每学一个单位的接口，能驱动多少行为。**深**：小接口背后有大量行为。**浅**：接口几乎和实现一样复杂。 | 无 |
| **Seam（接缝）** | Michael Feathers 的术语：一个你可以在不编辑某处的情况下改变其行为的位置。它是接口的*位置*，放在哪是独立于背后放什么的决定。 | boundary |
| **Adapter（适配器）** | 在接缝处满足某个接口的具体事物。它命名的是一个角色，而非一类东西：内存假对象和 Postgres 仓储都是适配器。 | 无 |
| **Leverage（杠杆）** | 调用方从深度中得到的：每学一个单位接口获得更多能力。 | 无 |
| **Locality（局部性）** | 维护者从深度中得到的：改动、bug 和验证都待在一个地方，所以一次修复覆盖所有调用方。 | 无 |

这个 skill *没有*把深度定义为实现行数与接口行数之比，那是 Ousterhout 自己的定义。那个指标奖励给实现灌水，所以这个 skill 改用 "深度即杠杆"。

## 四条原则

- **深度是接口的属性，不是实现的属性。** 一个深模块内部可以由小型可替换部件构成。调用方只是看不到它们。一个模块可以有自己的测试使用的内部接缝，以及在它接口处的一个外部接缝。
- **删除测试。** 想象删掉这个模块。如果复杂度消失了，这个模块只是个传递者。如果复杂度在 N 个调用方那里重新出现，这个模块藏的是真正的复杂度。
- **接口就是测试面。** 调用方和测试穿过的是同一条接缝。如果你想测试*越过*接口，说明这个模块的形状错了。
- **一个适配器意味着一条假想的接缝。两个适配器才意味着一条真实的接缝。** 在有东西跨越它发生变化之前，不要切出一条接缝。单适配器的接缝只是间接层。

两份辅助文档讲得更深，skill 按需而非预先读取它们。[DEEPENING.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DEEPENING.md) 把一个候选者的依赖分成四类（进程内、本地可替换、远程但自有、真正的外部），因为类别决定了你如何跨接缝测试那个被加深的模块。[DESIGN-IT-TWICE.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DESIGN-IT-TWICE.md) 启动并行的[子 agent](https://www.aihero.dev/ai-coding-dictionary/subagent)，为同一个模块产出三个或更多截然不同的接口，然后在深度、局部性和接缝位置上比较它们。

## 常见问题

**我到底怎么在 TypeScript 里构建一个深模块？**

这是关于这个 skill 被问得最多的问题，而 skill 没有回答。它定义深模块*是*什么；对如何阻止一个乱跑的 import 越过接口，它只字未提。[Issue #458](https://github.com/mattpocock/skills/issues/458) 说得很直白："假设我们对接口满意，它隐藏了细节等等。但我们怎么强制它？我认为没有 lint 或明确的护栏，人类和 LLM 一样都会随时间把它弄乱。" 那个帖子里的回答给了三个选项：把它包进一个类或 IIFE，并接受那个类会变得巨大；把它做成 monorepo 里的一个包，并接受 monorepo 的工具链；或者用一个像 [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) 这样的 linter 禁止绕过接口的 import。在这些机制里，Effect 最好，dependency-cruiser 次之。仓库的 `in-progress/` bucket 里有一个 `setup-ts-deep-modules` skill，它铺下一个 `src/packages/<name>/index.ts` 约定，但那是一个 beta 渠道的 skill，没有文档页，也不附带 lint 规则。

**我把一个会话指向它，它烧掉 100k [token](https://www.aihero.dev/ai-coding-dictionary/token) 重新设计了我从没要求的东西。**

这是一个已知问题，登记为 [issue #449](https://github.com/mattpocock/skills/issues/449)。这个 skill 是模型调用的，把自己描述成词汇表，但其中没有任何东西硬性阻止 agent 把它当成可运行流程。当被要求 "在 /codebase-design 里继续并推动未决事项" 时，一个 agent 挑了 skill 里最接近流程的部分：`DESIGN-IT-TWICE.md` 里的并行子 agent。它重新探索了前一场会话已经测绘过的代码，在问任何问题之前干了很久。这个 skill 没有任何驱动型 skill 才有的护栏（检查点、一次一个问题、不自动推进），因为它是一份参考。变通办法是调用一个驱动型 skill（`/grill-with-docs`、`/improve-codebase-architecture` 或 `/tdd`），并把 `codebase-design` 当作它的词汇表。这个 issue 还开着。

**`design-an-interface` 去哪了？有没有一个 `/interface-design` skill？**

这个 skill 取代了 `design-an-interface` 并接管了它的内容。没有东西缺失。它的 "设计两遍" 技巧（并行的子 agent 生成截然不同的设计，来自 Ousterhout）在这里作为 `DESIGN-IT-TWICE.md` 发布。另外，有几个人要求一个专门的 `/interface-design` skill 来承载深模块／薄接口的哲学；这个 skill 已经涵盖了那套哲学，没有计划单独做一个。如果你冲着这两个名字中的任何一个而来，就是这一页。

**这不是一种文件结构约定吗，比如文件夹、barrel 文件、特性切片？**

不是。人们已经多次对此提出反对，而 skill 没有变。[Issue #95](https://github.com/mattpocock/skills/issues/95) 提议把一种形式化的分形树文件结构作为深模块的具体实现；回复是两者相互独立："深模块关乎接口的设计以及通过严格接口访问，无论文件系统长什么样。用这种方式也完全可能得到浅模块。" 同样的话在 #458 里也出现过："我想你可能把模块的概念和文件系统绑得太紧了。文件系统当然可以是模块形状的有用提示，但没有必要用文件系统来构建深模块。" 词汇表刻意把**模块**定义为与规模无关。

**`tdd` 真的用这套词汇吗？**

现在用了，但很长一段时间里没有。v1.0 把 `tdd` 里内联的深模块笔记移除，改用这个共享 skill，但没人加一个指针来替代它们，于是 `tdd` 自己定义了 "seam" 而没有引用任何东西。现在指针在 `tdd` 里了，当未决问题是接口的形状而不是测试时，agent 会跟着它。`tdd` 仍然拥有 "seam" 作为你*测试*的那条边界；这个 skill 拥有它背后的模块形状。

**设计两遍的模式在 Claude Code 之外管用吗？**

不太干净。`DESIGN-IT-TWICE.md` 说 "使用 Agent tool 并行派生 3 个以上子 agent"，而 "Agent" 是一个 Claude Code [工具](https://www.aihero.dev/ai-coding-dictionary/tool)的名字。仓库为其他[框架](https://www.aihero.dev/ai-coding-dictionary/harness)（包括 Codex）发布了元数据，而那些框架可能没有叫这个名字的工具。所以并行设计阶段的可移植性不如 skill 的元数据所暗示的。[Issue #564](https://github.com/mattpocock/skills/issues/564) 跟踪这件事，还开着。

**我能把自己的概念加进词汇表吗，比如 connascence、module secrets、[渐进式披露](https://www.aihero.dev/ai-coding-dictionary/progressive-disclosure)？**

有人提议过。[Issue #180](https://github.com/mattpocock/skills/issues/180) 加上了 Parnas 的 module secrets 和 Page-Jones 的 connascence，作为对*什么*正跨越接缝泄漏的命名层，并附上了一个可用的 diff；[issue #303](https://github.com/mattpocock/skills/issues/303) 提议在实现内部做渐进式披露，这样一个在公开接口处很深的模块，内部也有结构。两者都开着、都没合并。发布的词汇表刻意很小，skill 自己给了理由：一致的语言才是全部意义，一个没人一致使用的术语比没有术语更糟。

## 见效的标志

- 设计对话不再产出 "component"、"service" 和 "boundary" 这些词，开始产出 "module"、"interface" 和 "seam"。
- 有人能指着一次提议的抽取，毫不含糊地说出它是否通过删除测试。
- 一条提议的接缝附带了第二个被点名的适配器，而不只是第一个。
- 对接口的讨论覆盖不变量、顺序和错误模式，而不只是类型签名。
- 调用它不会启动一场会话。如果 agent 只凭 `/codebase-design` 就开始读文件、提重构，它把参考误当成了驱动。

## 它在流程中的位置

`codebase-design` 是一个**随时可用的独立 skill**，是工程类 skill 底下的词汇层，而不是任何链条里的一步。它最亲近的邻居是 [domain-modeling](https://aihero.dev/skills-domain-modeling)，那是针对*问题领域*的词而非模块形状的平行参考。两者通常要一起用，因为给一个深模块起好名字需要两者。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 是另一个：它勘察代码库寻找加深候选者，并用这份词汇表写下每一个，于是它找出模块，你用这个 skill 的词来设计它。当你不确定该用哪个 skill 或流程时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
