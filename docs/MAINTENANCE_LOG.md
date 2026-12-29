# 维护日志（MAINTENANCE_LOG）

只记录框架仓库维护过程中的事实：日期、改了什么、为什么、对应提交、下一步。不贴聊天记录，不重复 `CHANGELOG.md` 的版本详细内容。

## 2026-12-30

- 发布状态核实与更正：本地 `main` 与 `origin/main` 均指向 `a3ca85e`，远端标签 `v2.5.0` → `a3ca85e`、`v2.4.0` → `5a8c303`、`v2.3.2` → `dbd361f`。v2.3.2、v2.4.0、v2.5.0 均已推送至 GitHub 并打 tag；下方 2026-12-27/28/29 中“未推送 / 仅本地 commit / 不打 tag”等表述为当时状态，已过时，当前发布状态以本段为准。

## 2026-12-29

- v2.5.0（已推送 GitHub 并打 tag `v2.5.0`，见顶部 2026-12-30 记录）：根据用户在存量项目中发现的两个实际协作问题修订框架规则——① PM 关单/派单后未同步执行角色与审查角色 `state/` 三件套（`CURRENT_STATE.md`/`NEXT_ACTIONS.md`/`OPEN_ISSUES.md`），且角色提交审查后会话已休眠不会自行醒来同步；② 全项目共用一个任务流水号导致审查任务与被审执行任务编号跳号混乱、审查关系字段未入模板。
- 版本号按 `docs/MAINTENANCE.md` §3“新增或修改规则、协议、模板结构：次版本号 +1”定为 `v2.5.0`（由 `v2.4.0` 升级；同时避免覆盖已被外部项目迁移记录引用的 `v2.4.0` 提交内容）。
- 新增规则：任务 ID 改为 `<role_id>-Task-NNNN`（完整角色 ID 前缀、`Task` 固定大小写、每角色独立顺序编号、取消不回收、改派不改 `task_id`）；审查卡用审查者自己的前缀与序号，模板与协议正式定义 `task_type`、`review_of_task`、`review_of_attempt` 与事件/报告 `review_task_id`；确立 PM 在派单/关单（含执行者与审查者两边）/退回 `REWORK`/取消/改派时必须同步受影响角色 `state/` 三件套行政条目的职责与有限写权限（保留 `latest_checkpoint_path` 与通知游标、不关角色技术未决项、原子写与选择性 Git 暂存），以及新会话按“任务卡 `status`+目录 > `state/` > 旧检查点状态描述”权威顺序恢复和角色自愈核对规则。
- 修改 29 个随模板分发的现有协议/规则/模板文件（`01-Governance/` 内 28 个 + 根 `AGENTS.md`）及 `README.md`（共 30 个文件在 `MANIFEST.md` 93 项内），未增删模板文件，`MANIFEST.md` 保持 93 项不变；同步更新 `CHANGELOG.md`、`docs/FEATURES.md`、`docs/MAINTENANCE_LOG.md`，新建 `docs/releases/v2.5.0.md`（合计 33 改 + 1 增 = 34 个文件变动）。
- 本次只修改源框架仓库，未修改任何存量项目工作区文件；存量项目的落地执行提示词另行交付给仓库所有者决定何时交给对应 PM 执行。
- 提交 `b3f6c2d`（完整 SHA `b3f6c2d7a70f924ce6cce2a8dc0612dd3f5c33b8`）：升级至 v2.5.0，固化角色前缀任务 ID、显式审查关联与 PM 对角色 state 三件套的行政同步规则；后续已推送至 `origin/main` 并打 tag `v2.5.0`（`a3ca85e`，见顶部 2026-12-30 记录）。

## 2026-12-28

- 新建根目录 `docs/`（框架仓库自用，不随模板复制）；将根目录 `CHANGELOG-v2.3.1.md`、`CHANGELOG-v2.3.2.md` 移到 `docs/releases/v2.3.1.md`、`docs/releases/v2.3.2.md`。
- 新增 `CHANGELOG.md`（版本总索引）、`docs/FEATURES.md`（功能总览）、`docs/MAINTENANCE.md`（维护手册）、本文件。
- 更新 `README.md` 文档地图（区分“模板内容”和“框架仓库自用文档”）。
- 更新 `MANIFEST.md`：只列模板文件，修正数量 89 → 88，补上此前漏掉的 `框架整体运作图.png`。
- 用户决定：不建 ADR 目录；暂不建 ROADMAP。
- 待办：等用户同意后把 `main` 推到 GitHub（当前本地领先远端 2 个提交，含 v2.3.2 与本次整理）。
- v2.4.0：新增提交前环境实测来源与外部输入新鲜度闸门、PM 定向通知（Outbox Notices）、`EVENT_CORRECTION` 与澄清收件目录（动因：实际使用中发现执行者把上游旧环境快照与旧未决项写进冻结交付和回执，虽被下游拦截但产生额外勘误成本）。
- 模板侧修改 18 个现有规则/协议/模板文件、新增 5 个模板文件（`PM/outbox/notices/README.md`、`PM/inbox/clarifications/new/README.md`、`PM/inbox/clarifications/processed/README.md`、`templates/ROLE_NOTICE_TEMPLATE.md`、`templates/EVENT_CORRECTION_TEMPLATE.md`），并同步更新 `MANIFEST.md`（88 → 93，以脚本核对实际文件数为准）。
- 修正 `docs/MAINTENANCE.md` 中两处已失效的 `$repo` 路径（旧路径含多余的 `DSH` 目录层级与 `-v2.3` 后缀，实测不存在），改为当前源仓库路径 `E:\Own projects\多Agent协作开发模式方案\Agent-Project-Framework`；同时更新该手册中 git 可执行文件路径说明。
- 核实事实（不改上方第 12 行旧记录）：本次升级前预检时，当前本地 `main` 与本地 `origin/main` 跟踪引用均指向 `dbd361f`（当时本地未领先该跟踪引用，工作区干净）；此前日志中“待推送、本地领先远端 2 个提交”的状态已发生变化。当时按用户指令，`v2.4.0` 仅本地 commit，未 push、未打本地 tag；后续已推送至 GitHub 并打 tag `v2.4.0`（`5a8c303`，见顶部 2026-12-30 记录）。
- 提交 `113d601`：升级框架至 v2.4.0（提交前新鲜度与环境实测来源闸门、PM 定向通知、`EVENT_CORRECTION` 与澄清通道）。

## 2026-12-27

- 提交 `27a922b`：初始化 Agent-Project-Framework v2.3 仓库。
- 提交 `268b92f`：添加框架整体运作图。
- 提交 `ad148c0`：升级 v2.3.2（新增检查点与状态持久化强制原则），同时包含 v2.3.1、v2.3.2 更新说明。
- 状态：v2.3.2 提交当时尚未推送到 GitHub；后续已推送并打 tag（见顶部 2026-12-30 记录）。