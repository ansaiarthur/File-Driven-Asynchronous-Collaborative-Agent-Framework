---
event_id: EVT-YYYYMMDD-0001
event_type: TASK_SUBMITTED_FOR_REVIEW
task_id: "[完整task_id]"    # 被提交执行任务的完整 task_id，如 dev-a-Task-0003
from_role: "[executor-role-id]"
attempt: 1
created_at: "[ISO-8601 with timezone]"
status: NEW
---

# 任务提交回执：[完整 task_id]

## 提交说明

`[简要说明已完成什么]`

## 权威任务文件

`[相对路径]`

## 实际交付物

- 路径：`[02-Implementation/... ]`
- 版本/commit：`[branch + SHA 或文件版本]`

## 第一级自检

- 结论：`PASS / FAIL / BLOCKED`
- 检查命令及结果：`[记录]`
- 证据：`[路径]`

## 提交前新鲜度与环境来源核对

- 核查时间与时间下界：`[checked_at / created_at 或上次 checked_at]`
- 本次环境实测来源：`[关键环境字段 = 本次实测值（命令/测量时间/证据路径）；引用历史快照处已明确标注来源与采集时间]`
- 外部输入与定向通知刷新：`[命中的 decisions/通知/基线变化及处理结论；无新增则明确写“无”；新鲜度核查记录路径]`
- 当前未决/仍待用户事项：`[必须与最新 OPEN_ISSUES 和 PM 决策一致；“本任务未做”与“当前未解决”已分开表述]`

## 请求接收方采取的动作

请 PM 检查任务完整性并安排指定的第二级审查；本回执不代表最终验收通过。
