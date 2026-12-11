## 它做什么

`wizard` 生成一个交互式 bash 脚本，一步一步地带一个人类走完一个手工流程：接好第三方服务、跑一次性的迁移、把一个项目从状态 A 挪到状态 B。它打开每个 URL，说清该点什么、复制什么，捕获返回来的东西，并写进 `.env` 文件和 GitHub Actions secrets。

[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 写这个脚本；它从不运行它。你运行，在你自己的机器上。wizard 是一个程序，不是一份指令清单。脚本按顺序运行每一步，并保存你输入的值。你要做的就是点击、粘贴、按回车。

## 何时使用

你可以输入 `/wizard`，agent 也能自己使用它。当它碰到一个必须由你采取的步骤（一把它造不出来的 key、一个它点不了的 dashboard），它给你生成一个 wizard，而不是把指令写进聊天的滚动区里被冲走。

当下一个挡住你的是一趟 dashboard 之旅时，就使用它：

| 情形 | wizard 做什么 |
| --- | --- |
| 一个新开发者需要配好六个服务，应用才能启动 | 按顺序打开每个 dashboard，捕获 key，写进 `.env` 和 CI |
| 一次性迁移需要按特定顺序扳动开关 | 把不可逆的步骤排在确认关卡之后 |
| 一个项目需要从状态 A 搬到状态 B，只此一次 | 带过整个过渡，并报告它做不了什么 |
| 你正要把这些步骤写进 README | 改为写一份可执行的版本，某步过时它会明显失败 |

不要用它来*决定*构建什么；那是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 和 [to-spec](https://aihero.dev/skills-to-spec) 的工具。

## 前置条件

生成一个不需要任何前置条件。它写出的 wizard 跑在 bash 上，当某个阶段要设置 GitHub secret 或 variable 时使用 `gh`。如果 `gh` 缺失或未认证，运行不会失败。那个阶段显示一个警告，结尾的总结告诉你哪些要手工设置。

## 阶段

一个**阶段**是一个屏幕上的一项聚焦任务。脚本在阶段之间清屏，所以一个超出屏幕的阶段会丢掉滚上去的部分。你按依赖顺序编写阶段，并设置 `TOTAL_STAGES`，它驱动进度显示。

[skill](https://www.aihero.dev/ai-coding-dictionary/skill) 在写任何脚本之前先划定流程范围。它读仓库而不是冷冰冰地提问：`.env*`、`docker-compose*`、框架配置，以及 `.github/workflows/` 里每一个 `secrets.*` / `vars.*` 引用。那些引用中的每一个都是 wizard 必须产出的值。然后它把排好序的阶段列表展示给你确认。只有你确认之后，它才把每个阶段映射到人类要走的精确路径（"Dashboard → Developers → API keys → Reveal test key → copy"）。在它不知道当前 UI 的地方，它问你或查文档，而不是编造点击。

对每个捕获到的值，划定范围时决定它去哪：

| 去向 | 何时 |
| --- | --- |
| 只进 `.env` | 本地开发需要，CI 不需要 |
| GitHub secret | CI 读取，且敏感 |
| GitHub variable | CI 读取，且公开 |
| `.env` 和 secret 都要 | 本地开发和 CI 都需要 |
| 哪都不去 | 那一阶段是纯动作：扳一个开关、升级一个套餐 |

## 模板已经解决了体验

[模板](https://github.com/mattpocock/skills/blob/main/skills/engineering/wizard/template.sh)附带了整套体验：带剩余时间的进度、确认关卡、包括 WSL 在内的跨平台 URL 打开、secret 的隐藏输入、幂等的 `.env` 更新、`gh secret` / `gh variable` 写入，以及一份结尾总结列出它不得不跳过的所有东西。`STAGES` 标记之上的一切是一个固定库，在每个 wizard 里都一样，绝不手工编辑。因为那个库从不改变，每个 wizard 的行为都一样。每个 wizard 唯一的工作是划定流程范围并编写它的阶段。

写 wizard 的 agent 从不端到端运行它，因为脚本会打开浏览器并等待人工输入。它改为静态检查它：`bash -n`、可用的地方跑 `shellcheck`，以及追踪每个值都落在划定范围说的地方、每个 `set_secret` 名字都匹配 CI 里一个真实的 `secrets.*` 引用。所以第一次运行是你的，那次运行就是测试。

## 默认一次性

| 你有什么 | 脚本怎么处理 |
| --- | --- |
| 一次性迁移、个人设置、你永远不会重复的过渡 | 存到 scratch 或 `scripts/` 路径，跑它，删掉它 |
| 仓库里下一个人也需要的设置路径 | 提交它，从 README 链接过去，让他们跑脚本，而不是重新问 agent |

## 常见问题

**我的 API key 会进模型的上下文吗？**

不会。agent 写一个脚本；它不运行它。你自己运行脚本，它用终端隐藏输入捕获 key，并直接写进 `.env` 或 `gh secret`。wizard 是一个 CLI，模型没有连到它。这只对 wizard 在运行时捕获的值成立。如果你在划定范围时把一个 key 粘贴进聊天，它就像任何其他粘贴的文本一样进了[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。

**我能回去改一个输错的值吗？**

运行中不行。没有返回按钮。阶段向前跑，第 3 阶段答错意味着 Ctrl-C 然后重跑。重跑很便宜，因为任何已经写进 `.env` 的值都作为默认值提供回来，所以你对着答对的阶段一路按回车，只重输错的那一个。用户在发布那一周就要求这个，还开着："太好用了！不过有个问题，有没有办法回去改我已经输入的东西？"

**它知道我已经设置了什么吗？**

部分知道，而且比发布时的反应所设想的要少。它在提问前读仓库（你的 `.env` 文件、`docker-compose`、框架配置、CI 里的 `secrets.*` 引用），所以它按缺失的值划定范围，而不是像 README 那样从零开始。它不做的是检查第三方服务。如果一把 key 在你的 `.env` 里，wizard 把它提供回来、回车就保留；如果你已经建了 Stripe 账号但从没保存 key，wizard 仍然把你送到 dashboard 去拿。

**它在工作流里处于什么位置，在 grilling 和规格之后吗？**

没有特定位置。它是独立工具，不是链上的一步。常见的猜测是 `/grill-with-docs → /to-spec → /wizard`，那个顺序没问题，但触发条件是一段手工流程出现，那可以发生在任何时点：开始前、构建中途、或交付很久之后。它也能当发现工具用。划定范围会找出一个任务隐藏的前提，比如你还没想到的三把 API key，在你承诺做那项工作之前。

**它在 Claude Code 之外能用吗？**

脚本能。它是纯 bash，不管什么[框架](https://www.aihero.dev/ai-coding-dictionary/harness)生成它，运行都一样。skill 本身是模型调用的，所以到处都列着它：在 Claude Code 里输入 `/wizard`，在 Codex 里输入 `$wizard`，或者只是描述你卡住的设置。模型调用也让它避开 [#693](https://github.com/mattpocock/skills/issues/693)，那个问题里 Claude 的桌面和 web 应用把*用户调用的* skill 从[模型](https://www.aihero.dev/ai-coding-dictionary/model)列表里丢掉，报告成没安装。

**它以前不是用户调用的吗？**

以前是。现在是模型调用的，所以当 agent 碰到一个必须由你采取的步骤时，它会自己使用。你以前能做的没有任何失效。模型调用让 agent 和你都能调用这个 skill，所以 `/wizard` 行为如前。这个改动修好了一个失败。以前，一个在构建中途撞上凭据墙的 agent，会把六个编号步骤倒进聊天让你手工照做。现在它写一个 wizard。

**它以前在 `in-progress/` 里。现在在哪？**

`engineering/`，从 v1.2 起。它从 beta bucket 毕业，现在随插件发布，所以它和其他提升过的 skill 一起到达，不需要单独安装。毕业时它的行为没变。

## 见效的标志

- 在任何脚本存在之前，你被展示一份有序的阶段列表、每个阶段产出的值，并被要求确认。
- 每个 URL 都在请求来自那一页的值之前被打开。你从不会被要求粘贴一个还没被送去取的东西。
- secret 是盲打的。没有敏感信息回显到你的滚动记录里。
- 每个阶段装得进一个屏幕。你需要的东西没有滚走。
- Ctrl-C 后重跑从你离开的地方继续，把已保存的值作为默认值提供回来。
- 最后的屏幕列出它写了什么，并单独列出它做不了、你必须手工完成什么。

## 它在流程中的位置

`wizard` 是一个随时可用的独立 skill，位于自动化停止、人类必须点击的那条线上。它最近的邻居是 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills)，因为两者存在的目的都是把一个仓库带进可用状态。那个配置这套 skill，`wizard` 为其他一切生成一条设置路径。它也和 [implement](https://aihero.dev/skills-implement) 搭配：当一个构建交付了一个需要凭据或手工切换的特性时，wizard 覆盖只有人能做的步骤。当你不确定当下该用哪个 skill，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
