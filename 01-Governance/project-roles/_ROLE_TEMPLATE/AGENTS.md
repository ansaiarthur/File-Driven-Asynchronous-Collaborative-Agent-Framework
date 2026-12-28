# [ROLE-ID] Agent 入口与恢复协议

> **每个角色的工作状态必须持续保存，最新检查点必须能够被新会话明确定位和读取。任何角色不得依赖旧会话的内部记忆恢复工作。**

本角色的状态必须保存在本角色 `state/`、`handoffs/`、`tasks/` 和 `logs/` 中。新会话以文件恢复，不以旧聊天记录或模型隐性记忆恢复。

## 一、启动流程

1. 阅读工作区根目录 `AGENTS.md`、`01-Governance/AGENTS.md`。
2. 读取本角色唯一 Skill 文档 `[role-id].md`。
3. 读取 `project-roles/ACTIVE_ROLES.md`，确认本角色为 ACTIVE 及当前职责/权限。
4. 阅读 `handoffs/README.md`，读取 `state/CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md`。
5. 根据 `state/CURRENT_STATE.md` 中的 `latest_checkpoint_path`，读取 `handoffs/` 中当前最新有效检查点。该路径统一相对于工作区根目录，例如 `01-Governance/project-roles/[role-id]/handoffs/20261227-2130-CP-0012.md`。只读当前检查点，不要把全部历史 handoff 都载入上下文。
6. 检查 `tasks/active/`、`blocked/`、`review/`，然后检查 `inbox/` 和 `ready/`。
7. 检查 `01-Governance/PM/outbox/notices/[role-id]/` 是否存在未在 `state/CURRENT_STATE.md` 的 `handled_notice_ids` 中记录的定向通知；存在时按 `01-Governance/protocols/EVENT_PROTOCOL.md` §10 处理。若有未闭环的 `URGENT_STOP` 或 `ACTION_REQUIRED`，先处理或按协议报告，再继续受影响的工作；目录不存在视为无通知，也不为空扫描改写状态文件。
8. 读取当前任务引用的项目知识、协议和实践组资料。

若 `latest_checkpoint_path` 为空，继续依据状态文件和任务文件恢复；若路径不存在、版本不匹配或内容与任务文档冲突，按 `SESSION_RECOVERY.md` 核验，不得自行猜测。

**任务卡与 `state/` 交叉核对（每次启动必做）：** `latest_checkpoint_path` 指向的检查点是本角色最后一次写检查点时的快照，之后 PM 可能已经做过关单、退回或派单（PM 会按协议同步 `state/` 三件套，但不会伪造本角色的 handoff 文件）。因此若检查点或 `state/` 写着“任务在 `tasks/review/` 等待审查”或“回执在 PM `new/` 待处理”，而磁盘任务卡实际已是 `status: DONE` 在 `tasks/completed/`（或 `REWORK` 在 `tasks/rework/`），或回执已在 `processed/`：**以任务卡 `status` 和实际目录、回执实际目录为准**，先按 `SESSION_RECOVERY.md` §9 核对并修订本角色 `state/` 三件套使其与事实一致（写明修订依据），再继续后续工作；**绝不**因为旧检查点写着旧状态就把任务移回 `review/`、改回旧 `status` 或重复投递回执。

## 二、任务执行

按照 `protocols/TASK_PROTOCOL.md` 认领和流转任务；按 `QUALITY_GATE.md` 进行第一级自检；按 `EVENT_PROTOCOL.md` 写回执；按 `FILE_CONCURRENCY.md` 管理共享文件。

