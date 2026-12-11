---
name: setup-ts-deep-modules
description: 把 dependency-cruiser 接入一个 TypeScript 仓库，让每个包都是深模块：实现隐藏在子文件夹中，只能通过它的入口文件触达。用户调用。
disable-model-invocation: true
---

# 配置 TS 深模块

让这个仓库里的每个包都成为一个**深模块**：大量行为藏在一个小接口后面。一个包的公共表面是它的**入口点**（包根目录下的文件），它子文件夹里的一切都是隐藏的。这个 skill 安装 [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) 以及让入口点成为唯一入口的规则，然后证明这些规则真的会咬人。

关于词汇（深模块、接口、接缝、深度），用 "codebase-design" 调用 Skill 工具，并全程使用它的语言。

## 这会强制的形态

```
src/packages/
  <name>/
    index.ts        ← 一个入口点（公开）。从外部 import 这个。
    client.ts       ← 另一个入口点。包可以暴露多个。
    lib/            ← 实现：对外隐藏，彼此自由 import。
    tests/          ← 同置的测试 + fixtures（一个子文件夹，所以是私有的）。
```

公共表面是包的**根目录文件**，不是一个指定的 `index.ts`。按约定实现住在 `lib/`、测试住在 `tests/`，给每个包同样的两文件夹形态。不过规则本身是通用的：*任何*子文件夹里的*任何*东西都是私有的，所以你永远不需要为了加一个文件夹而扩展配置。

四条规则，全部是 `error`：

1. **入口点边界**：一个包外部的代码（应用代码或另一个包）只能 import 那个包的入口点（它的根目录文件），绝不能 import 它子文件夹里的任何东西。
2. **包内自由**：一个包自己的文件彼此自由 import。
3. **测试通过入口点**： `<pkg>/tests/` 下的文件可以 import 任何包的入口点，以及它们自己 `tests/` 下的 fixtures，但绝不 import 任何包的子文件夹内部（连自己的也不行）。跨包的集成测试没问题；深度 import 不行。
4. **无环**：没有依赖环。

**入口点，而非 barrel。** 因为公共表面是*每一个*根目录文件，一个包可以暴露几个小入口点（`index.ts`、`client.ts`、`server.ts`），而不是把所有东西都塞进一个巨大的 `index.ts`。重新导出整棵子树的 barrel 文件是被劝阻的；保持入口点小，把实现藏在子文件夹里。

分层（哪些包可以依赖哪些）是一个*不同*的关注点，在配置里留作注释桩，由这个仓库自己填写。

## 步骤

### 1. 检测环境

- **包管理器**： `pnpm-lock.yaml` → pnpm， `yarn.lock` → yarn， `bun.lockb` → bun，否则 npm。下面的每条命令都用它（`pnpm`/`yarn`/`npm run`/`bunx`）。
- **包根目录**：如果 `src/` 存在就用 `src/packages`，否则用 `packages`。如果仓库已有另一个明显的约定，就与用户确认选择。
- **已有配置**：检查是否有 `.dependency-cruiser.*` 文件。如果有， **不要**覆盖它：把四条规则和选项合并进去，并告诉用户你加了什么。

**完成标准：** 包管理器、包根目录和已有配置状态都已知道。

### 2. 安装 dependency-cruiser

用检测到的包管理器把 `dependency-cruiser` 作为 devDependency 安装。

**完成标准：** `dependency-cruiser` 在 `devDependencies` 里。

### 3. 写配置

把 [`dependency-cruiser.config.cjs`](./dependency-cruiser.config.cjs) 复制到仓库根目录，命名为 `.dependency-cruiser.cjs`。把 `PACKAGES_ROOT` 设为第 1 步检测到的根目录。规则基于路径深度、与扩展名无关，所以别的都不需要改。

**完成标准：** `.dependency-cruiser.cjs` 存在，带正确的 `PACKAGES_ROOT`，且四条禁止规则都在。

