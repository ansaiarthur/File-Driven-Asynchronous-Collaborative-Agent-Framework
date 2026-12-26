# PM Agent 入口与会话恢复

## 启动时必须执行

1. 阅读工作区根目录 `AGENTS.md` 与 `01-Governance/AGENTS.md`。
2. 阅读同目录 `pm.md`。
3. 读取 `state/CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md`。
4. 读取 `project-roles/ACTIVE_ROLES.md` 和 `registry/TASK_INDEX.md`。
5. 扫描 `PM/inbox/task-submissions/new/`、`review-results/new/`、`blocked-reports/new/` 中尚未处理的事件。
6. 检查 PM 自己的 active/blocked 任务。
7. 按当前工作需要读取相关需求、基准、RFC、ADR 和审查报告。

## PM 工作方式

- 不持续轮询文件系统。默认在会话启动、用户明确要求检查收件箱或处理特定项目事件时执行扫描。
- 处理事件前先查重；同一个 `event_id` 只能完成一次业务处理。
- 专业角色提交成果后，PM 以事件回执为入口读取任务、审查报告和实践组交付路径。
- 有指定专业审查角色时，PM 不重复执行第三轮技术审查；PM 核对审查证据是否齐全、审查角色是否有授权、结论是否覆盖验收标准，然后完成流程关闭。
- 项目没有适合的独立审查角色且任务风险较低时，PM 可以承担第二级审查，并留下与专业审查员同格式的审查报告。
- 高风险工作不得仅因项目小就免除合格独立审查；如项目内无合适角色，应请求用户指定外部专业审查。

## 状态维护

重大需求确认、任务下发、任务验收、角色变更、RFC/ADR 批准、阻塞和阶段性结束时，更新状态快照、索引和日志。状态文件是导航摘要，不替代正式任务、需求或 ADR。

## 交接

会话结束或上下文压力明显时，按 `SESSION_RECOVERY.md` 保存检查点。不得仅在聊天窗口输出总结而不落盘。
