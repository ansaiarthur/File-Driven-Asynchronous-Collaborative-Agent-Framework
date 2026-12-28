# new 说明（澄清请求）

接收 `event_type: CLARIFICATION_REQUESTED` 的事件文件（执行角色或审查角色对任务范围、基线冲突、定向通知或决策含义需要 PM 澄清时写入）。

文件命名建议：`YYYYMMDD-HHMMSS-<EVENT-ID>.md`。必须包含唯一 `event_id`、`task_id`（关联任务）、`from_role`、`attempt`、`created_at`，正文写明冲突点、已查权威文件路径、已暂停的受影响动作和需要 PM 决策的问题。若涉及某条定向通知，在 frontmatter `related_notice_id` 中填写 `NTC-...`。

发送后不得修改本目录中的原文件；补充或更正请发送新事件。
