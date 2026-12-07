# 包形状与测试（Git 安装）

<!-- 职责（本项目工程）：包形状（Git 安装）/ 测试与冒烟实践。不写注册表数据，也不写插件运行原理。 -->

> 参考对象：`E:\Code\Projects\Agent\opencode-goal`（v0.9.0，`@justsilver/opencode-goal-plugin`）。
> 它的 `docs/opencode/{releasing,config-install,plugin-dev-gotchas,smoke-checklist}.md` 与本仓的这份文档是同一路线，
> 下面的结论都标了「谁实测过」，不抄没验证的东西。

## 0. 一句话

本插件走 **Git 规格分发**：`package.json` 仍是版本单一来源，安装/升级用
`opencode plugin add "@justsilver/opencode-providers@git+https://github.com/Just-Silver/opencode-providers.git"`（不写 ref：默认分支、不自动更新；写分支 ref 才自动跟随，tag/commit 固定）。
本地开发在 `plugins` 里指向工作树**绝对路径目录**（opencode 按「本地目录插件」加载，
改完自动热重载），见 `CONTRIBUTING.md`「本地开发」。

## 1. 包形状（Git 安装 / 配置安装）

`package.json` 要点（本仓已按此配置）：

| 项 | 值 | 为什么 |
|---|---|---|
| `type` | `module` | 宿主按 ESM 加载 |
| `exports["./server"]` | `./plugin/opencode-providers/index.ts` | 包安装按 `exports` 解析 server 入口；缺它会**整包被 server 跳过**（无告警） |
| `exports["./rpc"]` | `./plugin/opencode-providers/rpc.ts` | 暴露注册表强制刷新的协议，不加载服务端实现 |
| `files` | `plugin/**/*.ts`（排除测试）+ `CHANGELOG.md` | 白名单：`exports` 指向的文件必须在里面，否则打包后被剔掉；Git 安装按同一份清单取文件 |
| `main` | 同 server 入口 | 目录型/兜底解析用 |

两条入口解析路径**不同**（两边都要照顾，opencode-goal 实测）：

| 安装方式 | server 入口解析 |
|---|---|
| 目录（发现式 / `plugins: [{package: "<dir>"}]`） | `Host.resolve({directory})` → `<dir>/server.ts`，兜底 `<dir>/index.ts`（`main`/`exports` **不参与**） |
| 包（git） | 包内 `exports["./server"]`（`main`/根 `server.ts` **不参与**） |

## 2. 历史：TUI 入口的双 Solid 问题

**现象**（opencode-goal 实测）：配置安装的 TUI 插件能画首帧，之后**永不刷新**（切一次会话才显示）。

**源码级根因**（已挖到桥接插件本体）：TUI 运行时经 `ensureRuntimePluginSupport`（`packages/tui/src/plugin/runtime-plugin-support.bun.ts`）注册两个 Bun 插件——

1. **Solid 转换器** `@opentui/solid/scripts/solid-plugin.js`：onLoad 编译 JSX、把 jsx-runtime 指向宿主
   （`moduleName` 默认 `"@opentui/solid"`）；但它的 filter 是 `^(?!.*[/\\]node_modules[/\\])…\.tsx?$`，**明确排除 `node_modules`**
   → 配置安装把插件放进 `node_modules` 时，JSX **不由它编译**，落到 Bun 默认 TSX loader。
2. **运行时重写器** `@opentui/core/runtime-plugin.js`：把 `@opentui/core`、`solid-js`、`additional`（含 `@opencode/plugin/tui`）
   等 specifier 重写成虚拟模块 `opentui:runtime-module:*`，从而共享**宿主的同一份实例**；但它对 `node_modules` 文件
   **是否重写靠对源码文本做正则 prescan**（`resolveImportSpecifierPatterns`：`from "…"` / `import "…"` / `import(…)` / `require(…)`）。

**缝隙**：JSX 的 `import … from "@opentui/solid/jsx-runtime"` 是 Bun 转译时**注入**的，源码文本里不存在 → prescan 看不见 →
不重写 → 保留成裸 specifier。**发现式安装**（`~/.config/opencode/plugins/`，无 `node_modules`）时它回落到宿主那份 →
侥幸共享；**配置安装**时 npm 把 peer（`solid-js`/`@opentui/*`）装进**插件自己的 `node_modules`** → 命中那份 →
**第二套响应式图**（宿主 signal 更新通知不到插件组件，首帧之后永不重算）。

