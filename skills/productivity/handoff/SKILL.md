---
name: handoff
description: 把当前对话压缩成一份交接文档，供另一个 agent 接手。
argument-hint: "下一个会话将用来做什么？"
disable-model-invocation: true
---

写一份交接文档，总结当前对话，让一个全新的 agent 能继续这项工作。保存到用户操作系统的临时目录（`$TMPDIR`，否则 `/tmp`；Windows 上是 `%TEMP%`），而不是当前工作区。

文档开头写上你写它的日期和时间，并告诉下一个 agent：每条断言在当时都是真的，但可能已经变化：在据此行动之前，先检查任何状态（分支、PR、issue）。

在文档中包含一个 “suggested skills” 一节，点名下一个 agent 应该为哪些 skill 调用 Skill 工具。

不要重复已捕获在其他制品中的内容（spec、计划、ADR、issue、commit、diff）。改用路径或 URL 引用它们。

对任何敏感信息做脱敏，例如 API key、密码或个人身份信息。

如果用户传入了参数，就把它们当作对下一个会话将聚焦于什么的描述，并据此调整文档。