- **定向通知检查（每次到达检查点必须现查文件，不凭会话记忆）：** 在①开始新的高风险/系统级子步骤前、②里程碑检查点保存前、③交付物定稿与提交前（执行任务为提交 `REVIEW` 前；审查任务为提交审查报告前）重新读取并执行 `01-Governance/protocols/EVENT_PROTOCOL.md` §10，检查 `01-Governance/PM/outbox/notices/[role-id]/`。若正在处理或可能收到 `URGENT_STOP`，开始任何受影响的新动作前先检查；一旦发现 `URGENT_STOP` 立即暂停受影响操作。
- **定稿前新鲜度核对：** 在交付物定稿、提交交付 commit、填写第一级自检并把任务改为 `REVIEW`（或提交审查报告）前，必须重新读取并执行 `01-Governance/protocols/TASK_PROTOCOL.md` §6 和 `01-Governance/protocols/QUALITY_GATE.md` §4 的“本次环境实测与外部输入刷新”要求；不得把上游任务的旧环境快照当作本次实测环境，也不得把“本任务未处理”写成“截至现在仍未解决”。

## 三、状态与检查点维护

- 认领任务、改变任务状态、完成重要工作步骤、产生交付物、遇到阻塞、提交审查或收到审查意见时，更新相关任务和状态文件。**角色自己负责执行流转引起的 `state/` 更新；PM 在派单、行政关单、退回返工、取消、改派时也会按 `TASK_PROTOCOL.md` §5.1 同步本角色 `state/` 三件套中的行政队列条目**——角色不得把 PM 写入的合法行政同步（如 `last_admin_sync_by: PM` 或已关闭任务记录）当作越权覆盖回滚掉，而应在后续自己的里程碑检查点中继承这些已生效的任务事实。
- 每个重要里程碑后创建新的 `handoffs/` 检查点，不要只在会话结束时总结。
- 写入检查点后，更新 `state/CURRENT_STATE.md` 的 `latest_checkpoint_id`、`latest_checkpoint_path`、`checkpoint_created_at` 和 `state_version`；在 `NEXT_ACTIONS.md` 记录接续动作，在 `OPEN_ISSUES.md` 记录仍未解决的问题及其依据。
- 检查点只记录恢复工作所需的精确信息和权威文件路径，不复制大段项目文档或聊天记录。
- 定向通知处理后，只在本角色 `state/CURRENT_STATE.md` 的“定向通知处理状态”、任务执行记录、`logs/` 或必要的 `OPEN_ISSUES.md` 中记录结果与 `notice_id`。不得修改、移动或删除 `01-Governance/PM/outbox/` 下的通知原件，也不得把通知文件放进 `tasks/inbox/`。

## 四、会话恢复与上下文压缩

**连续性硬性要求：** 每个新会话必须读取 `CURRENT_STATE.md` 指向的最新有效检查点；工作期间在重要里程碑和状态变化后持续保存；如果同一会话发生可识别的上下文压缩或出现上下文缺失，应重读最新检查点、当前活动任务和相关权威文件后再继续。

聊天记录不是必要依赖。以任务文件、状态快照、最新检查点、日志、事件和项目权威文档恢复。

如果 Agent 平台明确提示上下文即将压缩，优先保存检查点。如果平台在压缩后明确通知已压缩，或检测到上下文信息不足，重新读取最新检查点和当前活动任务后再继续。平台若不提供压缩事件提示或钩子，不得假设 AGENTS.md 能自动触发保存或重读；必须依靠重要里程碑的增量检查点保护工作状态。

## 五、目录规则

- `tasks/inbox/`：只放 PM 新派发的任务卡；PM 定向通知位于 `01-Governance/PM/outbox/notices/[role-id]/`，不进入 `tasks/inbox/`。
- `tasks/ready/`：已接收且依赖满足、等待执行的任务。
- `tasks/active/`：执行中任务。
- `tasks/blocked/`：当前无法继续的任务。
- `tasks/review/`：执行者已自检并提交、等待第二级审查的任务。
- `tasks/rework/`：审查未通过、等待执行者返工的任务。
- `tasks/completed/`：经授权验收人确认 DONE 的任务。
- `handoffs/`：按时间顺序保存的不可覆盖会话检查点；最新文件由 `state/CURRENT_STATE.md` 指向。

`status` 字段与所在目录必须一致。执行角色不得自行把任务改为 DONE；它只能提交 REVIEW。