**推论（也是本仓的做法）**：只要 TUI 入口**不写 JSX**，就不注入 `jsx-runtime`，配置安装照常工作。
旧版的 `/connect-providers` 因此用无 JSX 的 `tui.ts`。现已统一复用内置 `/connect`，本包不再提供 TUI 入口。

## 3. 测试

| 层 | 手段 | 覆盖什么 |
|---|---|---|
| 单测 | `node --test`（本仓，零依赖） | 注册表 schema、模型映射、拉取缓存/陈旧回退、强制刷新 RPC、版本一致性工具 |
| CI | `.github/workflows/ci.yml` | 版本一致性 + 单测 |
| 真机冒烟（HTTP） | `node scripts/smoke-api.mjs`（本仓） | 插件已加载（`/api/plugin`）、供应商已注册（`/api/integration`）、凭据→模型→清理（`/api/model`） |
| 真机手测 | 在 TUI 或 Desktop 中打开内置 `/connect` | UI 能找到插件供应商；连接、切换、改名、删除账号 |

`scripts/smoke-api.mjs` 的要点（照搬 opencode-goal 的姿势）：

- **鉴权自动读** `~/.local/state/opencode/service.json` 的 `url`/`password`（Basic `opencode:<password>`）；
  `opencode pair` 现在只给一次性连接链接、**不再打印口令**。
- **会真的动状态**：`models` 场景写入一条临时凭据（label `smoke-throwaway`）再删除；只对「当前没有任何凭据」的 supplier 生效。
- 断言「无凭据时不在 `/api/model`、有凭据时出现、清理后回到 0」——这正是本插件 `activation: "auto"` 的设计承诺。
- 与之相对，opencode-goal 的脚本还要读宿主 KV；读 `opencode.db` **必须把 `-wal`/`-shm` 一起复制**，否则只读连接看不到新写入。

### 测试数据铁律

**改注册表数据不许改任何测试代码**。技能 CLI 的日常操作（新增/删除供应商、模型、共享模型）必须是纯数据改动，
`node --test` 必过。为此：

- 测试禁止写死随仓数据：供应商 id、模型 key、`keyLabel` 文案、模型数、共享模型数都不行。
  经技能 CLI 新建的供应商没有 `keyLabel`（CLI 不写该字段），不要断言它存在。
- 期望值一律从 `tests/helpers/shipped.ts` 的 `registryView(root)`（只读）推导。
- `tests/registry-cli.test.ts` 在临时副本里播种固定锚点供应商 `zz-anchor`：`anchor-shared`（只写 base）/
  `anchor-override`（覆盖 modelID）/ `anchor-inline`（内联）+ 共享模型 `anchor/base-model`；
  CLI 测试的操作对象与随仓数据无关。
- 已实测 11 个场景（+4 家供应商、批量 +4 模型、孤儿共享模型、孤儿→被引用、改名+改 limit、共享模型清空、
  重建孤儿、批量删模型、删供应商、删到只剩 2 家 / 1 个模型）均零测试改动通过。
- 聚合是按需拉取，只拉被 `base` 引用的共享模型；不要断言「孤儿共享模型出现在 `registry.models`」。
  `add-shared-model` 后的孤儿态是合法中间态，测试先清孤儿再断言 `check` 全绿。
- Node 原生 TS 只擦除类型：class 成员修饰符（`private`）和注释里的 `*/` 都会解析失败，测试 helper 用闭包工厂。

### 判定「插件到底加载没加载」

- `opencode plugin list` / `/api/plugin` **不能**作为单次热重载的判据（它读后台 service 的缓存）；
  真值看日志：`opencode api --standalone get /api/plugin --print-logs`，找
  `msg="loading plugin" entrypoint=…` 与 `WARN failed to load plugin … cause=`。
- 同一个插件 id 被发现两次时，supervisor **保留首个**、把后来者塞进 `failures`：
  `/api/plugin` 里就是一条 `state.status="failed"`、`error="Duplicate plugin ID: <id>"`
  （`packages/core/src/plugin/supervisor.ts:96-111`）。面板上的红行多半是这个，而不是真加载失败。
- `@opencode/plugin`（server 入口）**不会被注入**，`@opencode/plugin/tui`（TUI 入口）**会**；
  所以 server 入口不能 import 任何 `@opencode/*`。
