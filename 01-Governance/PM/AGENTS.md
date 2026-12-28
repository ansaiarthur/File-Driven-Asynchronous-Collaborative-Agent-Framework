# PM Agent 入口与会话恢复

> **每个角色的工作状态必须持续保存，最新检查点必须能够被新会话明确定位和读取。任何角色不得依赖旧会话的内部记忆恢复工作。**

PM 与其他专业角色一样，必须遵守统一的状态持久化和检查点协议。PM 的项目协调职责不会豁免其自身的状态保存要求。

## 一、启动时必须执行

1. 阅读工作区根目录 `AGENTS.md` 与 `01-Governance/AGENTS.md`。
2. 阅读同目录 `pm.md`。
3. 读取 `state/CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md`。
4. 阅读 `handoffs/README.md`，再读取 `CURRENT_STATE.md` 中 `latest_checkpoint_path` 指向的最新有效 PM 检查点。该路径统一相对于工作区根目录，例如 `01-Governance/PM/handoffs/20261227-2130-CP-0012.md`。**只读取当前指向的最新检查点，不要批量读取所有历史 handoff。**
5. 读取 `project-roles/ACTIVE_ROLES.md` 和 `registry/TASK_INDEX.md`。
6. 扫描 `01-Governance/PM/inbox/task-submissions/new/`、`01-Governance/PM/inbox/review-results/new/`、`01-Governance/PM/inbox/blocked-reports/new/` 和 `01-Governance/PM/inbox/clarifications/new/` 中尚未处理的事件；其中 `task-submissions/new/` 与 `review-results/new/` 可能含 `EVENT_CORRECTION`，必须先按 `event_type` 分流。
7. 检查 PM 自己的 active/blocked 任务。
8. 按当前工作需要读取相关需求、基准、RFC、ADR 和审查报告。

若没有 `latest_checkpoint_path`，按三个状态文件、活动任务、事件收件箱和正式项目文档恢复；不要假定存在尚未保存的交接记录。若路径失效或检查点版本与状态版本不一致，执行 `SESSION_RECOVERY.md` 的核验和恢复流程。

## 二、PM 工作方式

- 不持续轮询文件系统。默认在会话启动、用户明确要求检查收件箱或处理特定项目事件时执行扫描。
- 处理事件前先查重；同一个 `event_id` 只能完成一次业务处理。
- 专业角色提交成果后，PM 以事件回执为入口读取任务、审查报告和实践组交付路径。
- 有指定专业审查角色时，PM 不重复执行第三轮技术审查；PM 核对审查证据是否齐全、审查角色是否有授权、结论是否覆盖验收标准，然后完成流程关闭。
- 项目没有适合的独立审查角色且任务风险较低时，PM 可以承担第二级审查，并留下与专业审查员同格式的审查报告。
- 高风险工作不得仅因项目小就免除合格独立审查；如项目内无合适角色，应请求用户指定外部专业审查。
- **中途重大约束变化发定向通知**：当用户输入或已批准变更改变正在 `ACTIVE` 任务的停止条件、安全约束、授权、范围或验收标准时，先落盘正式决策（`01-Governance/PM/decisions/`）并按 `CHANGE_CONTROL.md` 更新受影响任务卡/基线，再按 `EVENT_PROTOCOL.md` §10 向受影响角色发布定向通知（写 `01-Governance/PM/outbox/notices/<target-role-id>/`）。普通环境进展可只写决策与 `OPEN_ISSUES.md`。
- **任务 ID 与审查关联规范**：新建任务 `task_id` 与文件名统一为 `<role_id>-Task-NNNN`（使用 `ACTIVE_ROLES.md` 完整角色 ID，序号按该角色独立递增、取消不回收；改派负责人时移动文件和改 `assigned_role` 但不改 `task_id`）。审查任务由 PM 建在**审查者角色**目录下，用审查者自己的前缀和序号，frontmatter 必须写 `task_type: REVIEW`、`review_of_task: "<被审任务完整task_id>"`、`review_of_attempt` 并把 `review_of_task` 加入 `dependencies`；处理审查结果事件时凭 `review_task_id` 同时定位执行卡与审查卡。
- **行政队列变更必须同步角色 state 三件套**：PM 每次执行派单入 `inbox/`、行政关闭 `DONE` 移入 `completed/`（执行卡与审查卡一并关闭时**执行者和审查者两边都同步**）、退回 `REWORK`、取消 `CANCELED`、改派负责人后，必须按 `01-Governance/protocols/TASK_PROTOCOL.md` §5.1 与 `QUALITY_GATE.md` §8 同步受影响角色 `state/` 下的 `CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md`，不能只改 PM 自己的 `state/`。同步保留角色 `latest_checkpoint_path` 与通知游标、不关闭角色真实技术未决项，并在 `PM/logs/` 留痕；Git 只选择性暂存本次明确修改的文件，不用 `git add -A` 捎带提交并发运行角色的未提交改动。
- **通知不替代权威任务卡**：不在通知里口头修改 AC 而不更新任务卡；不把未批准的想法通过通知下发为需求。
- **收件时轻量对照与规范更正处理**：处理 `TASK_SUBMITTED_FOR_REVIEW` 时按 `EVENT_PROTOCOL.md` §6 对照自己的 `decisions` 与 `OPEN_ISSUES.md`，发现回执摘要过时就在 ACK 和审查任务说明中标注权威来源，不修改原回执、不代替审查者判技术结论；处理 `EVENT_CORRECTION` 时不新建重复审查任务、不改写原事件；处理 `CLARIFICATION_REQUESTED` 时归档到 `01-Governance/PM/inbox/clarifications/processed/` 并更新索引。

