---
name: software-factory
description: "设计软件工厂的共享语言：它运行的任务以及它接入的服务。"
disable-model-invocation: true
---

一个**软件工厂**是一个 agent 系统，把工单、PR 和日程变成合并的代码，部署在用户选择的远程基础设施上。这个 skill 是设计这样一个系统的语言。在讨论或白板画一个工厂时，使用这些术语，而且只用这些；当用户想用一个 _Avoid_ 下的词时，说出规范术语。

## 任务与运行

**Task（任务）**：
工厂执行的一种工作，定义一次、运行多次：评审、探索、实现、棘轮。一个任务可以作用于一张工单、一个 PR，或整个代码库。
_Avoid_：job、workflow、action，作为任务的名称。CI 厂商的 workflow 文件及其 jobs 是任务被接线的地方，不是任务本身。

**Trigger（触发器）**：
启动一次运行的事件：工单 tracker 或 git host 中的变化、编排器里的一个时钟，或另一场运行。

**Run（运行）**：
一个任务在一个 runner 上的一次执行，从它的触发器到结束，当作一个黑盒看待。一场运行会触发更多运行，要么直接地，通过编排器里的逻辑，要么通过改变工单 tracker 或 git host。一场运行绝不等待人：它结束，人后来对工单 tracker 或 git host 的改动触发一场新的运行。
_Avoid_：session

**Runner**：
一场运行在其上执行的一次性机器。运行结束后它上面的任何东西都不会留存，即使机器本身是长寿命的：一场运行对先前运行唯一的记忆，是工单 tracker、git host 和编排器。
_Avoid_：server、host、box、compute、sandbox

## 服务

**Ticket tracker（工单 tracker）**：
工单住在哪里，也是工厂的人机界面：人通过提交工单来安排工作，在评论里与 agent 交谈，他们对工单的改动会触发运行。
_Avoid_：issue tracker、ticket manager、project board

**Ticket source（工单来源）**：
工厂之外、在工单 tracker 中创建工单的任何东西：一个反馈按钮、一个监控器、一个错误追踪器、一个收件箱。
_Avoid_：data source、trigger source、intake

**Git host**：
分支、PR 和评审住在哪里。
_Avoid_：code host、forge、repo

**Orchestrator（编排器）**：
接收触发器、在 runner 上启动运行，并记录哪些运行处于排队、进行中或已完成的组件。
_Avoid_：dispatcher、scheduler、control plane

**Observability platform（可观测性平台）**：
runner 把日志、trace 和状态发到那里，让人能看到每场运行内部发生了什么。可选：占据 runner 或编排器槽位的产品通常自己就显示得足够多。一场运行绝不会基于它做决定，直到某样东西把它写进工单 tracker 或 git host。
_Avoid_：observability、logs、monitoring、dashboard

## 设计工厂

一份设计有两半：**服务**，每个是一个由某个产品占据的槽位；以及**任务**，它们的运行把工作推过这些服务。

从用户的问题出发，而不是从工厂出发：未 triage 的工单、等待自动评审的 PR、一个要迁移过去的更严格的自动检查、没人读的 bug。当用户点名一个问题、或不知道要构建什么时，读 [EXAMPLE-TASKS.md](EXAMPLE-TASKS.md) 了解解决常见问题的任务。

### 慢慢启动

每个触发器都是加速器。没有刹车的加速器，就是一门制造垃圾的大炮。有三种刹车：

- **自动检查**：确定性的关卡（类型、lint、测试），每场运行都必须通过。
- **自动评审**：一场单独的运行，冷启动地读 diff，对照代码库的标准和工单（如果有工单）。
- **人工评审**：人在 PR 合并前读它；它抓到的东西变成新的自动检查和更锐利的自动评审。

一次只加一个自动触发器，一开始节流（十分之一的 bug 报告、一天一次的时钟），并且每个 PR 都有人工评审。当刹车赢得信任后再开大节流，并把每一串运行的循环在交给人类之前限制在几次尝试内。

### 填满每个槽位

每项服务是一个槽位。一个产品可以占据几个槽位，一台服务器可以承载几项服务。三种设计，并排：

| 服务 | 全在 GitHub | Linear 工单 | 自有 tracker |
| ---------------------- | ------------------------------- | ------------------------------ | ------------------------ |
| 工单 tracker | GitHub Issues | Linear | 自己的应用 |
| 工单来源 | 反馈按钮 | 反馈按钮、监控器 | 反馈按钮、监控器 |
| Git host | GitHub | GitHub | GitHub |
| 编排器 | GitHub Actions | 自己的服务器 + 数据库 | 自己的应用 |
| Runner | Actions runner | Actions、E2B、Daytona 或一台 VPS | 自己的应用，或沙箱 |
| 可观测性平台 | 无：Actions 的运行页面就够 | 一个 LLM tracing 平台 | 自己的应用 |

当用户正在为某个槽位选产品时，先读那个槽位的调研以获得方向，然后自己研究当前的选项；每份调研按类型给选项分组，并列出决定该槽位的问题：

- [TICKET-TRACKERS.md](TICKET-TRACKERS.md)
- [GIT-HOSTS.md](GIT-HOSTS.md)
- [RUNNERS.md](RUNNERS.md)
- [OBSERVABILITY-PLATFORMS.md](OBSERVABILITY-PLATFORMS.md)

买服务，建任务：任务承载用户的设计，服务是通用的。优先选现成的工单 tracker：它健壮、人们已经熟悉，而且容易让外部用户进来。

### 追问每个任务

对每个任务，回答：

1. 什么触发它？
2. 它做什么，以及它读写哪些服务？
3. 它接下来触发什么？
4. 人在哪里重新介入？
5. 什么阻止两场运行做同一件事？

对每个工单来源，回答：什么阻止它两次提交同一张工单？

当每个槽位都点名了一个产品（或者，对可观测性平台，点名了一个刻意的 “无”），并且每个任务和工单来源对每个问题都有答案时，设计就完成了。
