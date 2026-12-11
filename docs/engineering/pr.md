## 它做什么

`pr` 定义一份 pull request 正文的形状：一个展示改动的 **Summary**，一个证明它有效的 **Evidence**，以及一个关于落地它有多大风险的 **Merge Danger** 判断。它是一个格式参考，不是工作流。它不推送分支、不开 PR，也不决定 PR 里放什么。它告诉 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 在写正文时该长什么样。

summary 是一幅图，不是一段话。默认的 PR 正文用散文描述 diff。这一个挑选**最小的视图**来把关键点讲清楚（伪代码、调用树、组件树、文件树、Mermaid 图，或一个塑形过的 diff），并让周围的文字保持简短。评审者已经打开了 diff，所以正文在他们读之前先向他们展示它的形状。

## 何时使用

输入 `/pr`，或者每当 agent 在写 PR 正文时，它会自动使用。

| 你的处境 | 使用 |
| --- | --- |
| 一个分支准备好了，需要一份评审者能快速扫的正文 | `pr` |
| 代码写好了，但还没人评审 | 先 [code-review](https://aihero.dev/skills-code-review)，然后 `pr` |
| PR 已开，评审意见在回来 | 本集合里还没有对应的；`pr` 只写正文 |

## 模板

三个部分，按这个顺序：

- **Summary**：一个或多个小图，每个紧挨着它所支撑的简短文字。用一个，有时几个，很少全部用上。只保留评审者需要的调用、文件、props 和边界。
- **Evidence**：一个前后对比。当改动是可视的、且[环境](https://www.aihero.dev/ai-coding-dictionary/environment)能截图时，截图是最强的证据。否则，用那个曾经失败、现在通过的确切测试，写成伪代码，或者用变化了的 console 输出。
- **Merge Danger**：这个改动是**单向门**还是**双向门**，以及它的**影响范围**。双向门逆转便宜；单向门（破坏性迁移、移除公共 API、难以逆转的决定）不然。影响范围点名如果改动错了什么会坏：布局偏移、API 的消费者、移动端响应性。

门的判断是核心想法。它把 "这个能安全合并吗？" 从一种直觉变成一条评审者可以不同意的明确主张。它也告诉他们把[人工评审](https://www.aihero.dev/ai-coding-dictionary/human-review)的力气花在哪。对一个影响范围小的双向门快速扫一眼，对单向门慢慢读。

## 常见问题

**我能相信 agent 自己的门判断吗？**

不能盲目相信，而这正是把它写出来的意义。写这个改动的 agent 正是给它打分的人，所以当它说 "双向门、影响范围小" 时，要最怀疑。diff 也常常隐藏一个改动能否逆转。正如一位用户所说，"回滚一个 commit 并不会撤回已经发出的一批邮件"，而一个带标记的灰度发布保持双向，只到第一次写入落到新格式为止。这个 skill 给 agent 的是一个定义（破坏性动作和难以逆转的决定是单向的），不是一份清单，所以要最仔细地检查 Merge Danger 那一行。两件事有帮助：确保 agent 面前有[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)或[规格](https://www.aihero.dev/ai-coding-dictionary/spec)，而不只是 diff；并把你的仓库始终当作单向处理的那些改动（schema 迁移、任何向外发布或删除的东西）写在 agent 做判断前会读到的地方。

**它替我开 PR 吗？**

不。`pr` 只覆盖正文。[implement](https://aihero.dev/skills-implement) 以提交到当前分支结束。关于一个能开 PR 的 skill 或选项（一个 `/to-pr`，或者 `implement` 开 PR 而不是提交）的请求仍是开放的提议。一位用户的变通办法是在本地对 `implement` 做一句覆盖，告诉它开 PR。[implement-spec](https://aihero.dev/skills-implement-spec) 是例外：当你的 issue tracker 通过 PR 关闭工作、或你要一个时，它开一个草稿 PR。因为 `pr` 是模型调用的，每当你让它开 PR 时，agent 就用这个形状写正文。

**它不会又产出一堆文字和图吗？**

这个 skill 的设计正是为了防止那样，但仍可能发生。用户对 agent PR 正文的抱怨很一致："一段很长的摘要，但我需要知道的只是改了什么、怎么验证的、什么可能坏、以及能不能安全合并。" skill 告诉 agent 跳过开场白、保持文字简短、挑最小的视图，通常一个图、很少全部。如果你还是得到一叠图，是 agent 忽略了那条。如果正文因为 diff 大而大，问题是 PR 的尺寸，`pr` 不会替你拆它。

**我的仓库已经有 PR 模板。哪个优先？**

默认都不优先。`pr` 有自己的模板，不查找 `.github/pull_request_template.md` 或类似的东西。几位用户要求 skill 使用仓库的模板。如果你什么都不做，agent 对同一份文档就有两条相互竞争的指令。在你的仓库 agent 文档里解决它，例如填好仓库模板，把 Summary、Evidence 和 Merge Danger 放在它下面。

**输出是 HTML 吗？为什么 Mermaid 图不渲染？**

输出是一份 markdown PR 正文，不是 HTML 页面。GitHub 和 GitLab 在 PR 描述里渲染 Mermaid 块，但终端不渲染，所以当 agent 还在本地把它显示给你时，图看起来像原始文本。CLI 框架上的用户用一个 ASCII Mermaid 渲染器、或让 agent 把一个 HTML 版本附到 PR 上来变通。Mermaid 是六种视图之一。调用树、文件树或塑形过的 diff 在任何地方读起来都一样。

**它能梳理回来的评审意见吗？**

不能。它写完正文就停。用户不止一次要求一种方式来分流其他开发者或评审 bot 的意见（哪些值得处理、哪些不是问题）。这个 skill 不做那件事。

**PR 变化时它保持正文最新吗？**

不。它在某个时间点写正文，一份在评审中变化的 PR 会让那份正文过时。大改动之后让 agent 重写正文。agent 又是在写 PR 正文，所以它用同样的形状。

**我的改动没有 UI。Evidence 里放什么？**

除了截图的一切。只有当改动是可视的，截图才是最强的证据。对一次迁移、一个后台作业或一次重构，证据是那个之前失败、现在通过的确切测试，或者变化了的 console 输出。光说 "测试绿了" 是一个主张，不是一个前后对比。

**它能把正文标记为 LLM 写的吗？**

它自己不能。一位用户的做法是在仓库的 agent 文档里放一条常驻指令：agent 写的每个 issue、评论和 PR 都以一行披露结尾。那条规则属于仓库，因为它覆盖 agent 发布的一切，而不是只属于某一种文档的模板。

## 见效的标志

- 仅凭 Summary 的图你就能说出 PR 改了什么，而不用打开 diff。
- 正文没有开场白：它从 Summary 标题开始。
- Evidence 部分展示了一个前和一个后，而不是一句 "测试通过" 的主张。
- 每个 PR 都陈述了一个门和一个影响范围，而单向门正是你放慢速度的那些。

## 它在流程中的位置

当构建以 pull request 交付时，`pr` 位于评审和 retro 之间：`to-spec → to-tickets → implement → code-review → pr → retro`。它是模型调用的，所以当 agent 在那条链之外写 PR 正文时，它也会自己触发。

- [code-review](https://aihero.dev/skills-code-review) 在它之前运行，因为 PR 正文应该描述一个已经评审过的 diff。
- [implement](https://aihero.dev/skills-implement) 产出正文所描述的那些 commit。

当你不确定当下需要哪个 skill 时，[ask-matt](https://aihero.dev/skills-ask-matt) 在整个集合里为你指路。
