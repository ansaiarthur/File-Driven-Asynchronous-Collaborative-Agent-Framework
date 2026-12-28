---
notice_id: NTC-YYYYMMDD-0001
from_role: PM
to_role: "[目标角色的实际 role_id，必须与所在目录名一致]"
level: "ACTION_REQUIRED"
created_at: "[ISO-8601，含时区]"
related_task_ids: []
supersedes_notice_id: null
cancels_notice_id: null
source_refs:
  - "01-Governance/PM/decisions/[对应决策文件名].md"
status: PUBLISHED
---

# PM 定向通知：[简短标题]

> 本通知是提醒角色读取权威依据并执行安全/协调动作的通知信封，不替代任务卡、正式需求或基线。发布后本文件不可修改；更正、替代或撤销请发布新的通知并填写上方 `supersedes_notice_id` 或 `cancels_notice_id`。

## 发生了什么 / 依据是什么

`[客观陈述事实或变更内容；引用上方 source_refs 中的具体章节/条目，不复制大段正文]`

## 需要你立即做什么

- `URGENT_STOP`：立即暂停 `[具体受影响的命令/写入/不可逆操作]`，保持现场安全，不要开始受影响的新动作；按 `EVENT_PROTOCOL.md` §10 回传 `TASK_BLOCKED` 或 `CLARIFICATION_REQUESTED`。在收到后续权威解除指令前不得自行复工。
- `ACTION_REQUIRED`：在开始受影响的新子步骤前，重读以下文件并调整计划：`[更新后的任务卡路径 / 基线路径]`。按下方要求落实或发起澄清。
- `INFO`：阅读并更新本角色相关 `OPEN_ISSUES` 或上下文记录（如适用）。

`[针对本通知的具体行动要求、完成条件或需要回复的问题]`

## 需要重新读取的权威文件

- 任务卡：`[01-Governance/project-roles/<role_id>/tasks/<queue>/<完整task_id>.md 或 无需变更（填完整 task_id 对应路径，不含尖括号占位）]`
- 权威决策/基线/变更：`[与 source_refs 对应的文件及章节]`

## 接收方回执方式（由上方 level 决定，角色按协议执行）

- `URGENT_STOP`：必须向 PM 发送 `TASK_BLOCKED`（`01-Governance/PM/inbox/blocked-reports/new/`）或 `CLARIFICATION_REQUESTED`（`01-Governance/PM/inbox/clarifications/new/`），并在事件中引用本 `notice_id`。
- `ACTION_REQUIRED`：可在权限内直接落实的，记录在本角色 `state/CURRENT_STATE.md`“定向通知处理状态”和任务卡 §10；需要澄清或受阻的，发送 `CLARIFICATION_REQUESTED` 或 `TASK_BLOCKED`。
- `INFO`：不强制回传 PM，在接收角色自己的状态/日志中记录处理结果即可。
