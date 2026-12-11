# 范围

本仓库是我每天使用的 skill 集合。它是精心筛选的：欢迎各种点子，每一个都依据下面的标准评判。Issue 用于跟踪对 skill 的改动。问题和讨论请到 [GitHub Discussions](https://github.com/mattpocock/skills/discussions)。

## 标准

一个点子或反馈 issue 只有同时满足**两部分**才保持开放：

1. **观察到的失败。** 它描述真实会话中出问题的某件事：你运行了什么、skill 做了什么、你期待什么。一个假设性的改进（“要是能……就好了”）不满足这一部分。
2. **符合理念。** 它不匹配 [`.out-of-scope/`](./.out-of-scope/) 中的任何内容或过去的拒绝，也不是一个配置选项、针对某个 harness 的分支，或为迎合某个人工作流而做的调整。那些属于你自己的 `CLAUDE.md` / `AGENTS.md`，或属于一个 fork（skills.sh 给你一份可编辑的副本）。

规模无关紧要：一个词的修复和一次重写面对同样的标准。表情回应和 +1 评论不计入其中。

## 按 bucket

- **`engineering/`、`productivity/`、`in-progress/`**：适用上面的标准。
- **`misc/`**：已冻结且不再维护。所有 issue 都关闭。见 [`frozen-misc-skills.md`](./.out-of-scope/frozen-misc-skills.md)。
- **新 skill**：提案和贡献已关闭。如果某个行为可以由现有 skill 组合而成，它就不会获得一个新 skill。见 [`new-skills.md`](./.out-of-scope/new-skills.md)。

## 已决事项

[`.out-of-scope/`](./.out-of-scope/) 中的每个文件都记录了一个被拒绝的概念及原因。发 issue 前先读它们：

- [`frozen-misc-skills.md`](./.out-of-scope/frozen-misc-skills.md)
- [`harness-name-collisions.md`](./.out-of-scope/harness-name-collisions.md)
- [`mainstream-issue-trackers-only.md`](./.out-of-scope/mainstream-issue-trackers-only.md)
- [`native-question-tool.md`](./.out-of-scope/native-question-tool.md)
- [`new-skills.md`](./.out-of-scope/new-skills.md)
- [`question-limits.md`](./.out-of-scope/question-limits.md)
- [`setup-skill-verify-mode.md`](./.out-of-scope/setup-skill-verify-mode.md)
- [`subagent-recursion.md`](./.out-of-scope/subagent-recursion.md)

## 不清楚的 issue

一个无法依据标准判定的 issue 会得到一轮提问和 `needs-info` 标签。如果报告者 14 天内没有回复，它会被关闭。拒绝则以 “not planned” 关闭。
