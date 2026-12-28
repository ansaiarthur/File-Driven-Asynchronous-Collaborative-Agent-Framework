---
event_id: EVT-BLOCKED-YYYYMMDD-0001
event_type: TASK_BLOCKED
task_id: "[完整task_id]"    # 被阻塞任务的完整 task_id，如 dev-a-Task-0003（不要只写后4位序号）
from_role: "[role-id]"
attempt: 1
created_at: "[ISO-8601]"
related_notice_id: null    # 若阻塞由 PM 定向通知引起，填对应 NTC-...；否则保持 null
---

# 阻塞报告

- 当前任务状态：BLOCKED
- 阻塞类别：`DEPENDENCY / DECISION / ACCESS / ENVIRONMENT / EXTERNAL / OTHER`
- 阻塞事实：`[具体事实，不写推测为事实]`
- 影响范围：`[进度/交付/风险]`
- 已尝试措施：`[措施及结果]`
- 需要谁采取什么动作：`[角色或用户 + 明确动作]`
- 相关路径/日志：`[链接；若由定向通知引起，同时列出通知文件路径与 source_refs 中的权威文件路径]`
- 建议下一步：`[建议]`
