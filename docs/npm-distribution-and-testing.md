# npm 分发与测试（参考 `opencode-goal` 后的结论）

<!-- 职责（本项目工程）：包形状（Git 安装）/ 测试与冒烟实践；npm 发布链路作为历史记录保留。不写注册表数据，也不写插件运行原理。 -->

> **状态（2026-12-07）：npm 分发已停用。** 现通过 Git 规格安装（`github:Just-Silver/opencode-providers`），
> `.github/workflows/release.yml` 只在 tag 上建 GitHub Release，不再 `npm publish`。
> §1 的包形状、§4 的测试仍适用；§3、§5 是 npm 发布链路的历史记录，不再执行。

> 参考对象：`E:\Code\Projects\Agent\opencode-goal`（v0.9.0，`@justsilver/opencode-goal-plugin`）。
> 它的 `docs/opencode/{releasing,config-install,plugin-dev-gotchas,smoke-checklist}.md` 与本仓的这份文档是同一路线，
> 下面的结论都标了「谁实测过」，不抄没验证的东西。

## 0. 一句话

本插件走 **Git 规格分发**：`package.json` 仍是版本单一来源，安装/升级用
`opencode plugin add "github:Just-Silver/opencode-providers"`（不写 ref：默认分支、不自动更新；写分支 ref 才自动跟随，tag/commit 固定）。
**不再发布 npm**；本地开发在 `plugins` 里指向工作树**绝对路径目录**（opencode 按「本地目录插件」加载，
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
   → npm 装进 `node_modules` 的插件，JSX **不由它编译**，落到 Bun 默认 TSX loader。
2. **运行时重写器** `@opentui/core/runtime-plugin.js`：把 `@opentui/core`、`solid-js`、`additional`（含 `@opencode/plugin/tui`）
   等 specifier 重写成虚拟模块 `opentui:runtime-module:*`，从而共享**宿主的同一份实例**；但它对 `node_modules` 文件
   **是否重写靠对源码文本做正则 prescan**（`resolveImportSpecifierPatterns`：`from "…"` / `import "…"` / `import(…)` / `require(…)`）。

**缝隙**：JSX 的 `import … from "@opentui/solid/jsx-runtime"` 是 Bun 转译时**注入**的，源码文本里不存在 → prescan 看不见 →
不重写 → 保留成裸 specifier。**发现式安装**（`~/.config/opencode/plugins/`，无 `node_modules`）时它回落到宿主那份 →
侥幸共享；**npm / 配置安装**时 npm 把 peer（`solid-js`/`@opentui/*`）装进**插件自己的 `node_modules`** → 命中那份 →
**第二套响应式图**（宿主 signal 更新通知不到插件组件，首帧之后永不重算）。

**推论（也是本仓的做法）**：只要 TUI 入口**不写 JSX**，就不注入 `jsx-runtime`，npm / 配置安装照常工作。
旧版的 `/connect-providers` 因此用无 JSX 的 `tui.ts`。现已统一复用内置 `/connect`，本包不再提供 TUI 入口。

## 3. 发布（历史：npm 预发布优先，已停用）

`.github/workflows/release.yml`：

| 触发 | 行为 |
|---|---|
| push tag `v*`（预发布版本号） | 校验版本一致 → 单测 → `npm publish --tag next` → 建/更新 GitHub Release |
| push tag `v*`（**正式**版本号） | **拦下**并报错：正式版只能手动发（防止误发 `latest`） |
| 手动 Run workflow（默认 `publish=false`） | 只做 `npm pack --dry-run` 打包预检，不发布 |
| 手动 Run workflow（`publish=true`） | 发当前 `package.json` 版本；正式版还需勾 `stable=true` 才发 `latest` |

硬性要求与踩坑（opencode-goal 实测 + 官方文档）：

- **`tag == package.json.version == CHANGELOG 顶部版本` 三处一致**，由 `scripts/changelog.mjs check` 在 CI 与 CD 里强制；不一致**不产生任何发布动作**。
- **预检要用 `npm pack --dry-run`，不要用 `npm publish --dry-run`**：后者仍会向 registry 校验「版本是否已存在」，当前版本已发布时直接报
  `You cannot publish over the previously published versions`。
