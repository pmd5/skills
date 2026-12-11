---
name: claude-handoff
description: 把当前对话交接给一个全新的、立即接手工作的后台 agent。
argument-hint: "下一个会话将用来做什么？"
disable-model-invocation: true
---

写一份当前对话的交接摘要，让一个全新的 agent 能继续这项工作。把它保存到用户操作系统的临时目录，然后启动一个后台 agent，以它作为提示词播种： `claude --bg --name "<descriptive name>" -- "$(cat <summary file>)"`。传文件能让 shell 不去执行摘要里的反引号或展开 `$`。它在当前工作目录启动并立即返回；用户用 `claude agents` 管理它。

始终传 `-n`/`--name` 加一个描述性的名字（例如 `--name "Fix login bug"`）；它设置显示在任务列表、会话选择器和终端标题里的名字。

在摘要中包含一个 “suggested skills” 一节，点名下一个 agent 应该为哪些 skill 调用 Skill 工具。

不要重复已捕获在其他制品中的内容（spec、计划、ADR、issue、commit、diff）。改用路径或 URL 引用它们。

对任何敏感信息做脱敏，例如 API key、密码或个人身份信息，因为摘要会变成 agent 的提示词。

如果用户传入了参数，就把它们当作对下一个会话将聚焦于什么的描述，并据此调整摘要。
