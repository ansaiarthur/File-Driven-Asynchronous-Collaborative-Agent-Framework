---
task_id: TASK-0000
title: "[任务标题]"
created_by: PM
assigned_role: "[role-id]"
status: INBOX
priority: P2
risk_level: LOW
created_at: "[ISO-8601]"
updated_at: "[ISO-8601]"
attempt: 1
review_mode: INDEPENDENT_ROLE
reviewer_role: "[review-role-id]"
reviewer: "[review-role-id 或 PM]"
dependencies: []
related_requirements: []
related_documents: []
implementation_paths: []
---

# TASK-0000：[任务标题]

## 1. 背景与目标

`[为什么做、希望达到什么结果]`

## 2. 范围

### 包含
- `[范围]`

### 不包含
- `[明确禁止/不在本任务范围]`

## 3. 输入与依赖

- 前置任务：`[TASK-ID]`
- 权威需求/设计/接口：`[路径+版本]`
- 需要的环境/权限：`[说明]`

## 4. 具体工作要求

1. `[要求]`

## 5. 交付物

| 交付物 | 目标路径 | 格式/说明 |
|---|---|---|
| `[交付物]` | `02-Implementation/...` 或治理文档路径 | `[格式]` |

## 6. 验收标准

- [ ] AC-1：`[可验证条件]`
- [ ] AC-2：`[可验证条件]`

## 7. 第一级自检

- [ ] 交付物路径存在且可打开。
- [ ] 每项验收标准均已验证。
- [ ] 适用测试/检查已执行，并记录命令和结果。
- [ ] 已知限制、失败和未解决问题如实记录。
- [ ] Git 分支/commit 或交付版本已记录。

## 8. 第二级审查配置

- 模式：`INDEPENDENT_ROLE` / `PM_REVIEW`
- 审查者：`[role-id 或 PM]`
- 审查重点：`[专业检查范围]`
- 必须证据：`[测试、截图、差异、报告等]`
- 高风险人工审批：`[如适用]`

## 9. 变更边界

`[不得擅自改变的基准、接口、数据结构或范围；变更需走 RFC]`

## 10. 执行记录

| 时间 | 状态 | 执行者 | 说明/链接 |
|---|---|---|---|
| `[时间]` | INBOX | PM | 已下发 |

## 11. 自检结果（由执行者填写）

- 结果：`NOT_STARTED / PASS / FAIL / BLOCKED`
- 命令与结果：
- 证据路径：
- 已知问题：
- 实际交付物：
- Git 仓库/分支/commit：

## 12. 第二级审查结果（由审查者填写或链接报告）

- 审查报告：`[路径]`
- 结论：`PENDING / PASS / FAIL / BLOCKED`

## 13. 最终关闭记录（仅 PM/授权验收人填写）

- 最终状态：`[DONE/CANCELED]`
- 关闭人/时间：
- 审查报告和交付版本核对：
- 关联事件 ID：
