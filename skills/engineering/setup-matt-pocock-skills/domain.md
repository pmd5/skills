# 领域文档

工程类 skill 在探索代码库时，应如何使用本仓库的领域文档。

## 探索前先读这些

- 仓库根目录下的 **`GLOSSARY.md`**，或
- 如果仓库根目录下存在 **`GLOSSARY-MAP.md`**：它指向每个上下文一份 `GLOSSARY.md`。读取与该主题相关的每一份。
- **`docs/adr/`**：读取涉及你即将工作区域的 ADR。在多上下文仓库中，还要检查 `src/<context>/docs/adr/` 中上下文相关的决策。

如果这些文件中有任何一个不存在，**静默继续**。不要指出它们的缺失，也不要主动建议创建它们。`/domain-modeling` skill（通过 `/grill-with-docs` 和 `/improve-codebase-architecture` 触达）会在术语或决策真正被确定时惰性创建它们。

## 文件结构

单上下文仓库（大多数仓库）：

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── src/
```

多上下文仓库（根目录下存在 `GLOSSARY-MAP.md`）：

```
/
├── GLOSSARY-MAP.md
├── docs/adr/                          ← 系统级决策
└── src/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── docs/adr/                  ← 上下文相关的决策
    └── billing/
        ├── GLOSSARY.md
        └── docs/adr/
```

## 使用术语表的词汇

当你的输出命名一个领域概念时（在 issue 标题、重构提案、假设或测试名中），使用 `GLOSSARY.md` 中定义的术语。不要漂移成术语表明确避免的同义词。

如果你需要的概念还不在术语表里，那是一个信号：要么你在发明这个项目不用的语言（重新考虑），要么存在一个真实的空缺（记下来交给 `/domain-modeling`）。

## 标记 ADR 冲突

如果你的输出与现有 ADR 矛盾，就明确摆出来，而不是静默覆盖：

> _与 ADR-0007（事件溯源的订单）矛盾，但值得重开，因为……_
