# 本角色当前状态

> 本文件是结构化导航快照，不是聊天总结，也不替代任务文件、审查报告或正式项目知识。
> 
> **每个角色的工作状态必须持续保存，最新检查点必须能够被新会话明确定位和读取。任何角色不得依赖旧会话的内部记忆恢复工作。**

## 快照元数据

- role_id：`[role-id]`
- state_version：`0`
- updated_at：`[ISO 8601，含时区]`
- role_status：`ACTIVE`

## 最新会话检查点

- latest_checkpoint_id：`[尚无则 NONE]`
- latest_checkpoint_path：`[尚无则留空；有则填写相对于工作区根目录的路径，如 01-Governance/project-roles/[role-id]/handoffs/...]`
- checkpoint_created_at：`[时间或 NONE]`
- checkpoint_reason：`[milestone / context-pressure / session-handoff / task-transition / other]`

新会话必须读取该路径指向的最新有效检查点，并与活动任务和正式资料核对；不得依赖旧会话内部记忆。同一会话发生可识别的上下文压缩或上下文缺失时，也必须重读最新检查点和当前任务后再继续。检查点不取代任务文件中的 status。

## 当前活动任务

- `[TASK-ID / status / task file path / 当前具体步骤]`

## 最近完成的里程碑

- `[事项 / 交付物路径 / 相关提交或报告]`

## 当前约束与重要上下文

- `[仍然有效的任务约束；引用权威文件，不复制整份基准]`

## 相关权威文件

- 当前任务：`[路径]`
- 项目知识/接口/决策：`[路径]`
- 最近检查点：`[与上方 latest_checkpoint_path 一致]`
