# Git 托管平台

> 调研于 2026-10，不保证是最新的。用它来建立整体认识，然后自己研究当前的选项：产品、价格、限制和 beta 变化很快。

## 类型

### 一体化平台

把 git 托管平台与工单 tracker、充当编排器的 CI 系统、托管 runner 打包在一起，共享同一条事件流和同一套权限模型。一个产品就填满了 git 托管平台、工单 tracker、编排器和 runner 四个槽位，它的 CI 运行页面往往还能覆盖可观测性平台。每个 PR、评审、标签和检查事件既是 webhook 也是原生触发器，所以这一类型的触发器目录最丰富。

**选择时机**：工厂规模小、代码已经在上面，或用户想要一张账单、一个登录入口。这就是 [SKILL.md](SKILL.md) 里的 "All on GitHub" 设计。这些厂商也提供自己的 agent，它们要么与用户的运行竞争，要么作为其中一员嵌入进来。

- [GitHub](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)：默认选择；Issues、Actions、Apps 以及最大的集成生态。
- [GitLab](https://about.gitlab.com/pricing/)：issue、合并请求、CI/CD 和 runner 集于一个产品，提供 SaaS 或自管理版本。

### 套件式 git 托管平台

作为更广泛套件中的一个模块出售的 git 托管平台，其工单 tracker 是姊妹产品（Jira、Azure Boards），通过链接和 webhook 连接。tracker 事件走第二条事件流，所以编排器要自己把两个事件源关联起来。

**选择时机**：组织已经在用这套套件，员工都在 Jira 或 Azure Boards 上工作。工厂就继承那个 tracker 作为面向人的界面。

- [Bitbucket Cloud](https://support.atlassian.com/bitbucket-cloud/docs/api-request-limits/)：Atlassian 的 git 托管平台，与 Jira 和 Bitbucket Pipelines 搭配。
- [Azure DevOps (Azure Repos)](https://learn.microsoft.com/en-us/azure/devops/integrate/concepts/rate-limits)：Repos、Boards、Pipelines 和 Entra 身份集于一个组织，因此它填满全部四个槽位。
- [AWS CodeCommit](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/)：一个带 IAM 身份的纯粹 git 托管平台；要搭配外部 tracker 和 CI。

### 自托管 git 托管平台

用户运行在自己基础设施上的 git 托管平台，通常与编排器和 runner 在同一个网络里。速率限制由运维方设定，所以上限就是硬件本身。它填满的每个槽位的升级、备份和可用性都由用户自己负责。

**选择时机**：代码必须留在本地或气隙隔离环境、用户希望席位成本为零，或 SaaS 的 API 预算限制了繁忙的工厂。Forgejo 和 Gitea 适合小团队，打包了 issue 和兼容 GitHub Actions 的 CI；GitLab self-managed 和 GitHub Enterprise Server 适合组织，并保留它们的 Apps 和服务账号。

- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：社区治理，轻量，带 Forgejo Actions。
- [Gitea](https://about.gitea.com/)：轻量，带 Gitea Actions；也提供托管版本。
- [GitLab self-managed](https://about.gitlab.com/install/) 和 [GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@latest)：运行在用户自己基础设施上的完整平台。

### 评审优先与去中心化的 git 托管平台

评审模型偏离分支加 PR 模式的 git 托管平台：或是按提交划分、带投票标签的补丁集，或是跨用户运行节点联邦化的仓库。大多数工厂工具都假设有 PR，所以要预期写更多胶水代码。在 Gerrit 里，一次自动检查运行用机器人账号投 `Verified` 票，人投 `Code-Review` 票。

**选择时机**：用户的团队已经用这种方式评审，或更看重联邦化而非生态。

- [Gerrit](https://www.gerritcodereview.com/)：补丁集评审，带标签投票；Android 和 Chromium 采用的模式。
- [Tangled](https://blog.tangled.org/ci/)：基于 AT Protocol 的 git 托管，支持堆叠式 PR 和自己的 CI runner。

### 原生支持 agent 的 git 托管平台

围绕 agent 作为主要作者而构建的新一代 git 托管平台：提交吞吐量大、用服务端读取代替克隆、按 agent 归属。整个类型都还处于早期（截至 2026-10），所以门禁和速率限制可能没有公开：要向厂商询问。

**选择时机**：工厂对同一个大仓库运行大量并发运行，克隆时间或 API 限制成了主要瓶颈。先在单个仓库的镜像上试点一个，保留 GitHub 作为后备。

- [Cursor Origin](https://cursor.com/origin)：来自 Graphite 团队，支持 GitHub 同步，以及带签名的 PR、评审和推送 webhook。
- [GitLab next-gen SCM](https://about.gitlab.com/blog/gitlab-next-gen-scm/)：重建的 GitLab 后端，带免克隆的 agent API。

### 供运行使用的 git 存储

无界面、API 优先的 git 仓库，可以成千上万地创建：有分支、提交和 diff，但没有 PR、评审或门禁。它们填满半个槽位，每次运行都会铸造一个短生命周期的按仓库令牌。

**选择时机**：各次运行需要廉价的临时仓库或 fork（每个工单一个 fork、agent 的工作状态），而 PR 仍然落在上面某类完整 git 托管平台上。

- [Cloudflare Artifacts](https://www.cloudflare.com/product/artifacts/)：运行在 Workers 上、兼容 git 的存储；每个任务从一个基线 fork。
- [Pierre code.storage](https://code.storage/docs)：白牌 git API，带短暂分支。

## 进一步研究

用这些问题逐一审视每个候选方案：

1. **触发器**：哪些事件（PR 创建、推送、提交评审、添加标签、检查完成）会以 webhook 形式到达编排器，投递是否有签名？
2. **身份**：一次运行能否以专用的机器人或应用身份行动？这样各次运行就可追溯，能让自动评审运行批准由另一个身份创建的 PR，也决定了运行自己的推送是否会触发下一次运行。
3. **门禁**：必需的检查、必需的批准和分支保护，在用户的套餐和仓库可见性下是否可用，机器人能否列入绕过名单？
4. **速率限制**：每个 runner 上的每次运行共享多少 API 预算，按什么单位（安装、令牌、用户、工作空间）计算，如何扩展？
5. **填满的槽位**：同一个产品覆盖了工单 tracker、编排器、runner 和可观测性平台中的哪几个？

在一手资料里找答案：REST API 和 webhook 参考文档、速率限制页面、定价和套餐对比页面、访问令牌或应用文档，以及更新日志或发布说明。

最容易过时的是：beta 和 preview 状态（整个原生 agent 类型和 git 存储类型）、速率限制数值、哪个套餐解锁门禁，以及收购、关停和重新开放后的可用性。例如截至 2026-10，AWS CodeCommit 已重新向新客户开放，而 Bitbucket Data Center 只作为与 Cloud 的混合许可证出售。

## 长期有效的坑

在设计依赖它之前，逐条核实是否仍然成立。

- **GitHub 的 `GITHUB_TOKEN` 会切断链条。** 由内置 Actions 令牌引发的事件不会启动新的工作流运行（`workflow_dispatch` 和 `repository_dispatch` 除外），所以用它的推送会静默地终止下一次运行。从第一天起就给运行分配一个 GitHub App 身份。
- **门禁常常藏在付费套餐后面。** 截至 2026-10，GitHub 私有仓库的规则集需要 Pro、Team 或 Enterprise，GitLab 的审批规则需要 Premium，强制执行的 Bitbucket 合并检查需要 Premium。
- **速率限制按身份计算，机器人类型会改变它。** 截至 2026-10，一个 GitHub App 安装每小时获得 5,000 次请求，而 `GITHUB_TOKEN` 只有 1,000 次；Bitbucket 用户令牌保持基础速率，访问令牌则可扩容；Azure DevOps 会按机器人的访问级别提高其预算。
- **套件式 tracker 意味着两条事件流。** 编排器要自己把 git 托管平台和工单 tracker 的事件关联起来。
