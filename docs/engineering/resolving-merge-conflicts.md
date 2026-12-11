> **已归档。** 本 skill 在 v1.3.0 中从插件移除，不再维护。没有替代品：agent 无需专门 skill 就能处理合并或 rebase 冲突。此页面保留以供参考。

## 它做什么

`resolving-merge-conflicts` 逐个 hunk 处理进行中的 git 合并或 rebase，然后运行项目自带的检查，最后用一次 commit 完成整个操作。

它拒绝把冲突当成文本问题。在动任何一个 hunk 之前，它先把冲突双方各自追溯到其**[一手资料](https://www.aihero.dev/ai-coding-dictionary/primary-source)**（commit message、PR、原始 issue），这样它是在两种意图之间做选择，而不是在两块文本之间做选择，并且在两者兼容的地方保留双方。不兼容时，它选择符合本次合并既定目标的一方，并说明取舍。它不会发明新行为来掩盖冲突，也从不使用 `--abort`。它总是把合并推进到完成的 commit。

## 何时使用

输入 `/resolving-merge-conflicts`，或者当任务匹配时，[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 会自动使用它。

当 git 已经因无法自行解决的冲突而停下时，就使用它。它的职责范围仅限于你眼前的冲突，不包括冲突前后的任何事情：

| 你的情况 | skill |
| --- | --- |
| 合并或 rebase 进行中，工作区里有冲突标记 | 本 skill |
| 合并已完成，现在有你看不出原因的异常行为 | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |
| 正在规划如何拆分工作以减少分支相撞 | 都不是：见下方的并行工作问题 |

## 一手资料优先于 `ours` 和 `theirs`

这个 skill 的存在，是为了避免靠标志来解冲突：用 `--ours`、`--theirs`，或者手工删掉看上去没那么重要的那块，好让标记消失、构建通过。这样的解法在语法上可能完美，却仍然悄悄丢掉了某个人有意做的修改。

你无法保留一份你没有读过的意图。所以工作从历史记录（commit、PR、[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)）开始，然后才转向 diff。检查这一步也是出于同样的原因。这个 skill 会找到仓库自带的[自动检查](https://www.aihero.dev/ai-coding-dictionary/automated-check)并在提交前运行，因为在 git 里，合并最容易产出那种同时满足两个分支、却通不过任何一方测试的代码。

## 常见问题

**Claude Code 本身已经能很好地解决冲突了。为什么还需要一个 skill？**

多出来的价值在于 "找到一手资料" 和 "运行反馈循环" 这两步，否则你得每次手动提示。一个没被提示的 agent 通常会仅凭 diff 就给出一个看似合理的解法，然后停在那里。这个 skill 的价值就是它不允许 agent 跳过的两步：读懂双方为何存在，以及事后运行检查。相对于一个优秀的[模型](https://www.aihero.dev/ai-coding-dictionary/model)，这是很小的增益，而这是有意为之。至少有一位读者预测，随着模型进步，这会成为一个变成空操作的完整 skill。

**我该不该让并行 agent 不碰同一批文件，从一开始就避免冲突？**

大多不必。在并行任务之间划分文件区块，付出的代价比省下的多，因为 agent 处理合并冲突已经足够好，取舍没有看上去那么严苛。唯一值得保留的纪律是先做大规模重构。在十个分支已经从一次大改名处分叉之后，那次改名才落地，这种情形始终代价高昂。

来自并行 worktree 用户报告的一个提醒：当同级[会话](https://www.aihero.dev/ai-coding-dictionary/session)各自在自己的工作树里做一个工单时，合并回来最好由写下改动的那个会话来完成，因为它已经知道意图。如果让一个 agent 在最后解决所有人的冲突，它就丢了[上下文](https://www.aihero.dev/ai-coding-dictionary/context)，而这个 skill 的第 2 步不得不把上下文重建一遍。

**为什么绝不使用 `--abort`？**

中止会丢弃已有的解决成果，让你下次尝试时又回到同一个原封不动的冲突。这个 skill 是为合并注定要发生的情形写的。如果你已经决定不该合并，那是调用之前就该做的决定，而不是循环内部的一个分支。

## 见效的标志

- agent 在解决时会引用 commit message、PR 或 issue 给你看，而不只是 diff 的 hunk。
- 每个 hunk 最终要么保留了双方的行为，要么附带一条明确的说明，写清丢弃了什么以及为什么。
- 结果里没有出现任何一方分支上都不存在的内容。
- agent 找到了 typecheck、测试和格式化工具，并在 commit *之前*就把它们跑绿了，而不是等你发现东西坏了之后。
- 你最终得到一棵干净的工作树，操作已完成，包括多 commit rebase 中剩下的每一个 commit。

## 它在流程中的位置

这是一个随时可用的独立 skill，不依赖任何其他 skill：它从 git 卡住时开始，到工作树干净并完成提交时结束。它唯一真正的邻居是 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)，后者接手的正是这样一个节点：合并干净地完成了，但合并后的代码行为异常。那是诊断问题，不是冲突问题。它处于从想法到交付的主流程之外，所以 [ask-matt](https://aihero.dev/skills-ask-matt) 是查看它前后该跑什么的总览图。