- **已发布过的版本号永不复用**；流水线里对「registry 上已存在该版本」做幂等跳过；真要回滚就发 patch。
- 默认走 **npm Trusted Publishing（OIDC）**：`permissions: id-token: write`，**不需要** `NPM_TOKEN`，也不要写
  `publishConfig.provenance`（会让本地人工发布失败）。前提是 npm 侧登记过 trust 关系，**且包必须已经存在**
  → 因此 `0.1.0-beta.0` 这一步需要**人工首发一次**（`npm login` + `npm publish --tag next`），之后才交给 CD。
- trust 关系里的 **Workflow filename 必须与 `release.yml` 同名**（改名要同步改 npm 侧），`Environment` 留空要两边一致。
- **发布后 tarball 有传播延迟**：`npm publish` 成功会打印
  `npm notice Your package is being processed and may take a few minutes to become available.`。此时 packument
  （版本 / dist-tag / `integrity`）已可见，但 tarball URL 仍 **404**，`opencode plugin update` 会报
  `NpmInstallFailedError ... 404 .../opencode-providers-<v>.tgz`。**等几分钟重试即可**（实测约 3 分钟后 tarball 变 200），不是发布失败。

### 已撤回的预发布版本（2026-11-10）

一个已发布到 `next` 的预发布版本因功能迁出被撤回，`package.json` 回到当时已稳定的 `0.3.4`，
不再为该预发布线保留版本号。撤包后的独立 HTTP 核验：该版本端点返回 404、`versions` 不含它、
`next` dist-tag 已不存在、`latest` 未变。整个包及其他版本均保留；未自动修改用户本地配置或缓存。

独立插件的安装、停用旧覆盖及重新选择模型说明归属[迁移入口](./subagent-model-policy.md)，
实际使用步骤见其链接的独立项目 README（该仓推送前在线内容可能尚不可见）。
后续发布或 dist-tag 操作仍需另行授权，不因本次撤包或源码迁移而自动执行。

