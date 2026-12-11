# Runner

> 调研于 2026-10，不保证是最新的。用它来建立整体认识，然后自己研究当前的选项：产品、价格、限制和 beta 变化很快。

runner 是**一次性的**：每次运行都从一台全新的机器开始，结束后不留任何痕迹。有五种类型填满这个槽位。它们的差别主要在于谁拥有 agent 循环、谁拥有机器：

| 类型 | agent 循环 | 机器 | 还填满 |
| --- | --- | --- | --- |
| CI runner | 你的，在 CI 作业里 | CI 厂商的，或你的 | 编排器、可观测性平台 |
| MicroVM API | 你的，在编排器里或 runner 上 | 提供方的 | 无 |
| 捆绑式 agent 平台 | 厂商的 | 厂商的 | 部分编排器、可观测性平台 |
| 自带 worker | 厂商的 | 你的 | 部分编排器、可观测性平台 |
| 自有 VPS 或容器 | 你的 | 你的 | 无 |

runner 的选择按运行而定：评审运行用便宜的 CI runner、实现者运行用 microVM，这是一种常见设计。

## CI runner

每个 CI 作业分配一台全新的 VM 或 pod，由 git 托管平台自己的工作流引擎启动；agent CLI 是作业中的一个步骤。编排器通过工作流触发器（issue、PR、定时、手动派发）启动一次运行，并发组防止两次运行处理同一个工单。托管 runner 天生就是一次性的；自托管 runner 则通过短暂模式实现，每个作业一个 pod，结束后删除。按分钟计费。

**选择时机**：git 托管平台是 GitHub 或 GitLab，且每个触发器都是 git 托管平台事件或时钟：工作流文件就是编排器，运行页面就是可观测性平台，因此一个产品填满三个槽位。

切入点：

