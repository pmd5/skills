---
name: pr
description: "在写 PR 正文时使用。"
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

用这个模板写 PR 正文：

```markdown
## Summary

<图表、diff 草图或文件树>

## Evidence

- **之前：** <截图/输出/失败的测试运行>
  **之后：** <截图/输出/通过的测试运行>

## Merge Danger

**门：** <单向或双向>

<可选：描述>

**影响范围：** <一个词的描述>

<可选：合并的潜在影响>
```

## 各节

跳过所有开场白，散文保持简短。使用 `GLOSSARY.md` 中用户的领域语言。

### Summary（摘要）

选能说明要点的最小视图。

- 用伪代码展示逻辑或算法：

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- 用调用树展示运行时控制流：

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- 用组件树展示 UI 结构，包括重要的状态和模块边界：

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- 用一个浅层文件树展示文件职责或一次大范围重构：

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- 用 Mermaid 展示组件交互、控制流或数据流：

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- 当要点是改了什么、而周围的形态已经存在时，用 `diff`。让 diff 的形态与主题匹配。

对于组件改动：

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

对于文件布局改动：

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

对于调用树或调用栈改动：

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

对于状态或控制流改动：

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- 当大部分都是新内容、当省略上下文会隐藏归属或顺序、或当用户需要一个可复制的目标形态时，展示整个块：

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### 指导

把每个可视化放在它所支撑的简短文字旁边。只保留回答用户当前问题、或解决当前讨论点所需的那些调用、文件、属性、状态和边界。

你可以用其中一种，可以用几种，不太可能全用。用你的判断，不要压垮用户。

### Evidence（证据）

改动有效的具体证据。展示前后对照。

截图是 S 级，当环境允许且改动是可见的时。

基于执行的证据是 A 级。测试结果、控制台输出。用伪代码展示现在失败、又通过的那个确切的测试。

### Merge Danger（合并风险）

描述它是单向门还是双向门。双向门可以走回来，单向门不行。一个回滚成本低的 PR 风险更低。涉及破坏性动作或难以逆转的决策的改动是单向门。

影响范围是这个 PR 引入的改动可能造成的影响或范围。考虑所有可能性。例子包括布局偏移、对消费者造成的破坏、移动端响应式等等。
