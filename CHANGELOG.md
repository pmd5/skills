# mattpocock-skills

## 1.3.2

### 补丁变更

- [#1194](https://github.com/mattpocock/skills/pull/1194) [`b645f47`](https://github.com/mattpocock/skills/commit/b645f47de3e17ed3bf60586c9bebb8092e0f79fd) 感谢 [@mattpocock](https://github.com/mattpocock)！- `ask-matt` 现在会在说明某个 skill 的作用或建议跳过某一步之前，先读取它的 `SKILL.md`，而不再依赖自己那一行摘要（[#614](https://github.com/mattpocock/skills/issues/614)）。

- [#1304](https://github.com/mattpocock/skills/pull/1304) [`5beb35b`](https://github.com/mattpocock/skills/commit/5beb35b040e3de97e54fa9e386d7e42d15c295c2) 感谢 [@mattpocock](https://github.com/mattpocock)！- `chief-of-staff` 现在把它的记忆保存在一个 LLM wiki 中（一个 `index.md` 加上每个主题一页，通过 ingest、query 和 lint 维护），并把它写成一份历史记录：每条断言都标注日期，每条关于代码的断言都引用它当时所依据的 commit。

- [#1208](https://github.com/mattpocock/skills/pull/1208) [`3da8c01`](https://github.com/mattpocock/skills/commit/3da8c01116264675eeefbd6e9d59c734de9095cc) 感谢 [@mattpocock](https://github.com/mattpocock)！- `code-review` 现在会在仓库中搜索标准文件，并始终把 `CODING_STANDARDS.md` / `CONTRIBUTING.md` 交给 Standards 子 agent（[#1065](https://github.com/mattpocock/skills/issues/1065)），让两个子 agent 在前台运行并使用它们返回的报告（[#1073](https://github.com/mattpocock/skills/issues/1073)），并通过所提供的 tracker 文档来解析 issue tracker，而不是使用硬编码路径（[#937](https://github.com/mattpocock/skills/issues/937)）。

- [#1209](https://github.com/mattpocock/skills/pull/1209) [`f3fc563`](https://github.com/mattpocock/skills/commit/f3fc5632f401156837ee3872f14fe33ccf1024ea) 感谢 [@mattpocock](https://github.com/mattpocock)！- `diagnosing-bugs` 的第 5 阶段现在要求 agent 在相信变红之前，先对一个强制引入的变更与一份原始副本做 `diff`，这样一次静默地什么都没改的编辑就不会被当成失败的测试蒙混过关（[#955](https://github.com/mattpocock/skills/issues/955)）。

- [#1187](https://github.com/mattpocock/skills/pull/1187) [`e0efb6e`](https://github.com/mattpocock/skills/commit/e0efb6e7435ebb420d8a25d6816ed1ebaa2d23d2) 感谢 [@mattpocock](https://github.com/mattpocock)！- 修复了 GitHub tracker 模板中列出外部 PR 的功能，它此前在 `authorAssociation` 上失败（[#468](https://github.com/mattpocock/skills/issues/468)，感谢 @lofi-coding）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/issue-tracker.md`。

- [#1169](https://github.com/mattpocock/skills/pull/1169) [`59db609`](https://github.com/mattpocock/skills/commit/59db609eb1e18aaf59b63284d0e52255aff0c63c) 感谢 [@mattpocock](https://github.com/mattpocock)！- `setup-matt-pocock-skills` 写出的 GitHub issue tracker 模板现在会告诉 agent 只把 issue 发到用户自己的仓库，绝不发到 `mattpocock/skills`，并在第一次 `gh issue create` 前检查目标仓库。在本仓库的 clone 或 fork 中工作的 agent 曾把它们的 spec 和工单发到这里（[#541](https://github.com/mattpocock/skills/issues/541) 到 [#550](https://github.com/mattpocock/skills/issues/550)）。

- [#1193](https://github.com/mattpocock/skills/pull/1193) [`95249b0`](https://github.com/mattpocock/skills/commit/95249b0b49782349740fd9b8c6ce32b4e59e497a) 感谢 [@mattpocock](https://github.com/mattpocock)！- `grilling` 现在把每个问题都措辞成让 "yes" 表示接受推荐答案，这样同意就永远不会意味着回答 "no"（[#706](https://github.com/mattpocock/skills/issues/706)）。

- [#1184](https://github.com/mattpocock/skills/pull/1184) [`4f4e943`](https://github.com/mattpocock/skills/commit/4f4e9433bbb7c4957ef33b1ea26686fb7c2a4cf4) 感谢 [@mattpocock](https://github.com/mattpocock)！- `handoff` 现在会指出操作系统临时目录在哪里（`$TMPDIR`，否则 `/tmp`；Windows 上是 `%TEMP%`），这样 agent 就不再靠猜（[#272](https://github.com/mattpocock/skills/issues/272)）。

- [#1189](https://github.com/mattpocock/skills/pull/1189) [`e48341a`](https://github.com/mattpocock/skills/commit/e48341a3d412cfeba4b9a79d3fd0331fc376ba82) 感谢 [@mattpocock](https://github.com/mattpocock)！- `implement` 现在会为 `tdd` 和 `code-review` 调用 Skill 工具，而不是裸写 `/skill` 散文，与 [#878](https://github.com/mattpocock/skills/issues/878) 保持一致。

- [#1196](https://github.com/mattpocock/skills/pull/1196) [`6d6a5b9`](https://github.com/mattpocock/skills/commit/6d6a5b9072f47ee7ba1d972d8ce0ee98b7ed4394) 感谢 [@mattpocock](https://github.com/mattpocock)！- `implement` 会从 issue tracker 获取传入的工单引用，并在开始前说明它的标题，当引用有歧义时会询问（[#700](https://github.com/mattpocock/skills/issues/700)）。

- [#1228](https://github.com/mattpocock/skills/pull/1228) [`ed0de59`](https://github.com/mattpocock/skills/commit/ed0de59eb5de8c2730a650cc69f588ffa64c1040) 感谢 [@mattpocock](https://github.com/mattpocock)！- `setup-matt-pocock-skills` 现在会在写一个谁都够不着的 GitHub/GitLab tracker 之前先配置好 git remote（[#1201](https://github.com/mattpocock/skills/issues/1201)），并主动提出把旧的 `CONTEXT.md` / `CONTEXT-MAP.md` 用 `git mv` 改成 `GLOSSARY` 名字（[#1176](https://github.com/mattpocock/skills/issues/1176)）。GitHub 模板在关闭前会先留言（[#873](https://github.com/mattpocock/skills/issues/873)），既读取 PR 正文也读取其评论（[#1138](https://github.com/mattpocock/skills/issues/1138)），用原生 `gh` 标志把 **Blocking** 移入 Conventions（[#855](https://github.com/mattpocock/skills/issues/855)），并点名用于统计未解决阻塞项的命令（[#1118](https://github.com/mattpocock/skills/issues/1118)）。GitLab 模板用 `-O json` 列出 MR，并点名前沿查询的命令（[#1143](https://github.com/mattpocock/skills/issues/1143)）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/`。

- [#1197](https://github.com/mattpocock/skills/pull/1197) [`5b7cade`](https://github.com/mattpocock/skills/commit/5b7cade4d68947f34dae71326a0ce89f09e22c9c) 感谢 [@mattpocock](https://github.com/mattpocock)！- `setup-matt-pocock-skills` 现在会在 GitHub/GitLab 上创建缺失的 triage 标签（[#616](https://github.com/mattpocock/skills/issues/616)），修复 GitLab 模板的 `glab` 命令（[#635](https://github.com/mattpocock/skills/issues/635)），用 `--json` 读取 GitHub issue 以便标签和正文能通过（[#733](https://github.com/mattpocock/skills/issues/733)），并在 `triage-labels.md` 中点名 “Label in our tracker” 这一列（[#801](https://github.com/mattpocock/skills/issues/801)）。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/`。

- [#1341](https://github.com/mattpocock/skills/pull/1341) [`7739eae`](https://github.com/mattpocock/skills/commit/7739eaed7f8f3915437a8def198a6d0d7206dbc7) 感谢 [@mattpocock](https://github.com/mattpocock)！- 派发子 agent 的 skill（`implement-spec`、`code-review`、`codebase-design`、`improve-codebase-architecture`、`wayfinder`、`research`、`grilling`、`chief-of-staff`）现在都要求以全新的上下文窗口启动每一个，而不是 fork 当前对话，有些 harness（Codex）默认会 fork，而这会丢掉子 agent 之所以存在的那份干净上下文。

- [#1192](https://github.com/mattpocock/skills/pull/1192) [`3f59913`](https://github.com/mattpocock/skills/commit/3f599139104dfceabc7754eeb91319802f85e042) 感谢 [@mattpocock](https://github.com/mattpocock)！- `tdd` 现在为每个提议的接缝加一行说明，讲清它能抓到什么、又会漏掉什么，这样在接缝之间做选择就不再靠猜（[#607](https://github.com/mattpocock/skills/issues/607)）。

- [#1183](https://github.com/mattpocock/skills/pull/1183) [`ad5400b`](https://github.com/mattpocock/skills/commit/ad5400b930b297b0c0cb231ff1ffe42a7da666aa) 感谢 [@mattpocock](https://github.com/mattpocock)！- `teach` 的小测现在会轮换正确选项所在的位置（[#611](https://github.com/mattpocock/skills/issues/611)）。

- [#1183](https://github.com/mattpocock/skills/pull/1183) [`ad5400b`](https://github.com/mattpocock/skills/commit/ad5400b930b297b0c0cb231ff1ffe42a7da666aa) 感谢 [@mattpocock](https://github.com/mattpocock)！- `teach` 现在把它的工作区写到你所运行的目录，而不是 skill 文件夹（[#377](https://github.com/mattpocock/skills/issues/377)）。

- [#1188](https://github.com/mattpocock/skills/pull/1188) [`cffab50`](https://github.com/mattpocock/skills/commit/cffab50350e3d96688f63f890f4d7ca0e6007cfe) 感谢 [@mattpocock](https://github.com/mattpocock)！- `to-tickets` 现在让每张工单成为其来源 issue 的子 issue（GitHub tracker 模板现在给出了命令），并在阻塞项是原生依赖边时省略 `## Blocked by`。重新运行 `/setup-matt-pocock-skills` 以刷新 `docs/agents/issue-tracker.md`。感谢 @richardwhatever（[#554](https://github.com/mattpocock/skills/issues/554)）和 @adamslowe（[#262](https://github.com/mattpocock/skills/issues/262)）。

- [#1181](https://github.com/mattpocock/skills/pull/1181) [`8295b8e`](https://github.com/mattpocock/skills/commit/8295b8e10d4cdb6cce772a56dda7b7c37075074d) 感谢 [@mattpocock](https://github.com/mattpocock)！- `wayfinder` 不再给地图或工单打 `ready-for-agent` 标签（[#518](https://github.com/mattpocock/skills/issues/518)），只用真实的 issue id 写交叉引用（[#507](https://github.com/mattpocock/skills/issues/507)），不从研究分支开 PR（[#576](https://github.com/mattpocock/skills/issues/576)），并按工单标签所命名的类型来解析每张工单（[#625](https://github.com/mattpocock/skills/issues/625)）。感谢 @jcwayne、@baob、@rynz 和 @sponge-b0b。

- [#1237](https://github.com/mattpocock/skills/pull/1237) [`49dd158`](https://github.com/mattpocock/skills/commit/49dd158d1076134a641b33efb035946536778336) 感谢 [@mattpocock](https://github.com/mattpocock)！- `wizard` 模板修复：`_existing` 会解码带双引号的 `.env` 值，这样按 Enter 保留当前值就不会把引号存进去（[#1220](https://github.com/mattpocock/skills/issues/1220)）；各阶段在 `run_wizard` 内部运行，因此运行中编辑脚本不会把它搞挂（[#1142](https://github.com/mattpocock/skills/issues/1142)）；当 `tput clear` 失败时 `_clear` 回退到 ANSI（[#1081](https://github.com/mattpocock/skills/issues/1081)）；`write_env` 也会设置 shell 变量（[#1041](https://github.com/mattpocock/skills/issues/1041)）；移除未使用的 `RED`（[#1003](https://github.com/mattpocock/skills/issues/1003)）。

- [#1198](https://github.com/mattpocock/skills/pull/1198) [`868c4cf`](https://github.com/mattpocock/skills/commit/868c4cf20cb7e08bc805c388ff1f305dbedd261a) 感谢 [@mattpocock](https://github.com/mattpocock)！- `wizard` 模板修复：`ask` 使用 Readline，方向键可以移动光标（[#741](https://github.com/mattpocock/skills/issues/741)）；`write_env` 给值加单引号，这样空格、`#`、`$` 和引号在 `source` 和 dotenv 后仍能保留（[#770](https://github.com/mattpocock/skills/issues/770)）；当没有浏览器打开器时 `open_url` 会打印 “请自行打开” 的警告（[#774](https://github.com/mattpocock/skills/issues/774)）；`write_env` 会透过符号链接写入 `.env`，并保留已有文件的权限模式（[#811](https://github.com/mattpocock/skills/issues/811)）；`ask` 和 `ask_secret` 在 EOF 时报错而不是死循环（[#852](https://github.com/mattpocock/skills/issues/852)）。

## 1.3.1

### 补丁变更

- [#1121](https://github.com/mattpocock/skills/pull/1121) [`c5b9869`](https://github.com/mattpocock/skills/commit/c5b98691982c4f0d3a5e40ab09566b3b84721e00) 感谢 [@mattpocock](https://github.com/mattpocock)！- `ask-matt` 不再说 `diagnosing-bugs` 会从 post-mortem 交接给 `improve-codebase-architecture`；那一步已被移除。它现在会在修复就位后把你指向 `/retro`，去问 “什么本可以阻止这个 bug”，并在发现是缺少接缝时指向 `/improve-codebase-architecture`。`diagnosing-bugs` 的文档页也去掉了同一处过时的交接。感谢 @Ygilany 发现这个问题（[#1117](https://github.com/mattpocock/skills/issues/1117)）。

## 1.3.0

### 次要变更

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)！- 将 **`implement-spec`** 晋升到 **Engineering** bucket，使其随 Claude Code 插件发布、获得文档页，并由 `ask-matt` 路由为逐工单 `implement` 的并行替代方案。

  `implement-spec`（用户调用）一次运行就实现整份 spec。它把工单读作一张**任务图**，在就绪**前沿**上于各自的工作树中运行实现者子 agent，并把所有成果落到一条**集成分支**上，最后用 `code-review` 收尾。在晋升之前：

  - 目标现在是集成分支，而不是 PR。只有当 issue tracker 通过 PR 关闭工作，或你主动要求时，才会开一个草稿 PR，并且只在首次合并之后才开（一条没有领先 main 任何 commit 的分支是开不了 PR 的）。没有 PR 时，工单按 tracker 关闭工作的方式来解析。
  - 它像同类 skill 一样指向 issue tracker，在没有提供 tracker 时告诉用户运行 `/setup-matt-pocock-skills`，而不是静默地默认用 `gh`。
  - 每个实现者都会确认自己的工作树基于集成分支，用 `tdd` 构建它的工单，并在报告完成前把集成分支的最新提交合并进自己的分支，这样每次合并都是快进。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)！- 将 **`pr`** 晋升到 **Engineering** bucket，使其随 Claude Code 插件发布、获得文档页，并由 `ask-matt` 路由为 PR 正文的收尾步骤。

  `pr`（模型调用）规定了 pull request 正文应有的形态：一个能让改动清晰呈现的最小可视化摘要（伪代码、调用树、文件树、Mermaid、diff）、能证明其可用的前后证据，以及一个合并风险判断（单向门还是双向门，外加影响范围）。Summary 中的可视化改自 Dex Horthy 的 `show-me`，在该 skill 的 `CREDITS.md` 中致谢。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`2aecca1`](https://github.com/mattpocock/skills/commit/2aecca12ea9ff047f76c8178cb64dfeafd192abe) 感谢 [@mattpocock](https://github.com/mattpocock)！- 将 **`retro`** 晋升到 **Engineering** bucket，使其随 Claude Code 插件发布、获得文档页，并由 `ask-matt` 路由为主流程的最后一步，位于 `code-review` 之后。

  `retro`（用户调用）回顾一次编码会话，建议改动 agent 的环境而不是代码：导航指针、自动检查、编码标准、引导文件、工具精简、信息获取。它先对每条关于编码标准的发现做分类：机械性违规会得到一个确定性检查（linter 规则、pre-commit hook 或 CI 任务），而 `CODING_STANDARDS.md` 只保留给真正需要判断的取舍。一个完全没有护栏的仓库，本身就算一条发现。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`daa01d8`](https://github.com/mattpocock/skills/commit/daa01d8aa68ad5c61b68970ec2018d0ce9567be6) 感谢 [@mattpocock](https://github.com/mattpocock)！- 移除 **`resolving-merge-conflicts`** skill。它已不再需要，也没有替代品：agent 无需专门 skill 就能处理进行中的 merge 或 rebase 冲突。它从 Claude Code 插件、README 和 `ask-matt` 路由器中移除。它在 `https://aihero.dev/skills-resolving-merge-conflicts` 的文档页保留，标记为归档。

- [#1120](https://github.com/mattpocock/skills/pull/1120) [`006a52b`](https://github.com/mattpocock/skills/commit/006a52be23e0178375e083e30535fa8224471f3e) 感谢 [@mattpocock](https://github.com/mattpocock)！- 把所有 skill 读写领域文档的约定从 `CONTEXT.md`/`CONTEXT-MAP.md` 重命名为 `GLOSSARY.md`/`GLOSSARY-MAP.md`（涉及 `domain-modeling`、`grill-with-docs`、`improve-codebase-architecture`、`setup-matt-pocock-skills`、`triage`、`tdd`、`diagnosing-bugs`、`ask-matt`、`codebase-design`、`wait-what`、`pr`），以及各文档页和本仓库自身的根术语表。

  如果你在这次改动之前已有 `CONTEXT.md`（或 `CONTEXT-MAP.md`），请用 `git mv` 把它改成新名字：今后 skill 只查找 `GLOSSARY.md`/`GLOSSARY-MAP.md`。

### 补丁变更

- [#848](https://github.com/mattpocock/skills/pull/848) [`f02e2ed`](https://github.com/mattpocock/skills/commit/f02e2ed3624d031272f8547742d23bf6bca8b072) 感谢 [@mattpocock](https://github.com/mattpocock)！- domain-modeling：在讨论代码库术语、以及直接编写或编辑 GLOSSARY.md 或 ADR 时触发，取代原先较窄的 “确定领域术语或通用语言” / “记录架构决策” 措辞。同时去掉了 “另一个 skill 需要维护领域模型” 这条附注，因为那应该由调用方 skill 明确说明，而不是写在这段描述里。

- [#911](https://github.com/mattpocock/skills/pull/911) [`4f28947`](https://github.com/mattpocock/skills/commit/4f289474bad013fe2be8f8769d733f59d9103d6b) 感谢 [@mattpocock](https://github.com/mattpocock)！- 为 `to-spec`、`code-review`、`setup-matt-pocock-skills`、`writing-fragments`、`writing-shape` 和 `wait-what` 的 `description` front matter 加上引号。[#905](https://github.com/mattpocock/skills/issues/905) 那次去除破折号时留下的一个未加引号的 “冒号加空格” 让每个块都成了无效 YAML，于是 `skills.sh` 在发现阶段跳过了全部六个，它们无法通过 `npx skills` 被列出或安装。

- [#917](https://github.com/mattpocock/skills/pull/917) [`85f83d3`](https://github.com/mattpocock/skills/commit/85f83d3fde1d3a90d5c9a657f6998c79a6c37308) 感谢 [@mattpocock](https://github.com/mattpocock)！- grilling：更新轮次模板，让相邻问题之间用一条水平线（`---`）分隔，而不再连在一起。

- [#879](https://github.com/mattpocock/skills/pull/879) [`d419977`](https://github.com/mattpocock/skills/commit/d419977fe07d9e1607d3523f3579310bbb076b93) 感谢 [@mattpocock](https://github.com/mattpocock)！- grilling：从 `SKILL.md` 中移除破折号，改用冒号和分号，让指令读起来就是纯文本。

- [#905](https://github.com/mattpocock/skills/pull/905) [`e6e9577`](https://github.com/mattpocock/skills/commit/e6e957797d8cceb5b351c0dc840369523f9fb8fb) 感谢 [@mattpocock](https://github.com/mattpocock)！- 移除本仓库散文（docs、`SKILL.md` 文件、ADR、`README.md`、脚本、JSON/YAML 元数据）中的每一个破折号，用逗号、冒号、句号、括号或连词逐句改写，而不是机械地替换字符。`CLAUDE.md`/`AGENTS.md` 现在也写明不得重新引入它们。

- [#878](https://github.com/mattpocock/skills/pull/878) [`e3e547b`](https://github.com/mattpocock/skills/commit/e3e547b57d549110a0aa6ff40fd7b871c01c76c9) 感谢 [@mattpocock](https://github.com/mattpocock)！- 把跨 skill 调用统一为明确的 “调用 Skill 工具” 指令，取代裸写 `/skill` 风格的散文，涉及 `code-review`、`diagnosing-bugs`、`grill-with-docs`、`grill-me`、`improve-codebase-architecture`、`tdd`、`to-spec`、`to-tickets`、`triage` 和 `wayfinder`。

  - 一个 skill 在散文中提到另一个 skill（“运行 `/grilling` skill”）并不能可靠地让它被加载。这是 `grill-with-docs` 报告中最多的问题背后有据可查的粗糙点。直接点名工具（`Call the Skill tool with "grilling"`）意在提高命中率。去掉开头的 `/` 也让指令变得与 harness 无关，而不是变弱：它不再假设 Claude Code 的触发语法。
  - 一个需要多个 skill 的步骤现在会明确写成多次调用（“Call the Skill tool twice, for `grilling` and `domain-modeling`”），而不是一次调用带两个名字。
  - 在 `.agents/invocation.md` 中记录这一约定，供以后的 skill 遵循。

- [#880](https://github.com/mattpocock/skills/pull/880) [`1dab982`](https://github.com/mattpocock/skills/commit/1dab98299c3b81f560026c01b7ebf55ed5d91373) 感谢 [@mattpocock](https://github.com/mattpocock)！- 阻止 skill 试图通过 Skill 工具触达用户调用的 skill：修复 `to-spec`、`wayfinder`、`to-tickets`、`triage`、`code-review` 和 `diagnosing-bugs` 中违反 `.agents/invocation.md` 里 “没有其他 skill 能调用它” 这一不变式的跨 skill 引用。

  - `to-spec`、`wayfinder`、`to-tickets`、`triage` 和 `code-review` 各自带有一条前置条件（“……如果没有就运行 `/setup-matt-pocock-skills`”），PR [#878](https://github.com/mattpocock/skills/issues/878) 把它改写成了字面的 `Call the Skill tool with "setup-matt-pocock-skills"` 指令。`setup-matt-pocock-skills` 是用户调用的，所以这些 skill（无论用户调用还是模型调用）都不能调用它。已把五处全部改写为让 agent 告诉人去运行它的指令。
  - `diagnosing-bugs` 第 6 阶段 post-mortem 向 `improve-codebase-architecture`（同样是用户调用）的交接也以同样方式处理，那是一条自主、常常无人值守的修 bug 流程，没有人在环里捕捉失败的调用。与其弱化，不如直接删掉这次交接，因为它在实践中很少触发。第 6 阶段现在只剩 “清理”；机械性的检查清单未动。
  - 在 `.agents/invocation.md` 的 “Dependencies between them” 一节加了一段例外说明：`Call the Skill tool with "name"` 约定只在所点名的 skill 是模型调用时适用。这一节是 PR [#878](https://github.com/mattpocock/skills/issues/878) 引入的，却没有与它上方八行处的用户调用/模型调用不变式对齐；这个缺口正是这个 bug 波及六处调用点而非一处的主要原因。

  修复 [#453](https://github.com/mattpocock/skills/issues/453)。

- [#904](https://github.com/mattpocock/skills/pull/904) [`594f0f8`](https://github.com/mattpocock/skills/commit/594f0f83188921a60d45d63d6cdac509de20df2c) 感谢 [@mattpocock](https://github.com/mattpocock)！- wait-what：当一个仓库用 `GLOSSARY-MAP.md` 索引多个上下文时，沿它找到正确的 `GLOSSARY.md`，而不是始终只保留一个根的 `GLOSSARY.md`。

## 1.2.3

### 补丁变更

- [#779](https://github.com/mattpocock/skills/pull/779) [`efce423`](https://github.com/mattpocock/skills/commit/efce423018fc6468a3239621f1c1bcaacc723801) 感谢 [@mattpocock](https://github.com/mattpocock)！- 让 `diagnosing-bugs` 对密钥做脱敏。

  - 在 `SKILL.md` 中加入 **Redact（脱敏）** 一节。该 skill 会让 agent 展示命令、输出和捕获的产物；这一节让脱敏成为每一步的第一动作：写 `<REDACTED>`，围绕环境变量构建循环以便凭据留在环境里，只引用捕获产物中包含信号的那几行。
  - 第 1 阶段的完成标准原本是 “粘贴调用及其输出”。现在改为展示脱敏后的内容，第 1 阶段还会向用户索要一份**脱敏后**的捕获产物。
  - 在 `scripts/hitl-loop.template.sh` 中注明 `capture` 会把它的值打印回终端，所以用 observation 采集，而登录过程仍保持为 `step`。

- [#781](https://github.com/mattpocock/skills/pull/781) [`14bfbbd`](https://github.com/mattpocock/skills/commit/14bfbbd8654a8d2910299e1a004c19c1979687d8) 感谢 [@mattpocock](https://github.com/mattpocock)！- 从 `code-review`、`codebase-design` 和 `improve-codebase-architecture` 的子 agent 派发指令中去掉 Claude Code 的工具名和 agent 类型名，让这一步在 Codex 和其他 harness 上也能照做。

- [#783](https://github.com/mattpocock/skills/pull/783) [`c0fd1e9`](https://github.com/mattpocock/skills/commit/c0fd1e973e040347d424e09934099f1bd6c2dee0) 感谢 [@mattpocock](https://github.com/mattpocock)！- wizard：去掉时间估算。模板删掉 `TOTAL_MINUTES` 和剩余时间显示，`stage` 只接受一个名字，进度以阶段数计。

## 1.2.2

### 补丁变更

- [#766](https://github.com/mattpocock/skills/pull/766) [`4aaccb5`](https://github.com/mattpocock/skills/commit/4aaccb58d40559d7e3c59a029b2290ae5ba538de) 感谢 [@mattpocock](https://github.com/mattpocock)！- 让 `writing-for-agents` 在 Codex 中重新可由模型调用。

  - 从 `agents/openai.yaml` 中去掉 `policy.allow_implicit_invocation: false`。Codex 曾把这个 skill 从模型可见列表中过滤掉，因此它的描述无法触发它，只有显式提到 `$writing-for-agents` 才管用。
  - 更新过时的 `interface.display_name` 和 `interface.short_description`，它们仍写着旧的 `writing-great-skills` 这个名字。
  - 在 `README.md` 和 `skills/productivity/README.md` 中把这个 skill 从 **User-invoked** 列表移到 **Model-invoked** 列表。

## 1.2.0

### 次要变更

- [#551](https://github.com/mattpocock/skills/pull/551) [`697d4ce`](https://github.com/mattpocock/skills/commit/697d4ce9742da558fd1ba6697c8e9775e2e302dd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 在每个 skill 的 Claude Code front matter 旁加入 Codex 元数据，让这套 skill 无需生成副本就能在两个 harness 中工作。

  - 在每个 `SKILL.md` 旁加入一个 `agents/openai.yaml`，带上 Codex UI 元数据（`interface.display_name`、`interface.short_description`）。
  - 用 `policy.allow_implicit_invocation: false` 标记每个用户调用的 skill，这是 `disable-model-invocation: true` 的 Codex 对应项，让 Codex 把它排除在隐式调用之外，同时显式的 `$skill` 调用仍然可用。
  - 在 `.agents/invocation.md`、`CLAUDE.md` 和推广 bucket 的 README 中记录双 harness 调用模型。
  - 加入 `AGENTS.md` 作为指向 `CLAUDE.md` 的符号链接，让 Codex 读取同一份仓库指令。

- [#593](https://github.com/mattpocock/skills/pull/593) [`0f2bdbd`](https://github.com/mattpocock/skills/commit/0f2bdbdb06220d2df3718b8f0483157c6c8a8600) 感谢 [@mattpocock](https://github.com/mattpocock)！- 将 **`to-questionnaire`** 从 `in-progress/` 晋升到 **Productivity** bucket，使其随插件发布。它把你无法独自回答的决策变成一份给唯一能回答者的 Markdown 问卷，可异步填写，也可在会议上一起完成。

  它标志性的动作是拷问**发送环节**而非主题：一次普通的拷问式访谈会追问主题本身，而这恰恰是你在这里答不上来的，所以访谈只问问卷发给谁、你需要拿回什么，然后把每个问题都对准两者之间的缺口。

  现在已接成推广 skill：插件条目、顶层 + Productivity README 中列于 **User-invoked**、`docs/productivity/to-questionnaire.md` 文档页，以及 `ask-matt` 中的一条 Standalone 路由，把它定位为 `/grill-me` 的反面（拷问别人，而不是拷问自己）。

- [#680](https://github.com/mattpocock/skills/pull/680) [`b3376f8`](https://github.com/mattpocock/skills/commit/b3376f8d39848dd08572ec2667da4739a67c8c04) 感谢 [@mattpocock](https://github.com/mattpocock)！- 将 **`wizard`** 从 `in-progress/` 晋升到 **Engineering** bucket，使其随插件发布，并改为模型调用。它生成一个交互式 bash 脚本，引导人走完一套只能由人执行的手动流程：第三方配置、一次性迁移、A→B 状态切换，打开每个 URL、说明该点哪里、采集值，并把它们写入 `.env` 文件和 GitHub Actions secrets。

  那份令人愉悦的 UX 由内置的 `template.sh` 预先解决（带剩余时间的进度、确认关卡、包括 WSL 在内的跨平台 URL 打开、隐藏的密钥输入、幂等的 `.env` upsert、带优雅降级的 `gh secret`/`gh variable` 写入、收尾的跳过汇总）。`STAGES` 标记之上的一切是永不手工编辑的固定库，skill 的工作只是界定流程范围并编写它的**阶段**。

  归入 Engineering 而非 Productivity：它读取 `.env*`、`docker-compose*`、框架配置以及 `.github/workflows/` 中每一处 `secrets.*`/`vars.*` 引用来界定自身范围，写入 CI secrets，并用 `bash -n` 和 `shellcheck` 校验输出。

  因为它是模型调用的，agent 一遇到只能由人执行的步骤就能调用它，而不是把一堆编号指令倒进对话里盼着你照做。输入 `/wizard` 和以前完全一样，模型调用只会**增加** agent 的触达范围。它的描述被写成决定何时触发的指针：它产出什么、四个触发分支（配置基础设施、设置凭据或 CI secrets、走过陌生的第三方面板、一次性迁移或切换），以及一个明确的非触发条件：对 agent 自己能执行的步骤不要调用它。agent 能做的事就该让 agent 做；wizard 是为那些你不会交给它的点击、审批和面板操作准备的。写任何一行之前的阶段列表确认，在 agent 于构建过程中触发它时，也兼作一份提案。

  现在已接成推广 skill：插件条目、顶层 + Engineering README 中列于 **Model-invoked**、`docs/engineering/wizard.md` 文档页，以及 `ask-matt` 中为只有人才能执行的步骤准备的一条 Standalone 路由。模型调用也让它不再受 [#693](https://github.com/mattpocock/skills/issues/693) 影响，那个改动会把用户调用的 skill 从 Claude 桌面和网页端的列表中去掉。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)！- 围绕两个想法重塑 **`prototype`** skill：演示品是**一个可分享的 HTML 文件**，而原型是**一份一手资料**。

  逻辑分支现在产出一个自包含文件（纯 HTML/CSS/JS，无需构建、无需服务器），而不是终端应用：非开发者可以双击打开，用自己的领域语言驱动它：一个带标签的状态面板、随时可用的自由试玩按钮，以及一组标签页式的**引导演练**，每个演练是一个场景，下面配着要按的按钮顺序。那套可移植的纯逻辑模块仍然会被提取到真实代码中；HTML 外壳则是一次性的。

  一次性不再等于删除。原型不再在回答完问题后就被移除，而是作为可运行的证据保存在从 main 拉出的一次性分支（`prototype/<name>`）上，并在实现 issue 上留一个指向它的上下文指针，这样主分支只保留经过验证的决策，而探索过程仍可被找到。答案（结论加问题）仍被持久地记录在 issue/ADR/commit 中。

- [#536](https://github.com/mattpocock/skills/pull/536) [`42a5b70`](https://github.com/mattpocock/skills/commit/42a5b70fcacc7baff1977b13f3919fb2f63af14e) 感谢 [@mattpocock](https://github.com/mattpocock)！- 把这套 skill 作为原生 **Claude Code 插件**发布，列入 Claude Code 官方 marketplace。你现在可以订阅推广的 skill，作为一个受管的只读包，而不用复制可编辑文件：

  ```bash
  claude plugins install mattpocock-skills
  ```

  或者，在会话内部：

  ```
  /plugin install mattpocock-skills
  ```

  无需先添加 marketplace，官方 marketplace 默认已配置好。

  `.claude-plugin/plugin.json` 承载完整的插件元数据（版本、描述、作者、许可证、关键词）和推广 skill 的明确列表。`skills.sh` 仍是通用安装器（也是目前 Codex 和其他 harness 的路径）；原生 Codex 插件被推迟，原因见 `.agents/adr/0002-ship-as-a-claude-code-plugin.md`。

- [#751](https://github.com/mattpocock/skills/pull/751) [`355fa74`](https://github.com/mattpocock/skills/commit/355fa7420b418af838998f7ec4365ceda1c8dfcc) 感谢 [@mattpocock](https://github.com/mattpocock)！- 加入 **`wait-what`**，一个针对模型啰嗦的单字纠正指令。当一条信息没被理解时立刻输入它，agent 就会重新表述：加上一点上下文、ASD-STE100 简明技术英语，以及你 `CONTEXT.md` 中的通用语言。用户调用，只有三行长。

  机制就在名字里。追求简洁的 skill 会因为变长而失败，一个 400 行的 skill 依然会让模型啰嗦，所以这个 skill 只有一个精确的前导词，别无其他。描述**输出**的名字（`/tldr`、`/no-fluff`）会让模型去删字，反而让你更难懂；命名**听者**的状态则同时要求两件事：更少的字**和**你缺失的上下文。它还复用你全局 `CLAUDE.md` 里已有的前导词，让 skill、`CLAUDE.md` 和每个 `CONTEXT.md` 都伸手去够同一批 token。

  它修复一条信息，并不防止下一条。针对行话的解法是预先用 `/grill-with-docs` 建立的共享语言；当你还没有共享语言时，才用这个。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)！- 把 `/wayfinder` 的单元命名为**决策工单（decision ticket）**，并用子 agent 把研究工单烧掉。

  人们总是把 wayfinder 的工单读成普通的*实现*工单，也就是一个待执行的构建切片，而 wayfinder 把它们当作**决策工单**：解决结果是一项决策的问题。skill 的描述和开头现在引入这个术语（并说明是什么使它成为一个决策工单），`ask-matt` / engineering README 的简介和文档页也随之更新，而一旦术语确立，"ticket" 仍是日常用词。`CONTEXT.md` 把 **Decision ticket** 记录为一个领域术语，于是 “避免用 ticket” 的指导不再与 wayfinder 对那个词的刻意使用相矛盾。

  研究工单不再被搁置，等一个单独发起的会话来处理。研究仍是一种真实的工单类型，它是一条下游决策所依赖的真正共享阻塞项，而那条依赖正是前沿的阻塞边存在的意义。改变的是它的解析方式：因为研究是 AFK 的，绘图阶段不会停下来读它。创建完工单后，绘图会话会为每张研究工单发起一个 `/research` 子 agent，并行把它烧掉，把发现捕获在一个一次性的 `research/<name>` 分支上，并附上上下文指针。研究工单是*每个会话一张工单*的唯一例外。

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)！- **破坏性变更：** 将 **`writing-great-skills`** 重命名为 **`writing-for-agents`**，重构它，并加入一个新的前导词。

  参考部分现在覆盖 agent 消费的任何文档：skill、`AGENTS.md` / `CLAUDE.md`、通过指针触达的文档，而不仅是 skill。`GLOSSARY.md` 被并入 `SKILL.md`（每个术语只有一处权威论述；`_Avoid_` 同义词列表和独立的 Predictability 定义被移除）；仅限 skill 的机制（frontmatter、模型调用 vs 用户调用、路由 skill、调用的切分）被分流到新的 `SKILL-MECHANICS.md`。该 skill 现在是**模型调用**的：在创建或编辑 skill、或修改 `AGENTS.md`/`CLAUDE.md` 时触发。`ask-matt` 的指针已更新。请用新名字重新安装；旧名字已不存在（没有别名）。

  精简一节新增了 **cache（缓存）**。单一事实来源现在越过文档延伸到环境中：`package.json` 脚本、配置文件、目录布局、`--help` 输出本身就是权威的，因此重述它们的文档只是一次查找的缓存，只有当查找成本高昂时才值得加载。正向目标是：缓存那些 agent 无法靠查看找到的东西（未写明的约定、某个选择背后的原因、没有配置会坦白的坑），而把单文件、单命令的查找留给环境，这样它们就不会过时。

- [#533](https://github.com/mattpocock/skills/pull/533) [`45afd80`](https://github.com/mattpocock/skills/commit/45afd8074a8b7de5fe073845d080fa9dd6c429fa) 感谢 [@mattpocock](https://github.com/mattpocock)！- 给 **`improve-codebase-architecture`** 的 Explore 步骤加入一个 YAGNI 范围过滤器。它不再平均地扫描整个仓库，而是锁定改动真正落地的地方：如果你点名一个方向，它就采用；否则它读取最近约 20 条 commit 消息，让探索偏向活跃开发的路径。没人碰的代码里的深化机会，是一笔你永远不会兑现的重构，杠杆只在你会持续编辑的地方生效，所以报告不再整理仓库里休眠的角落。

### 补丁变更

- [#763](https://github.com/mattpocock/skills/pull/763) [`77d207e`](https://github.com/mattpocock/skills/commit/77d207ef03219cc603e2832e1159cbdd1c91818e) 感谢 [@mattpocock](https://github.com/mattpocock)！- 打磨 `/ask-matt`：路由器现在覆盖阶段边界、wayfinder 的两个常见错误，以及它从未提到的两个 skill。

  **阶段边界。** 一个**阶段**是会话内部的一块工作：拷问、实现、QA，而两个阶段之间的边界，就是你要决定如何处理已经积累的上下文的地方。原来两条的 `Crossing sessions` 一节被一棵决策树取代，按顺序承载全部五个选项（**继续**、`/clear`、`/handoff`、**子 agent**、`/compact`），推理过程在新的 `PHASE-BOUNDARIES.md` 中披露。随之而来的是三处修正：

  - **`/handoff` 被夸大了。** 它读起来像是上下文窗口之间的通用桥梁。它其实很窄：只有当某样东西需要*转移*时你才需要它，换 harness、换目录、交给同事，或阶段中途 fork 出一个旁支任务。它换来的是可移植性。
  - **`/compact` 是默认，而不是首选。** 它位于树的底部，在上方四个更便宜或更精确的问题之后。从这里开始，会得到一个对摘要抹平的任何东西都自信地搞错内容的会话。
  - **两条分支完全缺失。** **继续**是首先要排除的那条，它是唯一一个把对话作为一手资料而非其摘要保留的动作；**子 agent** 处理任何范围收得足够紧、可以 AFK 运行的事。

  上下文卫生的逃生口现在写的是 `/compact` 而不是 `/handoff`（同一个 harness、同一个目录、在一个边界处，交接条款不适用），智能区间的数字从约 120k 更新到约 150k token。

  **Wayfinder 路由。** 人们在使用这个最重、认知负荷最高的流程时最常犯的两个错误：

  - **过度动用它。** 它比单次拷问更慢、更密集，所以被标为最重的流程，只留给真正装不进一个会话的点子，一个范围明确的功能属于 `/grill-with-docs`，不属于这里。
  - **在交接处迷失方向。** 当地图澄清后，wayfinder 会交接，它不负责构建：汇入 `/to-spec` 的主流程（它把地图里相互关联的决策压缩成一份可构建的计划），而不是把地图直接循环进 `/implement`。直接进 `/implement` 只适用于最后证明确实很小的努力。

  **缺失的路由。** `/grilling` 和 `/resolving-merge-conflicts` 此前完全不在路由器中，现在已加入，而 `grill-me` 与 `grill-with-docs` 的分流依据改为你是否处在一个工作目录中。

- [#502](https://github.com/mattpocock/skills/pull/502) [`44eed54`](https://github.com/mattpocock/skills/commit/44eed545186ffd0263e8004867750b80cfddd215) 感谢 [@mattpocock](https://github.com/mattpocock)！- 让 `/setup-matt-pocock-skills` 更友好，并使本地 markdown tracker 与当前 spec 对齐。

  - **Triage 标签**现在只在 `triage` skill 已安装时才询问，而且改成一个建议选“是”的问题（“保留默认的 triage 标签？”），而不是一轮覆盖式审问。当 `triage` 未安装时，这一节和 `docs/agents/triage-labels.md` 都会被跳过。
  - **把外部 PR 作为请求来源**不再是一个配置问题。GitHub/GitLab 模板仍带着这个开关，默认关闭；用户以后可以在 `docs/agents/issue-tracker.md` 中打开它。
  - **领域文档**默认单上下文，不再询问；只有当仓库显现出 monorepo 信号时才提供多上下文。
  - **本地 markdown 工单**现在是 `.scratch/<feature>/issues/<NN>-<slug>.md` 下一个工单一个文件，绝不再是一个合并的 `tickets.md`。`/to-tickets` 和本地 issue-tracker 模板现在一致了，而且 spec 文件是 `spec.md`（不是 `PRD.md`），以匹配 `/to-spec`。

  `setup-matt-pocock-skills` 和 `to-tickets` 的文档页已重新同步。

- [#532](https://github.com/mattpocock/skills/pull/532) [`170ad48`](https://github.com/mattpocock/skills/commit/170ad48655825783d0193e850e31a9aac957bb95) 感谢 [@mattpocock](https://github.com/mattpocock)！- 改写 **`grilling`** 以供通用。它的描述和正文不再把访谈限定在软件计划上：“this plan” 改成 “this”，“enact the plan” 改成 “act on it”，“exploring the codebase” 改成 “exploring the environment”。技巧本身未变，现在它读起来是对任何计划、决策或想法的压力测试。

- [#593](https://github.com/mattpocock/skills/pull/593) [`a4b2009`](https://github.com/mattpocock/skills/commit/a4b2009a1a3ac9575506c10b4c84f08f9bba7a38) 感谢 [@mattpocock](https://github.com/mattpocock)！- 重做 **`grilling`**，从一次一个问题改为一轮一轮。它现在会映射决策树，并在一轮编号问题中问出整个**前沿**，也就是所有前置条件都已解决的那个问题集合，然后根据用户的回答重新计算前沿并问下一轮。同样 13 个问题现在约 3 轮就落地，而不是 13 轮。环境能回答的事实被派给后台子 agent，这样研究永远不会卡住这一轮：只有位于某个正在运行的探索下游的问题才等它。当前沿为空时会话结束。

  一轮中的每个问题都以一个固定形态发出：`❓ **Q1** - **<title>**`，然后是正文（散文或选项），然后在单独一行 `➡️` 上给出推荐。一轮读起来像一份可快速浏览的编号列表，每个推荐在视觉上与问题分开，所以你可以按编号回答，而不用把问题复述回来。

  `grill-me`、`grill-with-docs` 和 `triage` 也一轮一轮地跑前沿：`triage` 的拷问步骤和 `grilling` 的 Codex `short_description` 现在也这么表述，而不是描述旧的节奏。一次一个问题的退出方式（你全局 `CLAUDE.md` 中的一行）保持不变。

- [#752](https://github.com/mattpocock/skills/pull/752) [`c66bdee`](https://github.com/mattpocock/skills/commit/c66bdeeee002d81e3f8b21403c07f9a0d7bea6da) 感谢 [@mattpocock](https://github.com/mattpocock)！- 从仓库中移除六个 skill。它们都不在 Claude Code 插件里，但六个都能通过 [skills.sh](https://skills.sh/mattpocock/skills) 安装，而后者提供仓库中的所有 skill，所以这正是从那个列表中消失的情况，以及每个 skill 的去向。

  四个退役的 skill，每一个都已被一个做得更好的 skill 吸收：

  - **`ubiquitous-language`** → **`/domain-modeling`**，它构建并维护整个领域模型，而不是从一次对话中倒出一份术语表。
  - **`design-an-interface`** → **`/codebase-design`**。什么都没丢：“设计两遍” 的技巧，也就是并行的子 agent 生成截然不同的设计，来自 Ousterhout，作为 `DESIGN-IT-TWICE.md` 随那个 skill 一起发布。
  - **`qa`** → **`/triage`** 和 **`/to-tickets`**。
  - **`request-refactor-plan`** → **`/to-spec`** 和 **`/improve-codebase-architecture`**。

  还有两个只属于我自己，绑在我的机器上，从没打算给别人。`personal/` bucket 也随它们一起消失：

  - **`edit-article`**
  - **`obsidian-vault`**，它硬编码了我自己 Obsidian vault 的路径。

  `skills/deprecated/` 作为一个 bucket 保留，现在是空的。`skills/in-progress/` 未变，现在按它实际的样子来描述：一个 beta 频道，故意发布，可通过 skills.sh 一次安装一个 skill。

- [#734](https://github.com/mattpocock/skills/pull/734) [`a2f9333`](https://github.com/mattpocock/skills/commit/a2f9333669ff53db762c87ecda5a15442060a3be) 感谢 [@mattpocock](https://github.com/mattpocock)！- 完成 `to-prd` → `to-spec` 的重命名：发布文本中现在只有 “spec” 这一个术语。

  - **`to-spec`** 不再以 “你可能把这份文档叫作 PRD” 开头，skill 和它的文档页里的这句括号说明都被删掉。本地 markdown tracker 模板也去掉了同样的保留说法。
  - **`code-review`** 在其 frontmatter 描述、两轴摘要和 spec 来源搜索顺序中，改为谈论最初的 issue/spec 而不是 issue/PRD。两份 README 已重新同步。
  - **GitHub 和 GitLab tracker 模板**现在说 “本仓库的 Issues 和 specs 以 GitHub/GitLab issues 的形式存在”，此前本地模板更新时它们还停留在 “PRD” 上，于是过时的术语传播进了它们被写入的每个仓库。
  - **`docs/engineering/research.md`** 曾指向 `https://aihero.dev/skills-to-prd`，那是重命名后 skill 的一个失效 slug；现在它像其他十九个文档页一样链接到 `to-spec`。

  CHANGELOG 和已有的 changeset 在记录这次重命名本身时仍写着 PRD，那是正确的。

## 1.1.0

### 次要变更

- [#406](https://github.com/mattpocock/skills/pull/406) [`930a450`](https://github.com/mattpocock/skills/commit/930a450089f77a49af09001d955db8452a4b867d) 感谢 [@mattpocock](https://github.com/mattpocock)！- 让 **`ask-matt`** 路由器跟上完整的 skill 集。它现在映射了此前缺失的五个 skill：**`tdd`**（作为 `implement` 驱动的红绿引擎织入主流程）、**`diagnosing-bugs`**（一个新的 “出问题了” 入口，此前 bug 没有对应路由）、**`domain-modeling`** 和 **`codebase-design`**（一个新的 “底层词汇” 章节），以及 **`grilling`**（共享的访谈原语）。`prototype` 被充实为一个独立项，描述也从 “用户调用的 skill” 扩展为 “这些 skill”。`CLAUDE.md` 中加入了一条维护规则，让今后任何 skill 的新增/重命名/移除或流程变动都触发一次 `ask-matt` 复查，与已有的文档页重新同步规则并列。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)！- 推广并加固 **`code-review`**。in-progress 的 **`review`** skill 重命名为 **`code-review`**，并从 `in-progress/` 移到 `engineering/`：它现在随插件发布，列在顶层和 Engineering README 中（Model-invoked），并有 `docs/engineering/code-review.md` 文档页。`implement` skill 和文档都指向 `/code-review`。

  它还在 Standards 轴上获得一个常开的 **Fowler 坏味道基线**，约 12 条精心设计的高信号 “代码中的坏味道”（神秘命名、重复代码、依恋情结、数据泥团、基本类型偏执、重复开关、霰弹式修改、发散式变化、投机性泛化、消息链、中间人、拒绝继承），作为固定基线内联进 `SKILL.md`，与仓库记录的任何标准并列，而不是新的第三根轴。两条约束保证它安全：仓库有文档记录的标准覆盖基线，每条坏味道都作为判断而非硬性违规来报告。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)！- 在两个方向上打磨 **`grilling`**。

  **确认关卡。** agent 在你确认已达成共识之前不会执行计划，把 skill 原有的 “共享理解” 完成标准变成一道明确的停止关卡。`description` 还借用了预训练的 **`grill`** 前导词（“Grill the user relentlessly”）来强化调用，文档页也已重新同步。

  **事实 vs. 决策。** Grilling 现在把*事实*（去查，探索代码库）和*决策*（逐条交给人并等回答）分开。原来那句一概而论的话 “如果一个问题可以靠探索代码库来回答，那就去探索代码库”，是为有人在场的场景写的，但当另一个 skill 在解析工单的框架里运行 grilling 时，它读起来像是允许自主回答*决策*。把两者分开，能防止一个拷问 agent 抢先回答自己的问题。

- [#463](https://github.com/mattpocock/skills/pull/463) [`af6d692`](https://github.com/mattpocock/skills/commit/af6d6922c3e2b5288eef155346cbe319e4ed3bd0) 感谢 [@mattpocock](https://github.com/mattpocock)！- 给 **`writing-great-skills`** 加入两种相邻的引导失败模式，都关于你以为 “不太对” 的语言仍然在引导 agent。**否定**是大象，用禁令来引导：说出*不要*做什么会把被禁的行为拖进上下文，使它*更*容易被调用，而不是更不容易（别想大象），所以解法是提示**正面**。**负空间**是虚空，是对你*省略*的东西所做引导的盲区：一个 skill 拒绝做的每个决策都被交给了 agent 的先验，而不是保持中立，所以解法是读草稿里的沉默，并有意决定每一处省略（填上它，或把它留成一个真正的**分支**）。两者保留为两条而非一条，因为它们带着不同的诊断和不同的解法，每一条都有一整个 `GLOSSARY.md` 词条加一条 `SKILL.md` 失败模式要点，与其他每种失败模式的承载方式一致。

- [`850873c`](https://github.com/mattpocock/skills/commit/850873cd73d5f81826ebf512ad35d2b1e113001f) 感谢 [@mattpocock](https://github.com/mattpocock)！- 让 **`prototype`** skill 可由模型调用，这样 agent 能自主调用它（其他 skill 也可以）。它的描述围绕前导词 *prototype* 重写：能回答设计问题的一次性代码，每个分支一个触发条件（状态/逻辑健全性检查，或 UI 探索）。

- [#409](https://github.com/mattpocock/skills/pull/409) [`0d74d01`](https://github.com/mattpocock/skills/commit/0d74d01cbc64ca27778a49b38599f70c534e76a0) 感谢 [@mattpocock](https://github.com/mattpocock)！- 加入 **`research`** skill，一个小型、模型调用的 skill，它启动一个**后台 agent**，针对**一手资料**（官方文档、源代码、spec、第一方 API）调查一个问题，然后把一份带引用的 Markdown 文件留在仓库存放这类笔记的地方。这是可外包的阅读苦力：你继续工作，它去读，你拿回一份可以据此拷问、规划或设计的文档。列在顶层和 Engineering README 中（Model-invoked），加入 `.claude-plugin/plugin.json`，有 `docs/engineering/research.md` 文档页，并在 `ask-matt` 中作为 Standalone 路由。

- [#469](https://github.com/mattpocock/skills/pull/469) [`a0329ba`](https://github.com/mattpocock/skills/commit/a0329ba95751f58566ed7ab484475917a68f1629) 感谢 [@mattpocock](https://github.com/mattpocock)！- 把 **`to-issues`** skill 拆成一个精简的 **Process** 和一个 **Reference** 章节，并教它处理**大范围重构**：一次机械改动（比如重命名一列），其**影响范围**扇面铺满整个代码库，一次打断成千上万个调用点，导致任何垂直切片都无法变绿。起草步骤现在指向两个并列的参考块：用于普通 tracer bullet 的 **Vertical slice rules**，以及 **Wide refactors**，后者按**扩展-收缩**来切片改动（在旧形式旁扩展新形式，按影响范围的大小分批迁移调用点，然后收缩掉旧形式），让 CI 一批一批地保持绿色，或者在做不到时，只在最后一个集成并验证的 issue 处变绿。issue 正文模板也移入了 Reference。

- [#464](https://github.com/mattpocock/skills/pull/464) [`386d4ff`](https://github.com/mattpocock/skills/commit/386d4ff719a7c420ad1454232d0436b01f1b8c17) 感谢 [@mattpocock](https://github.com/mattpocock)！- 统一规划类 skill。**`to-prd` 重命名为 `to-spec`**，spec 现在是唯一贯穿的术语（为了可发现性，它仍以 “你可能把这份文档叫作 PRD” 开头）。**`to-plan` 和 `to-issues` 合并成一个 `to-tickets` skill，`to-issues` 被删除。**

  `to-tickets` 把一份计划、spec 或对话拆成一组**工单**，也就是 tracer-bullet 式的垂直切片，每一片都声明自己的**阻塞边**。同一份产物根据 `/setup-matt-pocock-skills` 配置的 tracker 有两种读法：**本地文件**（`tickets.md`）把边写成文本，你从上到下手工推进；**真实 tracker** 把它们写成原生阻塞链接，于是任何阻塞项已完成的工单都位于前沿，多个 agent 可以同时运行。无论哪种介质，边都活在工单里，介质只决定是否有东西并行地对这些边采取行动。

  发布时优先使用 tracker 的**原生子 issue** 来表示父项 → 切片，以及**原生阻塞边**来表示 `Blocked by`（在 tracker 支持的地方），保留 `## Parent` / `## Blocked by` 正文章节作为回退。“What to build” 模板指向 `/prototype` 的代码所在之处，而不是内联它的一段片段。

  `ask-matt` 的主流程现在路由为 `idea → /to-spec → /to-tickets → /implement`，并有面向人的文档页 `docs/engineering/to-spec.md` 和 `docs/engineering/to-tickets.md`。

- [#464](https://github.com/mattpocock/skills/pull/464) [`0557d57`](https://github.com/mattpocock/skills/commit/0557d57579d9b3d39839fdaf8d4a6542b17539ce) 感谢 [@mattpocock](https://github.com/mattpocock)！- 确定 wayfinder 在文档中的位置：它是一个**情境性入口**，而不是新的主入口流程，以拷问为主导的 *idea → ship* 链条仍是前门（把 wayfinder 加冕为默认主干是一个 v2 规模的举动，不属于 1.1）。**`ask-matt`** 路由器现在点名 wayfinder 的具体触发条件：一个全新项目或一个巨大的功能构建，大到装不进一个会话，而两个拷问前门（**`grill-me`**、**`grill-with-docs`**）会**向上**指向 wayfinder，提示那种大到单会话装不下的努力，于是从读者真正开始的地方就能发现这个入口。

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)！- 推广并重塑 **`wayfinder`**，这个 skill 用于规划单个 agent 会话装不下的一大块工作。它从 `in-progress/` 移到 `engineering/`（插件条目、顶层 + Engineering README 中列于 **User-invoked**、`docs/engineering/wayfinder.md` 文档页，以及 `ask-matt` 中的一条路由），作为一个成熟的 skill 落地。促成这一点的重命名和重塑：

  - **`decision-mapping` 重命名为 `wayfinder`**，通过 `/wayfinder` 调用。“决策地图” 既术语化又不准确，实际上只有一种工单类型是决策。重塑改为绘制一条穿越雾状问题的路线，给出一个连贯的前导词框架：**战争迷雾**、**前沿**、**地图**，而不是在之上叠加一个生造的术语。
  - **目的地作为前导词。** 寻路是找到通往目的地的*路*，而不是冲上去构建它。命名目的地是绘图的第一步，它确定范围并塑造每张工单，于是地图获得一个每次会话都要对准的 `## Destination` 字段，triage 在任何工单存在之前就把它定下来。
  - **规划，不执行。** 地图产出**决策，而不是交付物**；当在有人去构建之前再无可决之事时，它就完成了。一个努力可以在它的 Notes 中覆盖这一点。
  - **地图是索引，不是存储。** 一条决策只活在一个地方，也就是它的工单里，所以地图只做摘要和链接，绝不重述；把迷雾晋升为工单会清除已晋升的部分，这样没有任何东西滞留在两处。
  - **默认协作。** 地图从本地 Markdown 文件移到仓库的 issue tracker 上：一个 `wayfinder:map` issue，它的工单是子 issue，也就是团队可以关注的一个共享 URL。会话以低分辨率加载地图，并按需放大到工单。Wayfinder 通过 `docs/agents/issue-tracker.md` 中的一个指针保持与 tracker 无关（GitHub、GitLab、本地 markdown），而 `setup-matt-pocock-skills` 会植入 “Wayfinding operations” 一节。
  - **通过指派来认领，而不是标签。** 会话通过把工单指派给主导开发者来认领它，被指派人*就是*认领，从而把标签词汇释放给 `wayfinder:<type>` 单独使用。
  - **原生阻塞。** 阻塞优先使用 tracker 的原生依赖关系，它会在 tracker 自己的 UI 中把前沿可视化，让人无需打开地图就能看到可做什么。GitHub 和 GitLab 模板写明了原生做法，并以正文约定作为回退。
  - **迷雾 vs. 范围外，分开。** 两个命名直白的地图章节：`## Not yet specified`（范围内的迷雾，随前沿推进而晋升）和 `## Out of scope`（被判定超出目的地的工作，关闭，永不晋升），于是超出目的地的工作不再读起来像可拿取的前沿。
  - **第四种 `task` 工单类型。** 用于真正阻塞某项决策的手动工作（开通权限、搬运数据、注册服务），这是唯一一种*做*而非决策的类型，靠解开一个决策的阻塞来赢得自己的位置。
  - **HITL / AFK 工单分类。** 每种工单类型要么是 **HITL**（人在环中，拷问、原型）要么是 **AFK**（agent 独自，研究；task 两者皆可）。一张 HITL 工单只有通过对谈才能解析，所以 “等人类” 从标签里自然得出：一个回答自己问题的拷问 agent，按定义就破坏了 HITL。（这修复了学生报告的 `/wayfinder` 拷问*自己*而不是人类的现象。）
  - **恢复无迷雾早退。** 如果开场广度优先的拷问没有发现迷雾，这段旅程小到一个会话就够，于是它停下来问你想如何继续，而不是构建一张没人需要的地图。

### 补丁变更

- [#464](https://github.com/mattpocock/skills/pull/464) [`639df6e`](https://github.com/mattpocock/skills/commit/639df6e7386dfddc739b2aecdeff37a876f2483b) 感谢 [@mattpocock](https://github.com/mattpocock)！- 把 **`tdd`** 重塑为一个纯参考 skill，并补上一个缺失的反模式。

  **纯参考。** 红 → 绿 → 重构循环由模型已有的前导词锚定，所以分步 Workflow 大多是在复述这个循环。删掉 Workflow 和逐轮检查清单；把它们唯一持久的想法，也就是垂直切片 / tracer bullet，折进 Anti-patterns 一节和一份简短的 Rules-of-the-loop 列表。引入 **seam（接缝）** 作为测试该放哪里的前导词：只在预先约定的接缝处测试，并在写任何测试前先与用户确认。同时删掉重构阶段，TDD 现在只有红 → 绿；重构属于评审阶段，所以重构规则和 `refactoring.md` 被移出（它的归属是 `code-review`）。

  **同义反复的测试。** 加入同义反复测试这个反模式：一个断言是用代码自己的计算方式重算出来的测试，天然会通过却提供零信心，这不同于已涵盖的实现耦合反模式。在相同位置以对等条目加入：一条 Philosophy 原则（期望值必须来自独立的事实来源）、一道检查清单关卡，以及 `tests.md` 中一对 BAD/GOOD 示例。

- [`e00eadb`](https://github.com/mattpocock/skills/commit/e00eadb4bb32c3d5a631ead1a5ed5d6a7c5f74e2) 感谢 [@mattpocock](https://github.com/mattpocock)！- 扩展 **`triage`** skill 以对外部 pull request 做 triage，把 PR 当作一份附带代码、走同样角色和状态机的 issue。PR 与 issue 内联并列流动（由每仓库的配置开关控制），发现功能只呈现外部 PR，仅限 bug 的 “复现” 步骤泛化为一个统一的 “验证主张” 步骤，冗余检查把已实现的请求解析为 `wontfix`，而不污染范围外知识库。`setup-matt-pocock-skills` 为 GitHub/GitLab 加入了 PR 作为请求来源的开关。

- [#472](https://github.com/mattpocock/skills/pull/472) [`d869d45`](https://github.com/mattpocock/skills/commit/d869d45afc32beab1c2d1350f8de5e81589512cd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 修复 **`wayfinder`** 硬编码 issue-tracker 文档路径的问题，那破坏了其余套件所依赖的间接层。

  `to-issues`、`to-prd` 和 `triage` 从不点名路径，它们通过 `setup-matt-pocock-skills` 写入 `CLAUDE.md` / `AGENTS.md` 的 `### Issue tracker` 块来解析 tracker，那块内容无论文档在哪都指向它。Wayfinder 却固定写死了字面路径 `docs/agents/issue-tracker.md`，所以在一个把 agent 文档放在别处的仓库里，它会静默回退到本地 markdown tracker，即使那个仓库的 `CLAUDE.md` 明确声明用的是 GitHub issues。现在它通过同一个指针解析文档，并按名字读取它的 “Wayfinding operations” 一节，让整个套件的间接层保持一致。

## 1.0.1

### 补丁变更

- [`d20ee26`](https://github.com/mattpocock/skills/commit/d20ee2684e2a9442698ac3c1e0f2c5b68c4cf296) 感谢 [@mattpocock](https://github.com/mattpocock)！- 让 **`teach`** skill 以复用为先。课程现在由 `./assets/` 中可复用的**组件**构成：样式表、小测部件、模拟器、图表助手。复用是默认：agent 在编写课程前先读 `./assets/`，基于已有内容构建，并把任何新的、可复用的东西提取成组件，而不是内联。

## 1.0.0

### 主要变更

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 加入 **`ask-matt`** skill，一个用户调用的路由器，把你指向适合你处境的 skill 或流程。

  **破坏性：** `ask-matt` 在本仓库中路由其他用户调用的 skill，所以它预期它们都已安装。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 加入共享的设计 skill，并把现有 skill 重新接到它们上。

  - 新增 **`codebase-design`** skill：深模块的词汇（模块、接口、深度、接缝、适配器），以及把大量行为放在一个小接口背后的原则。此前住在 `improve-codebase-architecture/LANGUAGE.md` 里的语言现在搬到这里，并泛化以供跨 skill 复用。
  - 新增 **`domain-modeling`** skill：主动构建并打磨项目的领域模型，用术语表对术语做压力测试，并保持 `CONTEXT.md` 和 ADR 为最新。
  - `improve-codebase-architecture` 现在从 `/codebase-design` 汲取架构词汇，从 `/domain-modeling` 汲取领域模型。
  - `tdd` 现在依靠 `/codebase-design` 提供接口设计指导，它内联的 `deep-modules.md` / `interface-design.md` 笔记被移除，让位于共享 skill。
  - `grill-with-docs` 现在通过 `/domain-modeling` 内联构建领域模型。

  **破坏性：** 这些 skill 现在依赖新的 `codebase-design` / `domain-modeling` skill，所以你也必须安装它们。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 移除 **`caveman`** 和 **`zoom-out`** skill。

  - `caveman` 是我正在测试的另一个 skill 的重复品，本就没打算公开。
  - `zoom-out` 在实践中没人用，所以从仓库中移除。

  **破坏性：** 两个 skill 都已被移除。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 把 **`diagnose`** skill 重命名为 **`diagnosing-bugs`**。

  **破坏性：** 用 `/diagnosing-bugs` 调用它，旧的 `/diagnose` 名字已不存在。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 用 **`writing-great-skills`** 替换 **`write-a-skill`**。

  - 移除 `write-a-skill`。
  - 加入 `writing-great-skills`（连同它的 `GLOSSARY.md`），这是关于如何写好、改好 skill 的参考：让一个 skill 可预测的词汇和原则，把无效动作追查到句子级别。
  - 把 `grilling` 暴露为一个模型调用的 skill，也就是 `grill-me` 和 `grill-with-docs` 背后可复用的访谈循环。

  **破坏性：** `write-a-skill` 已被移除；请改用 `writing-great-skills`。

### 次要变更

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 加入 **`resolving-merge-conflicts`** skill，一个用于解决进行中的 git merge 或 rebase 冲突的循环。独立，不依赖其他 skill。

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 在文档中把 skill 分类法从 **Commands / Skills** 重命名为 **User-invoked / Model-invoked**，并加入 `docs/invocation.md` 定义这种划分：用户调用的 skill 只有你输入它们时才可触达，存在是为了编排；模型调用的 skill 在任务合适时也能被自动触达。用户调用的 skill 可以调用模型调用的 skill，但绝不能调用另一个用户调用的 skill。

### 补丁变更

- [`47bde84`](https://github.com/mattpocock/skills/commit/47bde84da032afb2e5058f997f3bbca47d321dbd) 感谢 [@mattpocock](https://github.com/mattpocock)！- 收紧 **`review`** skill：快速失败的引用检查、单一来源的规则，以及无效动作的削减。