- [GitHub Actions](https://docs.github.com/en/actions/reference/limits)：全 GitHub 工厂的默认选择；[定价](https://docs.github.com/en/billing/reference/actions-runner-pricing)。
- [Claude Code GitHub Action](https://code.claude.com/docs/en/github-actions)：把 Claude Code 作为一个工作流步骤。
- [GitLab 托管 runner](https://docs.gitlab.com/ci/runners/hosted_runners/linux/)：每个作业一台短暂 VM。
- [Actions Runner Controller](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller)：自托管，在用户的 Kubernetes 上每个作业一个短暂 pod。

## MicroVM API

一次 SDK 调用大约一秒就创建出一个隔离的 microVM（厂商称之为 "沙箱"）；编排器把命令执行到里面，或在其中启动一个 agent CLI。按 vCPU 和内存的秒数计费。编排器为每次运行创建一个，结束时销毁，并设置一个超时作为兜底。提供方还出售持久化能力（暂停/恢复、快照、磁盘）；工厂把它当作缓存使用，而把运行之间的记忆保存在工单 tracker、git 托管平台和编排器里。

**选择时机**：工厂有自己的编排器（一台服务器、一个队列），想要很多短生命周期、并行的运行，而无需管理机器。比较维度包括最大运行时长、并发上限，以及等待模型的时间是否计费：截至 2026-10，Vercel 只对活跃 CPU 计费，所以在那里等待模型的时间几乎免费。

切入点：[E2B](https://e2b.dev/pricing)、[Daytona](https://www.daytona.io/pricing)、[Modal Sandboxes](https://modal.com/docs/guide/sandboxes)、[Vercel Sandbox](https://vercel.com/docs/vercel-sandbox/pricing)。

## 捆绑式 agent 平台

一个自带 runner 的托管编码 agent：厂商为每次运行提供一台全新 VM 或容器，在其中运行自己的 agent 循环，并推送一个分支或 PR。只有分支会留存下来。运行由 git 托管平台或工单 tracker 里的 @提及或指派、一条聊天消息、一个定时任务或一次 HTTP 调用启动，因此该平台承担了编排器的大部分职责；它的会话记录视图则填满可观测性平台。成本打包进席位或订阅里，或按运行收费。

**选择时机**：用户想要最少的活动部件，并且满意那个厂商的 agent。要确认它的触发器覆盖了用户使用的工单 tracker。

切入点：

- [Claude Code cloud](https://code.claude.com/docs/en/claude-code-on-the-web)，配合 [scheduled tasks](https://code.claude.com/docs/en/routines) 实现 cron、API 和 GitHub 事件触发器。
- [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)：API 优先；针对一个环境创建运行并流式输出事件。
- [Codex cloud](https://developers.openai.com/codex/cloud)：每个任务一个容器。
- [Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)：把一个 issue 指派给 Copilot；它的 runner 是一个 GitHub Actions runner。

## 自带 worker

捆绑式平台保留自己的 agent 循环和运行队列，但工具调用在用户托管的 worker 上执行。worker 主动向厂商轮询，认领一个运行，执行它，然后退出：形态与自托管 CI runner 相同。一次性由用户负责：把 worker 跑在 Kubernetes 或 microVM API 上，让每次运行都拿到一块全新的磁盘。成本是厂商的席位或使用费，加上用户自己的机器。

**选择时机**：用户想要捆绑式 agent，但运行必须访问私有网络、把数据留在自己的机器上，或使用定制硬件。

切入点：[Claude Code 自托管环境](https://code.claude.com/docs/en/self-hosted-environments)、[Cursor 自托管池](https://cursor.com/docs/cloud-agent/self-hosted-pool)、[ARC 上的 Copilot coding agent](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment)。

## 自有 VPS 或容器

用户租用或自有的机器，每次运行分配一个新容器（或机器）：机器可能存在数月，容器只存在一次运行。最大运行时长就是编排器设定的任何截止时间。一次性来自 `docker run --rm`、带 `ttlSecondsAfterFinished: 0` 的 Kubernetes Job，或结束后销毁的机器；每个缓存都放在下一次运行视为可选的路径上。成本是固定月费，或运行期间按秒计费。

**选择时机**：运行时间长、稳定或负载重、每小时成本占主导，或已经有一台服务器承载着编排器。

切入点：[Fly Machines](https://docs.fly.io/machines/overview)（[定价](https://docs.fly.io/about/pricing)）、[Hetzner Cloud](https://www.hetzner.com/cloud/) 加 Docker、[Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)。

## 进一步研究

### 决定这个槽位的问题

拿工厂的实际运行来逐一审视每个候选方案：

1. **编排器如何启动一次运行？** 通过工作流触发器、SDK 调用、@提及、HTTP 调用，或由 worker 认领的厂商队列。这是否契合设计里已经指定的编排器？
2. **最大运行时长和并发上限是多少？** 找出每个套餐档位的默认超时和上限，以及到达上限时会发生什么。把它们与设计中最长的运行和最繁忙的突发对照。
3. **成本形态如何？** 按分钟、按 vCPU 和内存的秒数、只算活跃 CPU、按运行、按席位，或固定月费。等待模型的时间是否计费？模型 token 是包含在价格里还是另算？
4. **一次性如何实现？** 默认全新、一个短暂标志，或由编排器自己销毁。有哪些持久化功能，设计能否把它们仅用作缓存？
5. **一次运行能访问什么？** 私有网络访问、出站防火墙或白名单、机密如何送达 runner，以及还有谁能读取它们。
6. **它还填满哪些槽位？** 把它读取的触发器算作编排器覆盖，把它的运行页面或会话记录算作可观测性平台覆盖。

### 答案在哪里

- 厂商的**限制或配额页面**和**定价页面**，优先于产品首页。
- 创建调用的 **SDK 或 API 参考文档**：它的超时、生命周期和网络参数。
- 关于防火墙、白名单和机密处理的**安全或网络文档**。
- 关于 beta、preview 和 GA 状态，以及套餐门槛（Team、Enterprise）的**更新日志或发布说明**。
- 对于 CI runner，看 git 托管平台的**计费文档**。

### 最容易过时的

- **价格和免费额度。** 截至 2026-10，GitHub 曾宣布对自托管 runner 按分钟收费，随后又推迟了。
- **beta、preview 和抢先体验状态**，以及哪个套餐解锁某项功能。截至 2026-10，Claude Managed Agents 和 Claude Code 自托管环境都处于 beta。
- 每个档位的**默认超时和最大运行时长**。
- 捆绑式平台上的**触发器集成**：哪些工单 tracker 和聊天工具能启动一次运行。
- **启动时间**，这是厂商的说法；如果重要就自己测量。

上面的类型特征（谁拥有循环、谁拥有机器、填满哪些槽位）变化缓慢；相比这里的任何数字，更应信任它们。
