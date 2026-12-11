# 贡献指南

每个 issue 都依据 [`SCOPE.md`](./SCOPE.md) 中的标准判定。先读它。

## 每类请求该去哪里

| 你有 | 去这里 |
| --- | --- |
| 某个 skill 里的 bug | [Bug issue](https://github.com/mattpocock/skills/issues/new?template=bug.yml) |
| 对现有 skill 的改动 | [Idea or feedback issue](https://github.com/mattpocock/skills/issues/new?template=idea.yml) |
| 一个问题，或“我该怎么……？” | [Discussions: Q&A](https://github.com/mattpocock/skills/discussions/categories/q-a) |
| 新 skill 的点子，或想捐一个 skill | [Discussions: Ideas](https://github.com/mattpocock/skills/discussions/categories/ideas) |
| 想要支持另一个 harness 或 issue tracker | [Discussions: Ideas](https://github.com/mattpocock/skills/discussions/categories/ideas)，在你读过 [`.out-of-scope/`](./.out-of-scope) 之后 |

Pull request 只对协作者开放，所以请在 issue 中描述修复方案。

## 用 AI 写的 issue

欢迎 agent 提供帮助，但由你来发 issue，所以责任在你：

- **一个 issue 只讲一个问题。** 一次会话中的多个发现应拆成多个 issue，或一个都不发。
- **简短。** 如果一屏放不下，就删减。
- **先给复现。** 展示问题的步骤放在任何分析之前。
- **不要粘贴 spec。** 不要贴完整提案、计划或改写过的 `SKILL.md` 文件。描述问题；修复方案由我们来设计。
- **不要发你项目的 issue。** 如果你的 agent 把你自己的项目的 spec 或工单发到这里，那是找错了仓库。在你的项目里运行 `/setup-matt-pocock-skills`。
