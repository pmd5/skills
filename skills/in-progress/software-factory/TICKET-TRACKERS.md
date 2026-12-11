# 工单 tracker

> 调研于 2026-10，不保证是最新的。用它来建立整体认识，然后自己研究当前的选项：产品、价格、限制和 beta 变化很快。

工单 tracker 是工厂面向人的界面。下面每种类型都是一个切入点：先了解它是什么、工厂何时选择它，再对照[进一步研究](#进一步研究)中的问题来审视这些例子。

## 类型

### 1. Git 托管平台的 tracker

内置在 git 托管平台里的 tracker，工单、分支和 PR 共用一个产品、一套权限模型和一个身份。当工厂规模小、团队已经在 git 托管平台上工作，或仓库是公开的时候，就选它。这就是 "All on GitHub" 设计：git 托管平台的 CI 无需任何胶水代码就填上了编排器这个槽位。标签是可靠的路由器，因为状态存放在另一块看板上。外部开发者就在代码所在的地方提工单；非开发者需要一个账号，所以通过一个反馈按钮经由 API 来提。自托管的 git 托管平台会把它们的 tracker 一起带上。

- [GitHub Issues](https://docs.github.com/en/copilot/concepts/agents/about-third-party-agents)：默认选择；Copilot、Claude 和 Codex 都支持分配给 agent。
- [GitLab Issues](https://about.gitlab.com/blog/how-to-use-a-work-item-created-trigger/)：由工作项触发的 Duo Agent Platform 流程。
- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：自托管，兼容 Actions。

需要核实：哪些分配给 agent 的功能还处于 preview，哪些套餐包含它们；原生 agent 是读取后续的评论，还是只读取分配时的工单内容（截至 2026-10，Copilot 只读取分配时的内容）。

### 2. 原生支持 agent 的开发 tracker

一个面向软件团队的独立 SaaS tracker，把 agent 当作一等公民的被指派人，带有 agent API 和自己的编码 agent。当产品、支持或设计人员也要安排工作、团队已经在上面工作，或想要精致的分流和规划视图时，工厂就选它。这就是 "Linear 工单" 设计。状态和工作流是一等公民，所以 "移动到 Ready" 是一个干净的触发器。agent 以人委派任务的应用用户身份出现，运行过程可以流式地写回工单。这里的原生 agent 是所有类型里最深入的，因此它也可以部分承担编排器和 runner 的职责。

- [Linear](https://linear.app/developers/agents)：最具 agent 形态的 tracker。
- [Jira](https://support.atlassian.com/jira-software-cloud/docs/collaborate-on-work-items-with-ai-agents/)：由状态触发的 agent；适合已经在用 Atlassian 的组织。
- [Shortcut](https://www.shortcut.com/help/integrations/using-ai-agents)：把 story 分配给 agent，或在评论里提及 agent。
- [YouTrack](https://www.jetbrains.com/youtrack/)：工作流即代码；可自托管。

需要核实：agent API 的状态（截至 2026-10，Linear 的还处于开发者 preview）；原生 agent 运行如何计量和计价；agent 席位的成本；agent webhook 的确认截止时间；哪个套餐解锁面向客户的表单；自托管版本的停止支持日期。

### 3. 开源开发 tracker

一个 Linear 风格的 tracker，你可以在自己的基础设施上运行，旁边还有一个云版本。当数据必须留在内部（气隙隔离、受监管），或用户想要阅读并修改 tracker 源码同时仍然付费购买时，工厂就选它。按状态、标签和自定义属性进行路由，与类型 2 大致相同；原生 agent 还更年轻。

- [Plane](https://developers.plane.so/dev-tools/agents/overview)：类似 Linear；每个应用有机器人用户；agent 在评论里回复。
- [Huly](https://github.com/hcengineering/huly-selfhost)：一体化工作空间，支持与 GitHub 双向同步；运维栈较重。
- [OpenProject](https://www.openproject.org/)：成熟的传统项目管理工具。

需要核实：agent 功能的状态（截至 2026-10，Plane 的还处于 beta）；哪个版本提供访客角色和收集表单；许可证；自托管技术栈的运维成本。

### 4. 通用工作工具

一种工作管理或文档工具，它的数据库或任务列表兼作 tracker。当它服务于已经在上面工作的非工程团队，或工单主要是内容、运营或研究而非代码时，工厂就选它。表单是它的强项：任何拿到链接的人都能提工单。路由依靠灵活的数据库属性，所以每个工厂都要发明自己的 schema。开发者上下文（diff、PR）就在 git 托管平台上一击之遥。只有 SaaS。

- [Notion](https://www.notion.com/help/custom-agents)：数据库即 tracker；agent 在数据库变化时触发。
- [Asana](https://asana.com/product/ai/ai-teammates)：AI Teammates 承接分配的任务。
- [ClickUp](https://clickup.com/brain/cloud-agents)：Cloud Agents 在任务线程里返回一个 PR。
- [Trello](https://developer.atlassian.com/cloud/trello/guides/rest-api/webhooks/)：看板和列表；webhook 加上 Butler 自动化。

需要核实：webhook 的延迟和粒度（截至 2026-10，Notion 会批量处理内容更新，到达时间晚一两分钟）；哪个套餐包含 agent。

### 5. 仓库原生 tracker

工单以文件形式存储在仓库里（JSONL、Markdown），由 agent 通过 CLI 或 MCP 服务器编辑，并像代码一样合并。当一位开发者在本地驱动 agent、希望把计划放进 git，或把它作为真实 tracker 之外某次运行的工作记忆时，工厂就选它。推送到 git 托管平台是唯一的触发器，所以编排器通过比对文件差异来找出变化。身份沿用 git 托管平台的。外部提工单要通过一个 commit 或 PR，这是所有类型里最弱的，所以一旦有其他人来提工单，工厂就会升级到 git 托管平台的 tracker。

- [Beads](https://github.com/steveyegge/beads)：JSONL 格式并带依赖跟踪，因此一次运行可以挑选下一个未被阻塞的工单。
- [Backlog.md](https://github.com/MrLesk/Backlog.md)：Markdown 任务，带看板视图和 MCP 服务器。

### 6. 自建

工厂自己的应用把工单保存在自己的数据库里，通常与编排器放在一起。这就是 "自有 tracker" 设计。当 tracker 本身*就是*产品（一个内部平台、一个面向客户的支持工厂），或没有任何现成模型合适时，工厂就选它。触发器变成函数调用；下面问题里的每一项特性都变成需要编写和维护的代码，这正是这个 skill 倾向于购买的原因。一个带 webhook 的 [Airtable](https://airtable.com/developers/web/api/webhooks-overview) base 是半成品的中间方案。

## 进一步研究

用这些问题逐一审视每个候选方案。它们决定了这个槽位：

- **触发器**：哪些工单变化（创建、打标签、状态移动、指派、评论、提及）会发出编排器能转化为一次运行的 webhook 或事件？速度多快、粒度多细？
- **路由**：一次运行可以读取哪些标签、状态或字段，来判断自己的类型（探索、实现、返工）？
- **线程**：人能否在评论里回复 agent，那条回复是否会触发下一次运行？
- **身份**：是否有 API 加上机器人身份，让各次运行以自己的身份行动、让人能区分 agent 和同事？这个机器人要不要占一个席位？
- **原生 agent**：能否把工单直接分配给 agent？哪些 agent、在哪个套餐、如何计量？它读取什么：分配时的工单，还是整个线程？
- **外部提单**：工单来源或客户如何创建工单：表单、邮件、聊天、API？哪个套餐解锁它？
- **托管**：只有 SaaS，还是可以自托管，采用什么许可证？

答案存在于一手资料中：API 和 webhook 参考文档（事件列表、载荷、投递和重试规则）、agent 或应用的开发者文档、定价页面和套餐对比表，以及更新日志或发布说明。优先看这些，而不是博客文章和对比网站。

最容易过时的先查：agent 功能及其 preview 或 beta 状态、agent 计量和额度价格、agent 和表单的套餐门槛、速率限制，以及自托管版本的收购、关停和停止支持日期。webhook 事件列表和路由模型变化较慢。

## 长期有效的坑

在依赖之前，逐条核实是否仍然成立：

- **GitHub 的 `GITHUB_TOKEN` 陷阱**：用默认的 `GITHUB_TOKEN` 所做的更改不会触发新的工作流运行。一次运行若要通过给工单打标签或评论来触发下一次运行，必须通过 GitHub App token 来操作。
- **指派时上下文**：一些原生 agent 只在被指派时读取工单，所以后续的上下文要写到 PR 上。
- **agent webhook 要求快速确认**：编排器要立刻确认，之后再启动运行。
- **通用工作工具里的批量 webhook** 到达较晚；需要及时启动运行的工厂，要么改为按属性变化触发，要么选择另一种类型。
