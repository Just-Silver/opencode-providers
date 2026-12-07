# 项目定位

`opencode-providers`：把自维护注册表里的供应商与模型在 opencode 运行期注册，实现零 `opencode.json` 接入。
通过 Git 规格分发与安装（`@justsilver/opencode-providers@git+https://github.com/Just-Silver/opencode-providers.git`）；注册表、注册表维护技能与诊断工具都在本仓。
本仓不含子代理统一模型功能，该功能由独立项目维护（迁移入口见文档总入口）。

<!-- 职责（AI agent）：行为约束、工作流程与验证入口。技术设计与踩坑见 docs/README.md 指向的职责文档。 -->

# 语言规则

- 全程中文沟通；`git commit` 用中文。

# 硬约束

## 结构与分发

- 分发走 Git 规格：`opencode plugin add "@justsilver/opencode-providers@git+https://github.com/Just-Silver/opencode-providers.git"`，没有安装脚本；本地开发把 `plugins` 指向工作树绝对路径目录。
- 插件源码在 `plugin/opencode-providers/`，不得放进 `.opencode/plugins/`（会与已安装的那份同 id 相撞）。
- 只注册服务端入口 `index.ts`；不得触碰 `context.ui`，不维护独立连接命令。
- server 入口不得 import 任何 `@opencode/*`；运行时只用普通值或本地结构化类型。
- 相对导入必须带显式扩展名（如 `./registry/schema.ts`）。
- 根 `package.json` 只定义插件入口与打包白名单：`type: module`，导出 `.` / `./server` / `./rpc`，`files` 白名单（Git 安装按它取文件）。

## 设计

- 注册表是模型与参数的唯一事实源：插件不推断、不调供应商 `/v1/models`、不覆盖注册表数据。
- 认证只声明 `key`；provider 用 `activation: "auto"`；凭据由 opencode 自己存储和注入。
- `schemaVersion` 解耦注册表与插件版本：改数据不需要发版，不匹配的版本整份拒绝。
- 参数写全，不猜 `limit` / `cost` / `tools` / 模态 / `compatibility` / `variants`。

## 注册表数据与测试

- 注册表读写只走技能 CLI：禁止手改 JSON，禁止直接读整份注册表。
- 改注册表数据必须是纯数据改动，不得改任何测试代码；测试不得写死随仓数据（细则见 `docs/package-and-testing.md` 的「测试数据铁律」）。

# 运行与验证

```bash
node --test
node .opencode/skills/opencode-providers-registry/scripts/registry.mjs validate
node .opencode/skills/opencode-providers-registry/scripts/registry.mjs check --strict
node scripts/smoke-api.mjs --list   # 真机冒烟场景
node scripts/smoke-api.mjs          # 插件已加载 / 供应商已注册 / 凭据→模型→清理
npx --yes esbuild plugin/opencode-providers/index.ts --bundle --platform=node --format=esm --outfile=dist/providers-server.js
npm pack --dry-run                  # 打包内容预检（Git 安装按同一份文件清单取用）
```

- 本项目没有 lint / typecheck / formatter：改完必须自己跑单测 + esbuild；注册表改动另跑 validate / check。
- 真机刷新、注册未生效时的排查口径、location 隔离与缓存观测：见 `docs/opencode-plugin-provider-no-config.md` 与 `CONTRIBUTING.md`。

# 收尾纪律

- 临时探针双向收尾：还原源码并删除探针留下的 kv 缓存行；优先用 `options.registryUrl` 而不是改源码。
- 临时文件放系统临时目录，收尾时清理；只保留明确告知过的配置备份。
- 不留死代码：声明了却没人用的 export 或不可达的钩子都算。

# 分发与版本

- 安装/升级走 Git 规格：不写 ref 装默认分支、不自动更新；写分支 ref 才会自动跟随，tag / commit 固定不自动更新。
- 版本单一事实源是 `package.json` 的 `version`；tag（`vX.Y.Z`）用于固定安装 ref。
- 不发布 npm：`.github/workflows/release.yml` 只在 tag 上校验版本并建 GitHub Release。

# 技能

- `.opencode/skills/opencode-providers-registry/`：维护注册表。先读其 `SKILL.md`，全程走 CLI。
- 新增模型必须声明来源三选一（`--lab` / `--base` / `--inline`）；先 `search`，命中就复用，模糊命中用 `question` 确认；不许自编 lab、不许默认内联。
- 删除、改名与参数调整的安全约束、`question` 模板以 `SKILL.md` 为准。
- 改技能前按 `CONTRIBUTING.md`「修改技能」做基线对比，避免重新引入已知偏差。

# 文档

唯一入口：[docs/README.md](./docs/README.md)。
