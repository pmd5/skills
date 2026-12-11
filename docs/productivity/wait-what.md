## 它做什么

当你没听懂一条消息时，输入 `wait-what`。[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 随后重新阐述它刚说过的话。它补上你缺失的上下文，用平实的语言书写，并使用你项目 `GLOSSARY.md` 中的词汇。

这个 skill 只有三行。这是设计，不是未完成的草稿。针对冗长的 skill 之所以常常失败，是因为它们越写越长。一个四百行的简洁 skill 仍然会让[模型](https://www.aihero.dev/ai-coding-dictionary/model)啰嗦，因为模型模仿的是 skill 的长度，而不是它的要求。这个 skill 只有一个精确的前导词，别无其他。

## 何时使用

你通过输入 `/wait-what` 来调用它。agent 不会自己主动使用它，也不应该。只有你知道自己什么时候跟丢了。

一旦发现自己开始略读，就用它。例如 agent 开始使用它自造的行话，把五个缩写塞进一句话，或者解释一个你从来没见过的决策前提。它修复的是你当下所在的这段对话。若想让行话根本不出现，用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，它会事先建立共同语言。

## 名字就是机制

前导词是 **wait**。"要简洁" 是一条关于 agent 输出的指令，模型遵守它的方式是删字，结果让你更跟丢。**wait** 说的是*你*的状态。它表示你在这里听不懂了。听到 "简短些" 的 agent 会写出删减过的碎片。听到 "等等，你把我绕晕了" 的 agent 则会退回去解释。

这点差别就是整个 skill。所有流行的简洁化方案命名的都是*输出*：`/tldr`、`/no-fluff`、`/talk-normal`。模型会过度纠偏，写出更短却更不清楚的碎片。命名*听者*则同时要到两样东西：更少的字，**以及**你缺失的上下文。

这个 skill 说的是重新阐述**那件事**，而不是 "上一条消息"。让你跟丢的通常不止一段，所以由 agent 决定往回追溯多远。

## 它接入你已有的语言

正文复用你全局 `CLAUDE.md` 和项目 `GLOSSARY.md` 中已经存在的前导词。ASD-STE100 Simplified Technical English 设定语域，通用语言提供名词。这个 skill、`CLAUDE.md` 和 `GLOSSARY.md` 使用相同的 [token](https://www.aihero.dev/ai-coding-dictionary/token)，因此调用它不是一条新指令，而是提醒 agent 履行一个它已经同意的要求。

如果你没有 `GLOSSARY.md`（也没有针对当前上下文指向某个术语表的 `GLOSSARY-MAP.md`），这个 skill 仍然有效。你只是少了领域词汇那一半。

## 见效的标志

- 重新阐述后的内容**更短也更清楚**，而不是更短更生硬。
- 它补上你缺失的前提，而不只是删字。
- 项目中的名词取代了自造的词，`GLOSSARY.md` 里的术语回来了。
- 你可以连续用它两次，它不会退化成干巴巴的简短。

## 它在流程中的位置

你可以在任何时刻、任何对话中、任何 skill 内部使用 `wait-what`。它事后修复一条消息。真正的解法是事先约定一套共同语言，那就是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)：一场 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 会话，过程中运行 [domain-modeling](https://aihero.dev/skills-domain-modeling)，把双方使用的词记录进 `GLOSSARY.md`。如果你不确定当下该用哪个 skill，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
