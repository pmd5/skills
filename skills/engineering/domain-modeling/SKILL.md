---
name: domain-modeling
description: 构建并打磨一个项目的领域模型。在讨论代码库术语、编写或编辑 GLOSSARY.md，或记录或编辑 ADR 时使用。
---

# 领域建模

在设计的同时主动构建并打磨项目的领域模型。这是*主动*的纪律：质疑术语、发明边界场景、在术语和决策成形那一刻就把它们写下来。（仅仅是*阅读* `GLOSSARY.md` 来找词汇不是这个 skill：那是任何 skill 都能做的一行习惯。这个 skill 用于你在改变模型时，而不只是消费它时。）

## 文件结构

大多数仓库在 DDD 意义上只有一个[限界上下文](https://martinfowler.com/bliki/BoundedContext.html)：

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

如果根目录下存在 `GLOSSARY-MAP.md`，这个仓库就有多个上下文。这张地图指向每个上下文所在的位置：

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← 系统级决策
├── src/
│   ├── ordering/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← 上下文相关的决策
│   └── billing/
│       ├── GLOSSARY.md
│       └── docs/adr/
```

惰性创建文件：只有当你有东西要写时才创建。如果不存在 `GLOSSARY.md`，就在第一个术语被确定时创建它。如果不存在 `docs/adr/`，就在需要第一份 ADR 时创建它。

## 会话期间

### 对照术语表质疑

当用户使用的术语与 `GLOSSARY.md` 中已有的语言冲突时，立刻指出来。“你的术语表把 ‘取消’ 定义为 X，但你看起来指的是 Y。到底是哪个？”

### 打磨模糊语言

当用户使用含糊或被 overloading 的术语时，提出一个精确的规范术语。“你说的是 ‘account’：你指的是 Customer 还是 User？那是两个不同的东西。”

### 讨论具体场景

在讨论领域关系时，用具体场景做压力测试。发明一些探查边界情况的场景，迫使用户对概念之间的边界说得精确。

### 与代码交叉核对

当用户陈述某件事如何工作时，检查代码是否一致。如果发现矛盾，就把它摆出来：“你的代码取消的是整个 Order，但你刚说可以部分取消。哪个是对的？”

### 就地更新 GLOSSARY.md

当一个术语被确定后，当场更新 `GLOSSARY.md`。不要把这些问题攒起来：发生时就把它们捕获。使用 [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md) 中的格式。

`GLOSSARY.md` 应该完全不含实现细节。不要把 `GLOSSARY.md` 当作 spec、草稿本或实现决策的仓库。它就是一本术语表，仅此而已。

### 克制地提供 ADR

只有在三者同时成立时才提议创建 ADR：

1. **难以逆转**：以后改变主意的成本是实实在在的
2. **没有上下文会令人意外**：未来的读者会想 “他们为什么这么做？”
3. **是一次真实权衡的结果**：存在过真正的备选方案，而你出于具体原因选了一个

三者缺一，就跳过 ADR。使用 [ADR-FORMAT.md](./ADR-FORMAT.md) 中的格式。
