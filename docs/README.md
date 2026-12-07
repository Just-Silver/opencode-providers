# 文档总入口

<!-- 职责：本仓文档的唯一索引与职责域说明；不写各文档正文，不登记历史文档清单。 -->

本仓文档按职责域组织。每份文档只在自身职责内维护事实，其他位置以简短说明和链接引用。
`AGENTS.md` 与 `.opencode/skills/**/SKILL.md` 是 agent 入口（行为约束 / 技能路由），入口关系见 `AGENTS.md`，不在本内容索引重复登记。

## 使用与贡献

- [README.md](../README.md) — 使用者：安装 / 使用 / 疑难解答。不写开发、架构、发版。
- [CONTRIBUTING.md](../CONTRIBUTING.md) — 贡献者：本地开发 / 架构入口 / 项目结构 / 测试 / 注册表维护 / 发版。不写使用教程。

## 本插件设计与运行原理

- [opencode-plugin-provider-no-config.md](./opencode-plugin-provider-no-config.md) — 「零 `opencode.json`」的设计、运行期证据与踩坑：注册表缓存、凭据注入、模型暴露、location 隔离、真机验证方法。不写 opencode 通用教程。

## opencode 通用知识

- [opencode-commands.md](./opencode-commands.md) — opencode 命令系统与插件命令机制。不写本插件用法。
- [opencode-connect-custom-provider.md](./opencode-connect-custom-provider.md) — `/connect` 与自定义供应商的三条路线。不写本插件安装 / 使用。

## 工程、分发与运维

- [npm-distribution-and-testing.md](./npm-distribution-and-testing.md) — 包形状（Git 安装）、测试与冒烟实践；npm 发布链路为历史记录（含测试数据铁律）。不写注册表数据结构、插件注册与模型暴露原理。
- [tools/open-design/README.md](../tools/open-design/README.md) — Open Design 供应商诊断工具：延迟测量 / 上游探测 / 工具调用分片验证。不写插件实现与注册表数据。

## 迁移入口

- [subagent-model-policy.md](./subagent-model-policy.md) — 原 providers 子代理功能的迁移入口与历史链接兼容。不写独立插件的现行契约。

## 历史文档（冻结）

`docs/specs/`、`docs/plans/` 以及 `docs/*-implementation.md` 保留形成时的设计与实施计划，不回填现状；仅修正事实错误、内部矛盾与失效引用，当前事实以职责文档为准。