### 4. 接入检查

- 加一个 `lint:boundaries` 脚本： `depcruise <packages-root>`（或 `depcruise src`）。
- 把它折进仓库的 umbrella 检查命令，也就是那个已经运行 typecheck 的命令（例如 `check` / `ci` / `validate` 脚本）。 **不要**碰 `tsconfig`，也不要加路径别名。
- 如果没有 umbrella 脚本，就加 `lint:boundaries` 并告诉用户把它包含进 CI。

**完成标准：** `lint:boundaries` 存在，并作为与 typecheck 同一条命令的一部分运行。

### 5. 搭建示例包

创建一个提交进仓库的 `<packages-root>/example/`，作为照抄的模板：

- `index.ts` 是一个入口点。导出一个委托给内部文件的函数（让这个包明显是*深的*，而不是一个转传层）。
- `lib/impl.ts`：一个位于**子文件夹**中的内部文件，由 `index.ts` import，外部不可达。
- `tests/example.test.ts` **只** import `../index`（一个入口点），并对公共函数做断言。

告诉用户这是一个可供复制或删除的起始模板。

**完成标准：** 示例包存在，通过根目录入口点暴露它的行为，并把 `impl` 藏在子文件夹里。

### 6. 证明规则会咬人

这是整个 skill 的完成标准：一个违反规则时不会失败的配置毫无价值。

1. 运行 `lint:boundaries`。它必须在干净的示例上**通过**。
2. 临时给 `tests/example.test.ts` 加一个深度 import（例如 `import { thing } from "../lib/impl"`）。再运行 `lint:boundaries`；它必须以 `tests-through-entrypoints` **失败**。
3. 撤销那个深度 import。再运行一次，它必须**通过**。

**完成标准：** 你观察到一次通过、深度 import 时一次失败、再一次通过。如果第 2 步没有失败，说明规则没接好，完成前先修好。如果运行报告巡航了 0 个模块，说明 dependency-cruiser 无法解析项目的 TypeScript 版本： `npx depcruise --info` 显示支持的范围。

### 7. 记录约定

**在包文件夹里**写一个 `README.md`（`<packages-root>/README.md`，挨着它所管辖的包），覆盖：`src/packages/<name>/` 布局（根目录是入口点，`lib/` 放实现，`tests/` 放测试）、“只通过包的入口点（它的根目录文件）import”，以及如何运行 `lint:boundaries`。明确**劝阻 barrel 文件**：暴露几个小入口点，而不是通过一个 index 重导出整棵子树。保持为照抄片段加四条规则、每条一段。

然后从仓库的 agent 指令文件（`CLAUDE.md`，如果没有就 `AGENTS.md`，两者都没有就创建 `AGENTS.md`）给它加一个**上下文指针**。一行就够，例如 `Packages are deep modules: see [src/packages/README.md](./src/packages/README.md) before adding or importing one.` 正是这一点让 agent 发现边界规则，而不是一头撞上去。

**完成标准：** `<packages-root>/README.md` 存在并劝阻 barrel，且仓库的 `CLAUDE.md`/`AGENTS.md` 链接到它。

## 说明

- 配置中的 `$1` 反向引用（dependency-cruiser 的分组匹配），正是一个包能触及自己的内部、而外部不能的原因。不要把它们压平成一条条按包分开的规则。
- 公开与私有由**深度**决定：包的根目录文件是入口点；子文件夹里的任何东西都是私有的。约定俗成的子文件夹是 `lib/`（实现）和 `tests/`，但规则没有硬编码它们：任何子文件夹都是私有的，所以新文件夹永远不需要改配置。加一个入口点，只是加一个根目录文件（不用 barrel）。
- 包是**扁平的**：根目录下只有一层直接子包。一个包的内部想嵌多深都行；一个包不能包含另一个包。
- 用 `.cjs`（不是 `.js`），这样配置的 `module.exports` 即使在 `"type": "module"` 的仓库里也能用。
