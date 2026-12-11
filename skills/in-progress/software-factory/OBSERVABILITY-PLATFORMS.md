# 可观测性平台

> 调研于 2026-10，不保证是最新的。用它来建立整体认识，然后自己研究当前的选项：产品、价格、限制和 beta 变化很快。

本页帮助你判断如何填满可观测性平台这个槽位，或有意决定不填。各类型的划分依据是**人需要在一次运行里看到什么**：它的日志、它的 agent trace（每次模型调用和工具调用作为一个 span），或者把那条 trace 与用户系统的其余部分关联起来。自托管与 SaaS 的区分贯穿后面三种类型。当一次运行需要根据平台看到的内容采取行动时，就把平台变成一个工单来源：由监控器提工单，再由运行去读取它。

## runner 如何接入

每种类型都通过五种接入方式之一接收数据。填这个槽位时，要把接入方式和产品一起写出来。

- **Harness OTel**：agent 框架自己导出 OpenTelemetry。Claude Code 和 Claude Agent SDK 接受 `CLAUDE_CODE_ENABLE_TELEMETRY=1` 加上 `OTEL_*` 变量，提示词和工具输出需要选择加入；Codex CLI 则在 `config.toml` 里接受一个 `[otel]` 块。（[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/observability)、[Claude Code](https://code.claude.com/docs/en/monitoring-usage)、[Codex 配置](https://developers.openai.com/codex/config-advanced)）
- **平台推送**：模型平台替你发送 trace，就像 Claude Managed Agents 发送到在 Claude Console 里设定的 OTLP 目标地址一样。（[Claude 文档](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)）
- **SDK 包装**：在 runner 的代码里调用一次，比如 LangSmith 的 `configure_claude_agent_sdk()`。
- **Hook 插件**：一个 Claude Code hook 在每次 Stop 时读取会话记录并发送出去，比如 Langfuse 的 Claude Code 插件。
- **网关**：把 runner 的模型 base URL 指向一个日志代理。runner 端零代码，但它只能看到模型调用：框架内部的工具调用仍然不可见。

OpenTelemetry 是通用的线：harness OTel 和平台推送都能落到任何 OTLP 后端。GenAI 语义约定（`invoke_agent`、`chat`、`execute_tool` 这些 span）还在演变，所以要预期 span 名称会变动。（[OTel GenAI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans)）

## 类型 1：无（runner 或编排器产品已经足够）

**它是什么**：人在 runner 或编排器本来展示的地方查看每次运行：CI 运行页面、沙箱仪表盘、保存为运行产物的 agent 会话记录。无需构建任何接入方式，自托管程度与 runner 一致，并包含在它的成本里。

**工厂何时选它**：每天运行次数少、只有一个人在看，要回答的问题是 "它失败了吗，打印了什么？" 大多数工厂从这里起步，当它们需要跨运行搜索、按运行汇总 token 或成本，或需要比 runner 更长的保留期时，就会从中成长出来。

**切入点**：[GitHub Actions 运行日志](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs)、[E2B 沙箱日志和指标](https://e2b.dev/docs)、[Daytona 沙箱遥测](https://www.daytona.io/docs/en/observability/otel-collection/)、[OpenAI Agents SDK traces](https://openai.github.io/openai-agents-python/tracing/)。沙箱产品常常通过 OTLP 转发同样的数据，这是通往类型 2 的路径。

**核实**：每个 runner 产品的保留天数；有些沙箱保留得非常少（截至 2026-10，Daytona 是 3 天）。

## 类型 2：LLM 与 agent 追踪平台

**它是什么**：围绕 agent trace 构建的后端：每次运行是一棵由模型调用和工具调用组成的树，附带 token 成本、提示词和会话，通常在其上还有评估和数据集功能。

**工厂何时选它**：人要跨很多运行追问 "agent 为什么那样做？"；一次 retro 运行或人工对比多次运行；token 开销需要按运行汇总。自托管一个开源方案可以把会话记录留在内部。

**该类型的特征**：接受 harness OTel、SDK 包装或 hook 插件，通常也接受平台推送。按量计费，而 agent 运行的 span 很密集（每次工具调用一个 span），所以要按运行而非按请求来做预算。

**切入点**：[Langfuse](https://langfuse.com/pricing) 和 [Arize Phoenix](https://phoenix.arize.com)（开源，可自托管）、[LangSmith](https://www.langchain.com/pricing-langsmith)、[Braintrust](https://www.braintrust.dev/pricing)。

**核实**：免费档的限制、计费单位（trace、span、unit 或 GB；Braintrust 在 2026-03 改为按 GB）、哪个档位解锁自托管，以及当前的归属方。

## 类型 3：通用 APM 与日志后端

**它是什么**：用户现有的可观测性技术栈（每个服务的日志、指标、分布式追踪），在上面加一个 agent 或 LLM 视图。

**工厂何时选它**：团队已经在为某个方案付费；运行需要与应用自身的 trace 关联（Agent SDK 会传播 `TRACEPARENT`，所以一次运行会嵌套在调用方的 trace 里）；或者某个监控工单来源已经在读取它。

**该类型的特征**：harness OTel 直接发往厂商的 OTLP 端点。按 GB、事件或主机计价，所以工厂的数据量对于一张现有账单来说只是零头，但对一张新账单来说却是个意外。

**切入点**：[Datadog Agent Observability](https://www.datadoghq.com/product/llm-observability/)、[Grafana Cloud](https://grafana.com/pricing/)、[Honeycomb](https://www.honeycomb.io/pricing)、[SigNoz](https://signoz.io/pricing/)（开源）。

**核实**：agent 视图是 GA 还是 preview、哪些框架有配置指南，以及免费档的数据量。

## 类型 4：带请求日志的 LLM 网关

**它是什么**：位于 runner 和模型提供方之间的代理，记录每一次请求和响应，同时提供路由、密钥、预算和缓存。

**工厂何时选它**：用户想要按运行设置支出上限，或为多个 runner 提供一个统一的密钥库，而日志功能随附其中；或者框架没有自己的导出能力。它只能看到模型调用，所以要搭配类型 2 或 3 来看工具调用。

**切入点**：[LiteLLM Proxy](https://docs.litellm.ai/docs/proxy/logging)（开源，把日志转发到 Langfuse 或 OTel）、[Portkey](https://portkey.ai/pricing)。

**核实**：SaaS 的按请求定价，以及产品是否仍在积极开发（截至 2026-10，Helicone 在一次收购后进入了维护模式）。

## 进一步研究

用决定这个槽位的问题逐一审视每个候选方案：

1. **runner 或编排器是否已经足够？** 把人需要的（跨运行搜索、按运行成本、保留期）与运行页面或沙箱仪表盘提供的做对比。如果答案是 "是"，那就是有意选择 "无"。
2. **agent 框架如何导出 trace？** 找出框架支持五种接入方式中的哪一种，再看产品接受哪一种。确认工具调用是否以 span 形式到达，以及提示词和工具输出是否需要选择加入。
3. **能否自托管？** 许可证、哪个档位允许，以及它运行在什么之上。当会话记录必须留在内部时，这是决定性因素。
4. **成本形态如何？** 计费单位、免费档，以及按每次工具调用一个 span、乘以每天运行次数估算出的单次运行成本。
5. **保留多久？** 每个档位保留的天数，对照运行出错时人要回溯多远。

**答案在哪里**：厂商的定价页面（单位、档位、保留期）；厂商针对特定框架的集成文档；框架自身的监控文档（它导出什么、哪些标志处于 beta）；OpenTelemetry GenAI 语义约定；产品仓库里的许可证和发布活跃度；厂商的更新日志或博客里的归属变更。

**最容易过时的**：免费档限制和价格；beta 和 preview 标志（Claude Code trace 导出、Console 平台推送、厂商的 agent 视图）；归属和维护状态；计费单位；保留天数；GenAI span 名称。
