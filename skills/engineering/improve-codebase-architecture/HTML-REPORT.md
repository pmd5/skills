# HTML 报告格式

架构评审渲染为操作系统临时目录中的一个自包含 HTML 文件。Tailwind 和 Mermaid 都来自 CDN。Mermaid 能可靠地处理图状图；手工构建的 div 和内联 SVG 处理更具编辑感的视觉（体量图、剖面图）。把两者混用：不要什么都依赖 Mermaid，那样会开始显得千篇一律。

## 脚手架

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Architecture review for {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      /* 为 Tailwind 覆盖不干净的东西加一小层自定义样式：
         虚线接缝、手绘感的箭头等等 */
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

## 页头

仓库名、日期，以及一个紧凑的图例：实线框 = 模块，虚线 = 接缝，红色箭头 = 泄露，粗深色框 = 深模块。不要介绍段落。直接进入候选。

## 候选卡片

图承担主要分量。散文要少、朴素，并直接使用术语表词汇（来自 `/codebase-design` skill），不要客套。

每个候选是一张 `<article>`：

- **标题**：简短，命名这次深化（例如 “Collapse the Order intake pipeline”）。
- **徽章行**：推荐强度（`Strong` = 绿宝石色，`Worth exploring` = 琥珀色，`Speculative` = 石板色），外加一个依赖类别的标签（`in-process`、`local-substitutable`、`ports & adapters`、`mock`）。
- **文件**：等宽字体列表，`font-mono text-sm`。
- **前后图**：核心。两列，并排。见下面的模式。
- **问题**：一句话。痛在哪里。
- **方案**：一句话。改什么。
- **收益**：要点，每条不超过 6 个词。例如 “Tests hit one interface”、“Pricing logic stops leaking”、“Delete 4 shallow wrappers”。
- **ADR 提示**（如适用）：琥珀色框里的一行。

不要成段的解释。如果一张图需要一段话才能被理解，就重画那张图。

## 图形模式

选适合候选的模式。把它们混用。不要让每张图看起来都一样。多样性本身就是要点。

### Mermaid 图（依赖 / 调用流的主力）

当要点是 “X 调用 Y 调用 Z，看看这一团乱麻” 时，用 Mermaid 的 `flowchart` 或 `graph`。把它包在一个 Tailwind 样式的卡片里，这样它就不会显得像空降进来的。用 classDef 把泄露边染红、把深模块染深。序列图很适合 “之前：6 次往返；之后：1 次”。

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[OrderHandler] --> B[OrderValidator]
      B --> C[OrderRepo]
      C -.leak.-> D[PricingClient]
      classDef leak stroke:#dc2626,stroke-width:2px;
      class C,D leak
  </pre>
</div>
```

### 手工构建的方框与箭头（当 Mermaid 的布局跟你作对时）

模块用带边框和标签的 `<div>`。箭头用绝对定位在 relative 容器上的内联 SVG `<line>` 或 `<path>` 元素。当你想让 “之后” 图感觉像一个内部变灰的、粗边框的深模块时用这个，因为 Mermaid 渲染不出那种恰当的重量感。

### 剖面图（适合分层的浅薄）

堆叠水平带（`h-12 border-l-4`）来展示一个调用穿过的层。之前：6 个各自什么都不做的薄层。之后：1 条标注了合并后职责的厚带。

### 体量图（适合 “接口和实现一样宽”）

每个模块画两个矩形：一个表示接口表面积，一个表示实现。之前：接口矩形几乎和实现矩形一样高（浅）。之后：接口矩形矮，实现矩形高（深）。

### 调用图坍缩

之前：一棵函数调用树，渲染成嵌套的方框。之后：同一棵树坍缩成一个方框，现在变成内部的调用淡淡地显示在里面。

## 样式指导

- 偏编辑感，而非公司仪表盘。留白大方。标题可选衬线体（`font-serif` 与 stone/slate 很搭）。
- 克制用色：一个强调色（绿宝石或靛蓝），加上红色表示泄露、琥珀色表示警告。
- 图保持在约 320px 高，这样前后图能舒服地并排、无需滚动。
- 图中模块标签用 `text-xs uppercase tracking-wider`，让它们读起来是示意图，而不是 UI。
- 唯一的脚本是 Tailwind CDN 和 Mermaid ESM import。报告除此之外是静态的：没有应用代码，除了 Mermaid 自己的渲染外没有交互。

## 最高推荐章节

一张大一些的卡片。候选名、一句为什么的话、指向它卡片的锚点链接。就这样。

## 语气

大白话、简洁，但架构的名词和动词直接来自 `/codebase-design` skill。简洁不是术语漂移的借口。

**严格使用：** module、interface、implementation、depth、deep、shallow、seam、adapter、leverage、locality。

**绝不替换：** component、service、unit（代替 module）· API、signature（代替 interface）· boundary（代替 seam）· layer、wrapper（代替 module，当你指的就是 module 时）。

**符合风格的措辞：**

- “Order intake module is shallow: interface nearly matches the implementation.”
- “Pricing leaks across the seam.”
- “Deepen: one interface, one place to test.”
- “Two adapters justify the seam: HTTP in prod, in-memory in tests.”

**收益要点**用术语表词汇说出收益：*“locality: bugs concentrate in one module”*、*“leverage: one interface, N call sites”*、*“interface shrinks; implementation absorbs the wrappers”*。不要写 *“easier to maintain”* 或 *“cleaner code”*，因为这些词不在术语表里，也挣不到自己的位置。

不要含糊，不要清嗓子，不要 “值得注意的是……”。一个句子如果能做成要点，就做成要点。一个要点如果能删，就删掉。如果一个术语不在 `/codebase-design` 的术语表里，先去找一个在里面的，再考虑发明新词。
