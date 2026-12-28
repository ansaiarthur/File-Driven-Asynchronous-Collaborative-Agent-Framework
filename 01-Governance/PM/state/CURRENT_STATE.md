# PM 当前状态

> 本文件是 PM 的结构化导航快照，不替代任务、需求、正式决策和审查报告。每次重要事件和检查点后更新。
> 
> **每个角色的工作状态必须持续保存，最新检查点必须能够被新会话明确定位和读取。任何角色不得依赖旧会话的内部记忆恢复工作。**

## 快照元数据

- 项目名称：`[填写]`
- state_version：`0`
- updated_at：`[ISO 8601，含时区]`
- 当前阶段：`项目初始化`
- 当前基线版本：`[填写或 TBD]`

## 最新会话检查点

- latest_checkpoint_id：`[尚无则填写 NONE]`
- latest_checkpoint_path：`[尚无则留空；有则填写相对于工作区根目录的路径，如 01-Governance/PM/handoffs/...]`
- checkpoint_created_at：`[时间或 NONE]`
- checkpoint_reason：`[milestone / context-pressure / session-handoff / task-transition / other]`

新 PM 会话启动时，必须读取上面指向的最新有效检查点；不得依赖旧 PM 会话的内部记忆。若同一会话发生可识别的上下文压缩或上下文缺失，也必须重读最新检查点及相关活动任务后再继续。检查点是恢复辅助记录，不取代权威任务、需求和决策文件。不得默认读取全部历史 handoffs。

## 已确认事实

- `[填写已批准的范围、需求和基准链接]`

## 当前里程碑

- `[里程碑 / 状态 / 负责人 / 目标日期]`

## 当前活动任务

- `[完整 task_id / 角色 / 状态 / 任务文件链接]`

## 最近已处理事件

- `[EVENT-ID / 类型 / 处理结果 / 处理时间]`

## 主要风险与阻塞

- `[风险或阻塞 / 影响 / 责任人 / 下一步]`

## 下一步重点

1. `[填写；详细接续步骤见最新检查点和 NEXT_ACTIONS.md]`

## 相关权威文件

- 角色清单：`../project-roles/ACTIVE_ROLES.md`
- 任务索引：`../registry/TASK_INDEX.md`
- 项目简介：`../knowledge/PROJECT_BRIEF.md`
- 历史检查点目录：`../PM/handoffs/`（只按需读取，不批量加载）
