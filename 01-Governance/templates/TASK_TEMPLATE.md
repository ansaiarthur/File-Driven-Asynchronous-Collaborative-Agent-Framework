---
task_id: "[role_id]-Task-XXXX"    # 完整 task_id：创建时负责人完整 role_id + -Task- + 角色内4位零填充序号（如 dev-a-Task-0003）；必须等于文件名去掉 .md
task_type: EXECUTION    # EXECUTION（普通执行任务）或 REVIEW（第二级独立审查任务）；旧卡未写时默认 EXECUTION
review_of_task: null    # task_type=EXECUTION 时保持 null；task_type=REVIEW 时必填被审执行任务完整 task_id（如 dev-a-Task-0001）
review_of_attempt: null    # task_type=EXECUTION 时保持 null；task_type=REVIEW 时填被审 attempt 整数（如 1）
title: "[任务标题]"
created_by: PM
assigned_role: "[role-id]"    # 当前负责人完整角色 ID；task_type=REVIEW 时填审查者角色 ID（审查卡 task_id 前缀在创建时按审查者 role_id 取号）
status: INBOX
priority: P2
risk_level: LOW
created_at: "[ISO-8601]"
updated_at: "[ISO-8601]"
attempt: 1
review_mode: INDEPENDENT_ROLE
reviewer_role: "[review-role-id]"    # task_type=EXECUTION 时为指定审查者；task_type=REVIEW 时可填与 assigned_role 相同的审查角色
reviewer: "[review-role-id 或 PM]"
dependencies: []    # task_type=REVIEW 时必须包含 review_of_task 的完整 task_id；其他前置任务也写完整 task_id
related_requirements: []
related_documents: []
implementation_paths: []
---

<!--
命名与关联速查（详见 01-Governance/protocols/TASK_PROTOCOL.md §1）：
1. 新任务 task_id = <role_id>-Task-NNNN：role_id 为 ACTIVE_ROLES.md 完整角色 ID（禁止简称），Task 大小写固定，序号为该角色独立序列（0001 起，取消不回收、改派不改 task_id）。
2. 审查任务（task_type: REVIEW）由 PM 放入审查者角色 tasks/inbox/，其 task_id 用“审查者角色”的前缀与序号（不沿用被审任务序号），review_of_task 填被审任务完整 ID，dependencies 含 review_of_task。
3. 下方尖括号占位仅为说明，实际填值时替换为真实值、不要保留尖括号或方括号占位。
-->

# [role_id]-Task-XXXX：[任务标题]

## 1. 背景与目标

`[为什么做、希望达到什么结果]`

## 2. 范围

### 包含
- `[范围]`

### 不包含
- `[明确禁止/不在本任务范围]`

## 3. 输入与依赖

- 前置任务：`[前置任务的完整 task_id，多个用逗号分隔；无则写 NONE]`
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
- [ ] 报告与自检中的执行/目标环境事实来自本次实测（有命令、时间和证据路径）；引用历史快照处已明确标注来源与采集时间，未冒充本次实测。
- [ ] 定稿交付 commit 前已完成外部输入与定向通知刷新（核查记录见 §11/日志）；“本任务未处理”与“当前仍未解决”已严格区分，未决事项与最新权威记录一致。

## 8. 第二级审查配置

<!-- task_type=EXECUTION 时填写本节并关联审查任务；task_type=REVIEW 时本节写明被审任务 ID、审查依据与审查报告目标路径，模式可写 REVIEW_TASK（或沿用项目约定值）。 -->
- 关联审查任务 `task_id`：`[完整审查任务 task_id；PM 创建审查卡后回填，未建卡时写 NONE]`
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
- 环境实测来源与采集时间：
- 提交前新鲜度核查记录（时间、下界、命中文件/通知、结论、记录路径）：

## 12. 第二级审查结果（由审查者填写或链接报告）

- 审查任务 `task_id`：`[完整审查任务 task_id 或 NONE]`
- 审查报告：`[路径]`
- 结论：`PENDING / PASS / FAIL / BLOCKED`

## 13. 最终关闭记录（仅 PM/授权验收人填写）

- 最终状态：`[DONE/CANCELED]`
- 关闭人/时间：
- 审查报告和交付版本核对：
- 关联事件 ID：
