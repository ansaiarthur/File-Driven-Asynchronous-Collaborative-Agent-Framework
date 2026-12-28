# 维护日志（MAINTENANCE_LOG）

只记录框架仓库维护过程中的事实：日期、改了什么、为什么、对应提交、下一步。不贴聊天记录，不重复 `CHANGELOG.md` 的版本详细内容。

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
- 核实事实（不改上方第 12 行旧记录）：本次升级前预检时，当前本地 `main` 与本地 `origin/main` 跟踪引用均指向 `dbd361f`（当时本地未领先该跟踪引用，工作区干净）；此前日志中“待推送、本地领先远端 2 个提交”的状态已发生变化。按用户指令，本次 `v2.4.0` 仅本地 commit，不 push、不打本地 tag，是否推送到 GitHub 与发布 tag `v2.4.0` 仍待用户确认。
- 提交 `113d601`：升级框架至 v2.4.0（提交前新鲜度与环境实测来源闸门、PM 定向通知、`EVENT_CORRECTION` 与澄清通道）。

## 2026-12-27

- 提交 `27a922b`：初始化 Agent-Project-Framework v2.3 仓库。
- 提交 `268b92f`：添加框架整体运作图。
- 提交 `ad148c0`：升级 v2.3.2（新增检查点与状态持久化强制原则），同时包含 v2.3.1、v2.3.2 更新说明。
- 状态：v2.3.2 提交尚未推送到 GitHub。