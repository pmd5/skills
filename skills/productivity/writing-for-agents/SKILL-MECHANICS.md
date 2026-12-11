# Skill 机制

[`writing-for-agents`](SKILL.md) 中专属于 skill 的分支：当文档是一个 skill 时，什么会改变（frontmatter、调用选择，以及路由 skill）。关于怎么写的其他一切都以 `SKILL.md` 中的通用参考为准。

## 调用

两个选择，在两种负载之间权衡：

- **模型调用（model-invoked）**的 skill 保留一个 `description`，这样 agent 能自主触发它，其他 skill 也能触达它。你仍然可以输入它的名字：模型调用总是_包含_用户触达；一个 description 只会增加 agent 的发现能力，绝不会移除人的。description 是这个 skill 的顶级上下文指针，被迫一直保持加载：用永久的上下文负载换取可发现性。一个内容全是参考的模型调用 skill，同时也是共享参考的一个归属：另一个 skill 可以调用它，所以多个 skill 都需要的参考就住在一个地方。机制：省略 `disable-model-invocation`，写一个面向模型的、承载触发分支的 description（`SKILL.md` 中的指针写作规则完全适用）。
- **用户调用（user-invoked）**的 skill 把 description 从 agent 的触达中剥离：只有人输入它的名字才能调用它，其他 skill 都不能。零上下文负载，但花掉认知负载：你是那个必须记住它存在的索引。机制：设置 `disable-model-invocation: true`；`description` 变成面向人的：一行摘要，剥离触发列表。

只有在 agent 必须自己触达这个 skill、或另一个 skill 必须触达它时，才选模型调用。如果它永远只靠手动触发，就做成用户调用的，不付上下文负载。

两个用户调用的 skill 都需要的共享参考，不能住在其中任何一个里：没有 description，谁都无法触发对方。把它推到 skill 系统之外的一个普通文件：任何 skill 都能指向的外部参考。

## 按调用拆分

拆分的调用维度（序列维度见 `SKILL.md`）：当你有一个独特的前导词、应该由它自己触发（一个你确实在提示中使用的触发词），或另一个 skill 必须触达它时，就拆出一个模型调用的 skill。你要为新的一直加载的 description 付出上下文负载，所以那份独立触达必须值这个代价。

## 路由 skill

当用户调用的 skill 多到超出你能记住的程度时，那堆积的认知负载可以用一个**路由 skill** 来治：一个用户调用的 skill，命名出其他 skill 以及何时该用每一个，这样人要记住的从一个 skill 变成多个。它只能提示，绝不能触发它们：用户调用的 skill 没有 description，所以除了人之外没有东西能触达它们。