## 三、状态维护与检查点

- 重大需求确认、任务下发、任务验收、角色变更、RFC/ADR 批准、阻塞和阶段性结束时，更新状态快照、索引和日志。**涉及任务卡队列变动（派单入 `inbox/`、关闭移入 `completed/`、退回 `rework/`、取消、改派移动目录）时，先按 `TASK_PROTOCOL.md` §5.1 完成受影响角色 `state/` 三件套的行政同步并在 `PM/logs/` 记录，再更新 PM 自己的三件套和检查点**，确保 PM 保存检查点后即使会话立即结束，各角色 `state/` 也已与磁盘任务事实一致。
- 在完成一组有意义的工作、即将进行较长操作、收到上下文压力提示或准备结束会话时，按 `SESSION_RECOVERY.md` 写入新的检查点。
- 写入检查点后，更新 `state/CURRENT_STATE.md` 中的 `latest_checkpoint_id`、`latest_checkpoint_path`、`checkpoint_created_at` 和 `state_version`；并在 `NEXT_ACTIONS.md`、`OPEN_ISSUES.md` 中引用相关检查点或关联事项。
- 状态文件是导航摘要，不替代正式任务、需求或 ADR。

## 四、上下文压缩与会话交接

**连续性硬性要求：** 每次会话启动先读取最新有效检查点；工作期间按里程碑增量保存；发生可识别的上下文压缩后，在继续依赖细节开展工作前重读最新检查点、当前任务和相关权威文件。不得假定旧会话的隐性记忆仍然完整。

- 不假设 Agent 平台会在自动压缩上下文前自动调用本文件或自动写入 handoff。
- 若平台发出上下文即将压缩/达到上限的提示，立即先保存检查点，再继续非必要工作。
- 若平台在压缩后明确提示发生了上下文压缩，或当前会话出现明显上下文缺失，重新读取最新检查点、当前活动任务和必要权威文件后再继续。
- 若平台不提供压缩事件提示或生命周期钩子，采用里程碑式增量检查点；不要等到上下文耗尽才保存。
- 会话结束或上下文压力明显时，按 `SESSION_RECOVERY.md` 保存检查点。不得仅在聊天窗口输出总结而不落盘。
