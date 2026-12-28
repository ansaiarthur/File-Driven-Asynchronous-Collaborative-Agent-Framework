# 更新日志（框架仓库）

本文件只记录 **Agent-Project-Framework 框架本身** 的版本变化，每条给出摘要并链接到 `docs/releases/` 的详细说明。
使用本框架创建的项目，其产品更新日志写在各自项目的 `01-Governance/changes/changelog/`，不要写到这里。

约定：最新版本在最上面；版本号用 `v主.次.修订`；每次发版**新增**一条，不改旧条目；详细内容放 `docs/releases/v版本号.md`。

## v2.5.0 — 2026-12-29

新增任务 ID“角色 ID 前缀 + 角色内独立序号”（`<role_id>-Task-NNNN`）与显式审查关联字段（`task_type`、`review_of_task`、`review_of_attempt`、`review_task_id`）规则，明确改派不改 `task_id`、序号不回收；正式确立 PM 在派单、行政关单、退回返工、取消、改派时必须同步受影响角色（关单含执行者与审查者两边）`state/` 三件套的职责、有限写权限、保留边界与角色启动自愈核对规则。
详见 [docs/releases/v2.5.0.md](docs/releases/v2.5.0.md)。

## v2.4.0 — 2026-12-28

新增提交前环境实测来源与外部输入新鲜度闸门、PM 定向通知（Outbox Notices）、事件更正类型 `EVENT_CORRECTION` 与澄清收件目录 `clarifications/`，并补齐审查端环境来源核验和存量角色迁移规则。
详见 [docs/releases/v2.4.0.md](docs/releases/v2.4.0.md)。

## v2.3.2 — 2026-12-27

将“每个角色的工作状态必须持续保存、最新检查点必须可定位和读取、不得依赖旧会话内部记忆”纳入全局强制原则。
详见 [docs/releases/v2.3.2.md](docs/releases/v2.3.2.md)。

## v2.3.1 — 2026-12-27

修复会话交接检查点没有进入角色启动与状态恢复必读链路的问题。
详见 [docs/releases/v2.3.1.md](docs/releases/v2.3.1.md)。

## v2.3 — 2026-12-27

初始版本：多 Agent 文件驱动项目协作框架 v2.3。