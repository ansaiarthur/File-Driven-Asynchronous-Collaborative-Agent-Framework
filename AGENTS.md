# 项目工作区 Agent 入口

## 1. 适用范围

本文件适用于本项目工作区内的所有 Agent 会话。它是导航入口，不是项目全部知识的副本。

## 2. 工作空间结构

- `01-Governance/`：项目治理、需求、角色、任务、协议、事件和审查记录。
- `02-Implementation/`：实际产品实现与交付物。

## 3. 所有 Agent 的通用启动顺序

1. 阅读本文件。
2. 阅读 `01-Governance/AGENTS.md`。
3. 阅读自己角色目录中的 `AGENTS.md` 和唯一 Skill 文档；PM 角色读取 `01-Governance/PM/AGENTS.md` 与 `pm.md`。
4. 阅读角色 `state/CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md`。
5. 检查自己负责的任务队列，先处理已认领任务，再按优先级处理新任务。
6. 只加载当前任务所引用的项目知识、接口契约、决策和实践组文件，不要无差别读取全部历史。

## 4. 共同强制原则

- 项目文件是跨会话的持久化工作依据；聊天记录不是唯一事实来源。
- 不得把讨论中的想法当作已批准需求。
- 不得擅自覆盖正式需求、技术基准、架构决策或其他角色拥有的文件。
- 不得把“我已完成”当作验收通过；严格执行两重质量验证。
- 所有任务状态变化必须更新任务文档 `status`，并按 `TASK_PROTOCOL.md` 同步移动文件。
- 所有提交、审查、阻塞、重要决策必须形成可追溯文件记录。
- 实际代码和产品交付物写入 `02-Implementation/`；任务、回执、日志和审查报告写入 `01-Governance/`。
- 角色数量和专业分工以 `project-roles/ACTIVE_ROLES.md` 为准；不得假设项目必然拥有某个固定角色。

## 5. 协议入口

按需读取以下协议：

- 任务与状态：`01-Governance/protocols/TASK_PROTOCOL.md`
- 事件与回执：`01-Governance/protocols/EVENT_PROTOCOL.md`
- 两重质量验证：`01-Governance/protocols/QUALITY_GATE.md`
- 会话恢复：`01-Governance/protocols/SESSION_RECOVERY.md`
- 文件并发：`01-Governance/protocols/FILE_CONCURRENCY.md`
- 变更管理：`01-Governance/protocols/CHANGE_CONTROL.md`
- 角色生命周期：`01-Governance/protocols/ROLE_LIFECYCLE.md`
- 文档治理：`01-Governance/protocols/DOCUMENT_CONTROL.md`
- 安全与信任边界：`01-Governance/protocols/SECURITY_AND_TRUST.md`
- 实践组开发流程：`01-Governance/protocols/IMPLEMENTATION_WORKFLOW.md`

## 6. 冲突处理

若任务文件、回执、决策、基准文档之间出现冲突：停止受影响的写操作，记录冲突并通知 PM。不要通过猜测自行选择一个版本。
