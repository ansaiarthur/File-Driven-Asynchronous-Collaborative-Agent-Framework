# 维护日志（MAINTENANCE_LOG）

只记录框架仓库维护过程中的事实：日期、改了什么、为什么、对应提交、下一步。不贴聊天记录，不重复 `CHANGELOG.md` 的版本详细内容。

## 2026-12-28

- 新建根目录 `docs/`（框架仓库自用，不随模板复制）；将根目录 `CHANGELOG-v2.3.1.md`、`CHANGELOG-v2.3.2.md` 移到 `docs/releases/v2.3.1.md`、`docs/releases/v2.3.2.md`。
- 新增 `CHANGELOG.md`（版本总索引）、`docs/FEATURES.md`（功能总览）、`docs/MAINTENANCE.md`（维护手册）、本文件。
- 更新 `README.md` 文档地图（区分“模板内容”和“框架仓库自用文档”）。
- 更新 `MANIFEST.md`：只列模板文件，修正数量 89 → 88，补上此前漏掉的 `框架整体运作图.png`。
- 用户决定：不建 ADR 目录；暂不建 ROADMAP。
- 待办：等用户同意后把 `main` 推到 GitHub（当前本地领先远端 2 个提交，含 v2.3.2 与本次整理）。

## 2026-12-27

- 提交 `27a922b`：初始化 Agent-Project-Framework v2.3 仓库。
- 提交 `268b92f`：添加框架整体运作图。
- 提交 `ad148c0`：升级 v2.3.2（新增检查点与状态持久化强制原则），同时包含 v2.3.1、v2.3.2 更新说明。
- 状态：v2.3.2 提交尚未推送到 GitHub。