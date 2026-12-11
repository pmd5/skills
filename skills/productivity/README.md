# Productivity（生产力）

通用的工作流工具，不针对特定代码。

## 用户调用

只有你输入它们时才可触达（Claude Code：`disable-model-invocation: true`；Codex：`agents/openai.yaml` 中的 `policy.allow_implicit_invocation: false`）。

- **[grill-me](./grill-me/SKILL.md)**：对一个计划或设计进行不留情面的访谈，直到设计树的每个分支都被解决。
- **[handoff](./handoff/SKILL.md)**：把当前对话压缩成一份交接文档，让另一个 agent 能接手工作。
- **[teach](./teach/SKILL.md)**：在多个会话中教用户一项新技能或概念，把当前目录当作有状态的教学工作区。
- **[to-questionnaire](./to-questionnaire/SKILL.md)**：把你无法独自回答的决策变成一份给唯一能回答者的 Markdown 问卷（异步填写，或在会议上一起完成）。
- **[wait-what](./wait-what/SKILL.md)**：当一条信息没被理解时立刻触发。agent 用你缺失的上下文、用大白话、用你 `GLOSSARY.md` 里的词汇重新表述它。

## 模型调用

模型或用户都可触达（带有丰富的触发措辞，方便模型调用它们）。

- **[grilling](./grilling/SKILL.md)**：对一个计划、决策或想法进行不留情面的访谈，直到设计树的每个分支都被解决。
- **[writing-for-agents](./writing-for-agents/SKILL.md)**：为 agent 写文档：skill、AGENTS.md/CLAUDE.md，以及 agent 通过指针触达的任何文档。
