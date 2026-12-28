---
event_id: EVT-YYYYMMDD-0001
event_type: EVENT_CORRECTION
task_id: "[完整task_id]"    # 与被更正原事件的 task_id 保持一致（完整 task_id；历史旧编号卡沿用其原 task_id）
from_role: "[发送角色 role-id]"
attempt: 1
created_at: "[ISO-8601，含时区]"
status: NEW
related_event_id: "EVT-YYYYMMDD-0000"
related_notice_id: null
---

# 事件更正说明：更正 EVT-YYYYMMDD-0000

## 被更正的原事件

- 原 `event_id`：`[与 related_event_id 一致]`
- 原事件位置：`[当前找到的原事件路径，如 01-Governance/PM/inbox/.../processed/...]`
- 原事件类型：`[如 TASK_SUBMITTED_FOR_REVIEW / REVIEW_PASSED / REVIEW_FAILED]`
- 关联任务与交付版本：`[完整 task_id / attempt / commit 或交付版本]`

## 更正原因与范围

`[说明是回执摘要引用了过时状态、文字笔误、后续外部事实变化，还是其他原因；不得把“后来发生的新事实”伪装成“原记录当时写错”]`

## 逐条更正

| 原位置/段落 | 原表述摘要 | 更正后表述 | 权威依据/证据路径与核实时间 | 是否涉及冻结交付物或 AC |
|---|---|---|---|---|
| `[位置]` | `[原文摘要]` | `[更正后内容]` | `[路径 + 时间]` | `是/否 + 说明` |

## 原始记录真实性声明

- 本更正不修改、不删除原事件文件、历史检查点或既有证据中的原始测量记录。
- 若更正数值来自后续补测或补查，已明确标注**补测/补查时间**，未将其写成原执行时刻测得的值。
- 原提交回执中的其他未被本条更正覆盖的内容，按原事件和冻结交付版本理解。

## 请求 PM 采取的动作

请 PM 按 `EVENT_PROTOCOL.md` §6 的 `EVENT_CORRECTION` 规则处理：登记新 `event_id` 与 `related_event_id` 关联、归档本文件并更新 `EVENT_INDEX.md`，**不因此新建重复审查任务、不改写原事件原件**。如关联任务仍在审查中，请将本更正传递给当前审查者；如关联任务已关闭 `DONE`，请记录并报告用户判断是否需走后续变更流程。
