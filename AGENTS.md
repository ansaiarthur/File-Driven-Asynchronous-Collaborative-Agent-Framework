# 项目工作区 Agent 入口

## 1. 适用范围

> **每个角色的工作状态必须持续保存，最新检查点必须能够被新会话明确定位和读取。任何角色不得依赖旧会话的内部记忆恢复工作。**

这是本工作区所有角色和所有 Agent 会话必须遵守的基础原则。其具体执行方式以 `01-Governance/protocols/SESSION_RECOVERY.md` 为准。

本文件适用于本项目工作区内的所有 Agent 会话。它是导航入口，不是项目全部知识的副本。

## 2. 工作空间结构

- `01-Governance/`：项目治理、需求、角色、任务、协议、事件和审查记录。
- `02-Implementation/`：实际产品实现与交付物。

## 3. 所有 Agent 的通用启动顺序

1. 阅读本文件。
2. 阅读 `01-Governance/AGENTS.md`。
3. 阅读自己角色目录中的 `AGENTS.md` 和唯一 Skill 文档；PM 读取 `01-Governance/PM/AGENTS.md` 与 `pm.md`。
4. 阅读角色 `state/CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md`。
5. **从 `state/CURRENT_STATE.md` 中找到 `latest_checkpoint_path`，读取该角色 `handoffs/` 中指向的最新有效检查点。该路径统一相对于工作区根目录。**同时阅读 `handoffs/README.md` 了解规则。不得把读取全部历史交接文档作为启动步骤。
6. 检查自己负责的任务队列，先处理已认领任务，再按优先级处理新任务；专业角色同时按自己的 `AGENTS.md` 检查 `01-Governance/PM/outbox/notices/<自己的role_id>/` 中未处理的定向通知（PM 不把该目录当作自己的任务收件箱）。
7. 只加载当前任务所引用的项目知识、接口契约、决策和实践组文件，不要无差别读取全部历史。

若 `latest_checkpoint_path` 为空，表示尚未生成检查点；继续依据状态文件和任务文件恢复。若指向的文件不存在，按 `SESSION_RECOVERY.md` 的异常恢复规则处理，不得静默猜测。

## 4. 共同强制原则

- 项目文件是跨会话的持久化工作依据；聊天记录不是唯一事实来源。
- 不得把讨论中的想法当作已批准需求。
- 不得擅自覆盖正式需求、技术基准、架构决策或其他角色拥有的文件。
- 不得把“我已完成”当作验收通过；严格执行两重质量验证。
- 所有任务状态变化必须更新任务文档 `status`，并按 `TASK_PROTOCOL.md` 同步移动文件。
- 新建任务 `task_id` 与文件名使用 `<role_id>-Task-NNNN`（前缀为创建时负责人完整角色 ID，序号按该角色独立顺序分配且不回收，改派不改 `task_id`）；审查任务使用审查者自己的前缀与序号，并以 `review_of_task` 字段显式关联被审任务，详见 `TASK_PROTOCOL.md` §1。
- 角色 `state/` 三件套由角色本人维护日常流转，并由 PM 在派单、关单、退回返工、取消、改派时按 `TASK_PROTOCOL.md` §5.1 同步受影响行政条目（其他专业角色不得互写 `state/`）；新会话发现 `state/` 或旧检查点与任务卡 `status`/所在目录不一致时，以任务卡 `status` 和目录为准核对修正，不得按旧检查点回退已发生的 PM 行政状态。
- 所有提交、审查、阻塞、重要决策必须形成可追溯文件记录。
- 实际代码和产品交付物写入 `02-Implementation/`；任务、回执、日志和审查报告写入 `01-Governance/`。
- 角色数量和专业分工以 `project-roles/ACTIVE_ROLES.md` 为准；不得假设项目必然拥有某个固定角色。
- **持续保存工作状态：** 每个角色在重要里程碑、任务状态变化、关键文件/交付物变更、决策或阻塞发生后，必须及时更新状态文件并创建检查点；不得把“上下文快满时才生成交接文档”作为唯一保护措施。
- **新会话必须读取最新检查点：** 以角色 `state/CURRENT_STATE.md` 中的 `latest_checkpoint_path` 唯一指针定位并读取最新有效 handoff，再与任务文件和权威资料交叉核对。
- **不得依赖旧会话内部记忆：** 聊天记录和模型隐性记忆只能作为辅助，不能代替落盘状态。
- **交接检查点用于恢复工作连续性，不取代任务文件、正式需求、ADR、审查报告等权威资料。**
- **本次环境与外部输入新鲜度：** 写进交付物、自检、状态和回执的“当前/本次环境”事实必须来自本次任务的实测命令；引用旧任务快照须标明采集时间且不得冒充本次实测。定稿交付 commit 和提交审查前必须核对任务创建后（含认领前后）新增的外部权威决策与通知。
- **PM 定向通知不等于任务卡：** PM 发给专业角色的定向通知放在 `01-Governance/PM/outbox/notices/<role_id>/`，由 PM 单独写入、角色只读；它用于提醒停止、重读任务卡或吸收权威变更，不替代任务卡和正式基线，也绝不放入 `tasks/inbox/`。

## 5. 协议入口

按需读取以下协议：

- 任务与状态：`01-Governance/protocols/TASK_PROTOCOL.md`
- 事件与回执：`01-Governance/protocols/EVENT_PROTOCOL.md`
- 两重质量验证：`01-Governance/protocols/QUALITY_GATE.md`
- 会话恢复与检查点：`01-Governance/protocols/SESSION_RECOVERY.md`
- 文件并发：`01-Governance/protocols/FILE_CONCURRENCY.md`
- 变更管理：`01-Governance/protocols/CHANGE_CONTROL.md`
- 角色生命周期：`01-Governance/protocols/ROLE_LIFECYCLE.md`
- 文档治理：`01-Governance/protocols/DOCUMENT_CONTROL.md`
- 安全与信任边界：`01-Governance/protocols/SECURITY_AND_TRUST.md`
- 实践组开发流程：`01-Governance/protocols/IMPLEMENTATION_WORKFLOW.md`

## 6. 冲突处理

若任务文件、回执、决策、基准文档之间出现冲突：停止受影响的写操作，记录冲突并通知 PM。不要通过猜测自行选择一个版本。