撤包必须针对已授权的单个版本，不能误撤整个包。
是否满足撤包条件须按[npm 官方政策](https://docs.npmjs.com/policies/unpublish/)核验：
新建包 72 小时内须无公开依赖包；超过该期限须同时满足无公开依赖包、过去一周下载量少于 300、单一维护者。
不要仅凭某个新版本刚发布就假定整个已存在包符合“新建包”条件。撤包不可逆，精确引用该版本的新安装会失败；
版本号仍遵守上文“永不复用”规则。本机已安装副本不会因远端撤包自动移除。

#### 撤包不能只看 CLI 成功提示（2026-11-10 实测）

本机 npm `11.16.0` 在认证无效时，单版本 `unpublish` 仍打印 `- package@version` 且退出 0，
但调试日志中的实际写请求为 `PUT .../-rev/... → 404`；公开版本端点及完整版本列表仍包含该版本。
同一次排查的 `npm whoami` 返回 `E401`，故该次操作不能视为撤包成功。
执行前先确认登录身份，执行后必须独立查版本列表、指定版本端点与 dist-tag；不能仅凭减号提示或退出码判断。
认证需用户在交互式终端完成 `npm login`，不把登录凭据写入项目或日志。

## 4. 测试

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

### npm 渠道本身的验证（历史：上游限制）

`opencode plugin add <spec>` 可用（opencode-goal 已验证从 registry 解析并安装）；
但 `plugin check` / `plugin update` 的端到端验证在**共享 host server** 的机器上做不了
（CLI 复用已在跑的 server，读真实全局配置，临时 `OPENCODE_CONFIG_HOME` / 隔离 HOME 都不生效）——
要在**独立 HOME + 没有在跑的 server** 的干净环境里补测。这条与本插件无关（是宿主行为）。

## 5. 首版发布（历史：npm 人工首发，已停用）

**结论：npm 的 trusted publisher 关系挂在「已存在的包」上，所以第一个版本只能人工发一次。**

本仓实测证据（GitHub Actions run `37545609151`，`workflow_dispatch` + `publish=true`）：

```
npm notice Publishing to https://registry.npmjs.org/ with tag next and public access
npm error code E404
npm error 404 Not Found - PUT https://registry.npmjs.org/@justsilver%2fopencode-providers
npm error 404  The requested resource '@justsilver/opencode-providers@0.1.0-beta.0' could not be found
               or you do not have permission to access it.
```

即 **OIDC 无法创建包**。同一台机器上走 token 的 `npm publish` 也发布不了：

```
npm error code EOTP
npm error This operation requires a one-time password.
npm error Open this URL in your browser to authenticate:  https://www.npmjs.com/auth/cli/***
```

- 该账号是 `auth-and-writes` 2FA：写入必须过浏览器授权；而**非交互 shell（agent 常用）拿到的 EOTP 链接被 `***` 打码**，没法转交给别人点。
- npm 正在收紧「bypass 2FA 的 token 直接发布」（见 `https://gh.io/npm-gat-bypass2fa-deprecation`），别再指望长期 token。
- 结论：**首版必须在自己的交互式终端里发**（浏览器点一下授权）；之后 CD 全自动。

### 人工首发 runbook

```bash
cd <仓库根>
node scripts/changelog.mjs check --tag v0.1.0-beta.0   # tag / package.json / CHANGELOG 三处一致
npm whoami                                            # 应为 justsilver
npm publish --tag next                                # 预发布 → next（不是 latest）
```

- 若提示 `EOTP` + 链接：浏览器打开并授权后**重跑**该命令；也可 `npm publish --tag next --otp=<6 位验证码>`。
- 成功后核对（`latest` 应**不存在**）：
  ```bash
  npm view @justsilver/opencode-providers dist-tags    # { next: '0.1.0-beta.0' }
  npm view @justsilver/opencode-providers versions
  ```

### 紧接着必须确认的两件事（否则 CD 仍可能发不出去）

1. **trust 配置要显式允许 `npm publish`**：2026-09-03 之后新建的 trusted publisher **默认只允许 `npm stage publish`**（暂存发布、需人工批准）。
   到 npm → 该包 → Settings → **Trusted publishing**：仓库 `Just-Silver/opencode-providers`、Workflow filename 必须正好是 `release.yml`（含 `.yml`）、
   Environment 留空，并勾上允许 **`npm publish`**。npm 保存时**不校验**这些字段，写错只会在发布瞬间报错。
2. **新 trust 配置 2 天有效期**：npm 文档写明「新建的 trusted publisher 配置必须**在 2 天内完成首次成功发布**来绑定仓库身份，否则过期且不可编辑（只能删掉重建）」。
   所以包一存在就尽快跑一次 CD 发布，别拖。

### 之后（全自动）

```bash
# 打测试版：bump 预发布号 → 提交 → push tag → CD 自动发到 next
npm version prerelease --preid beta --no-git-tag-version
git commit -am "chore(release): v0.1.0-beta.1" && git tag v0.1.0-beta.1 && git push origin main v0.1.0-beta.1

# 或不起 tag，直接手动触发（同样只发 next、不碰 latest）
gh workflow run release.yml -f publish=true
```

**正式版**：只能手动 —— `gh workflow run release.yml -f publish=true -f stable=true`（或 Actions → Release → Run workflow 勾两个框）。
该次运行会：`npm publish --tag latest` → **补建 tag `v<version>`**（`GITHUB_TOKEN` 推送，不递归触发）→ 建/更新 GitHub Release。
**不要**直接 push 正式 tag：那会被流水线拦下（这是防止误发正式版的闸门）。

### 已实测的发布记录（本仓）

| 版本 | 方式 | 结果 |
|---|---|---|
| `0.1.0-beta.0` | 人工（浏览器 2FA） | 首发建包；`latest` 被 npm 自动打上（首个版本） |
| `0.1.0-beta.1` / `beta.2` | push tag → CD | OIDC 自动发布到 `next`，provenance 已签名；`latest` **未被动** |
| `0.1.0`（正式版） | 手动 dispatch（`publish`+`stable`） | 发到 `latest` + 补建 tag `v0.1.0` + 建 GitHub Release；provenance 已签名 |
| （一次预发布，已撤回） | push tag → CD | 发布到 `next`；随后因功能迁出撤回，版本号不再复用 |

> 本地/使用方切换版本：把 `plugins` 里的 spec 改成 `@justsilver/opencode-providers`（跟随 `latest`）或钉 `@x.y.z`；
> 实测改完 spec 会被配置监视发现并自动装新代（`~/.cache/opencode/npm/@justsilver/opencode-providers@latest/<gen>`），
> `/api/plugin` 的 `source.version` 立即变为新版本。
