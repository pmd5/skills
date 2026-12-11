# In Progress（进行中）

Beta 版。这些 skill 是故意公开的：试试它们，告诉我哪里出问题。在晋升到稳定 bucket 之前，它们不进入插件和顶层 README，没有文档页，而且可能毫无预警地改变或消失。

插件不会给你这些。直接安装其中一个：

```bash
npx skills@latest add mattpocock/skills --skill=<name>
```

- **[loop-me](./loop-me/SKILL.md)**：在多个会话中拷问自己，形成可落地的工作流 spec，把当前目录当作有状态的工作区。用户调用。
- **[writing-beats](./writing-beats/SKILL.md)**：把一篇文章塑造成一段段 “节拍” 组成的旅程，采用自选冒险式风格。选一个起始节拍，只写那个节拍，然后转向下一个，直到文章自然收尾。
- **[writing-fragments](./writing-fragments/SKILL.md)**：拷问式访谈，从你身上挖掘出片段（各种不同质的写作碎块），并把它们追加到一份单独的文档中，作为未来文章的 raw material。
- **[writing-shape](./writing-shape/SKILL.md)**：拿一份装着 raw material 的 markdown 文件，逐段把它塑造成一篇文章，并在每一步论证格式选择。
- **[claude-handoff](./claude-handoff/SKILL.md)**：把当前对话交接给一个全新的后台 agent，让它立即接手工作，通过 `claude --bg` 用一份交接摘要作为起点。用户调用。
- **[setup-ts-deep-modules](./setup-ts-deep-modules/SKILL.md)**：把 dependency-cruiser 接入一个 TypeScript 仓库，让每个包都成为深模块：实现隐藏在子文件夹中，只能通过入口文件触达，测试通过这些入口来检验它。用户调用。
- **[software-factory](./software-factory/SKILL.md)**：设计软件工厂的共享语言：它运行的任务以及它接入的服务。在一次拷问式访谈中一并调用它。用户调用。
- **[chief-of-staff](./chief-of-staff/SKILL.md)**：把工作委派给全新的子 agent，并把学到的东西记入一份带日期的 wiki，这样下一次会话就能接上线索。用户调用。
- **[perfect-docs](./perfect-docs/SKILL.md)**：一个库文档站点的目标状态：快速上手、Learn、Guides 和 Reference，每条事实只有一个归属，概念按学习图的顺序排列，每个代码示例都对照源码检查，每个导出都覆盖到，严格的交叉链接和重定向。
