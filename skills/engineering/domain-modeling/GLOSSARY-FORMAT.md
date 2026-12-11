# GLOSSARY.md 格式

## 结构

```md
# {上下文名称}

{一两句话，描述这个上下文是什么，以及它为何存在。}

## Language

**Order**:
{关于该术语的一到两句描述}
_Avoid_: Purchase, transaction

**Invoice**:
A request for payment for an **Order**, sent to its **Customer** after delivery.
_Avoid_: Bill, payment request

**Customer**:
A person or organization that places an **Order**.
_Avoid_: Client, buyer, account
```

## 规则

- **要有立场。** 当同一个概念存在多个词时，选最好的那个，把其他的列在 `_Avoid_` 下面。
- **定义要紧凑。** 最多一到两句。定义它*是什么*，而不是它做什么。
- **在定义中把其他术语加粗。** 当一个定义提到另一个术语时，写成 `**Order**`，让周围的句子说明两者如何关联。
- **只包含这个项目的上下文特有的术语。** 通用编程概念（超时、错误类型、工具模式）不属于这里，即使项目大量使用它们。在加一个术语前先问：这是这个上下文独有的概念，还是一个通用编程概念？只有前者属于这里。
- 当出现自然的聚类时，**把术语分组到小标题下**。如果所有术语都属于一个连贯的领域，扁平列表也可以。

## 单上下文 vs 多上下文仓库

**单上下文（大多数仓库）：** 仓库根目录下一个 `GLOSSARY.md`。

**多上下文：** 仓库根目录下一个 `GLOSSARY-MAP.md` 列出各个上下文、它们所在的位置，以及它们彼此的关系：

```md
# Glossary Map

## Contexts

- [Ordering](./src/ordering/GLOSSARY.md): receives and tracks customer orders
- [Billing](./src/billing/GLOSSARY.md): generates invoices and processes payments
- [Fulfillment](./src/fulfillment/GLOSSARY.md): manages warehouse picking and shipping

## Relationships

- **Ordering → Fulfillment**: Ordering emits `OrderPlaced` events; Fulfillment consumes them to start picking
- **Fulfillment → Billing**: Fulfillment emits `ShipmentDispatched` events; Billing consumes them to generate invoices
- **Ordering ↔ Billing**: Shared types for `CustomerId` and `Money`
```

skill 会推断适用哪种结构：

- 如果 `GLOSSARY-MAP.md` 存在，就读取它来找到各个上下文
- 如果只有一个根 `GLOSSARY.md`，就是单上下文
- 如果两者都不存在，就在第一个术语被确定时惰性创建一个根 `GLOSSARY.md`

当存在多个上下文时，推断当前主题与哪一个相关。如果不清楚，就询问。
