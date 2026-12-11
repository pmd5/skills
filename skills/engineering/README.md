# Engineering（工程）

我每天用于代码工作的 skill。

## 用户调用

只有你输入它们时才可触达（Claude Code：`disable-model-invocation: true`；Codex：`agents/openai.yaml` 中的 `policy.allow_implicit_invocation: false`）。

- **[ask-matt](./ask-matt/SKILL.md)**：询问哪种 skill 或流程适合你的处境。它是本仓库中所有用户调用 skill 的路由器。
- **[grill-with-docs](./grill-with-docs/SKILL.md)**：拷问式访谈，同时构建你项目的领域模型，打磨术语，并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./triage/SKILL.md)**：让 issue 在一系列 triage 角色组成的状态机中流转。
- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)**：扫描代码库寻找深化机会，以可视化的 HTML 报告呈现，然后对你选中的那个进行拷问式梳理。
- **[setup-matt-pocock-skills](./setup-matt-pocock-skills/SKILL.md)**：为本仓库配置工程类 skill（issue tracker、triage 标签、领域文档布局）。每个仓库运行一次。
- **[to-spec](./to-spec/SKILL.md)**：把当前对话变成一份 spec 并发布到 issue tracker。
- **[to-tickets](./to-tickets/SKILL.md)**：把任意计划、spec 或对话拆成一组 tracer-bullet 式的工单，每张都声明其阻塞边，可以写成文本放在本地文件，也可以写成真实 tracker 上的原生阻塞链接。
- **[implement](./implement/SKILL.md)**：构建由 spec 或一组工单描述的工作，在预先约定的接缝处驱动 `/tdd`，并在提交前用 `/code-review` 收尾。
- **[implement-spec](./implement-spec/SKILL.md)**：在一个集成分支上实现整份 spec。把工单当作任务图来处理，在就绪前沿上运行实现者子 agent 以获得最大并发，最后用 `/code-review` 收尾。
- **[wayfinder](./wayfinder/SKILL.md)**：规划一大块单个 agent 会话装不下的工作，把它变成 issue tracker 上由决策工单组成的共享地图，一张一张解决，直到通往目的地的路清晰起来。
- **[retro](./retro/SKILL.md)**：在一次会话之后，对编码 agent 的环境提出改进建议（导航、自动检查、编码标准、引导文件、工具），最严重的排在最前。

## 模型调用

模型或用户都可触达（带有丰富的触发措辞，方便模型调用它们）。

- **[prototype](./prototype/SKILL.md)**：构建一个一次性的原型来回答某个设计问题：用于状态/逻辑的单份可分享 HTML 文件，或几个可切换的 UI 变体。

- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能退化的有纪律的诊断循环：建立一个针对该 bug 会变红的反馈回路 → 最小化 → 提出假设 → 插桩 → 修复 → 回归测试。
- **[research](./research/SKILL.md)**：针对高可信度的一手来源调查一个问题，并把发现以带引用的 Markdown 文件形式记录在仓库里，作为后台 agent 运行。
- **[tdd](./tdd/SKILL.md)**：测试驱动开发，采用红-绿-重构循环。一次一个垂直切片地构建功能或修复 bug。
- **[domain-modeling](./domain-modeling/SKILL.md)**：通过质疑术语、用场景做压力测试、就地更新 `GLOSSARY.md` 和 ADR，主动构建并打磨项目的领域模型。
- **[codebase-design](./codebase-design/SKILL.md)**：设计深模块的共享纪律和词汇：小接口、干净的接缝、可通过接口测试。
- **[code-review](./code-review/SKILL.md)**：对某个固定点之后的 diff 做两轴评审：**标准**（是否遵循仓库的编码标准，外加 Fowler 坏味道基线？）和 **Spec**（是否忠实实现了最初的 issue/spec？），以并行子 agent 运行。
- **[pr](./pr/SKILL.md)**：规定了 pull request 正文应有的形态：一个能让改动清晰呈现的最小可视化摘要、能证明其可用的前后证据，以及一个合并风险判断（单向门还是双向门，外加影响范围）。
- **[wizard](./wizard/SKILL.md)**：生成一个交互式 bash 向导，引导人完成只有人才能执行的步骤：配置基础设施、设置凭据或 CI secrets、走过陌生的第三方面板，或运行一次性的迁移或切换。
