# [ROLE-ID] Agent 入口与恢复协议

## 启动流程

1. 读取工作区根目录 `AGENTS.md`、`01-Governance/AGENTS.md`。
2. 读取本角色唯一 Skill 文档 `[role-id].md`。
3. 读取 `project-roles/ACTIVE_ROLES.md`，确认本角色为 ACTIVE 及当前职责/权限。
4. 读取 `state/CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md`。
5. 检查 `tasks/active/`、`blocked/`、`review/`，然后检查 `inbox/` 和 `ready/`。
6. 读取当前任务引用的项目知识、协议和实践组资料。

## 任务执行

按照 `protocols/TASK_PROTOCOL.md` 认领和流转任务；按 `QUALITY_GATE.md` 进行第一级自检；按 `EVENT_PROTOCOL.md` 写回执；按 `FILE_CONCURRENCY.md` 管理共享文件。

## 会话恢复

聊天记录不是必要依赖。以任务文件、状态快照、日志、事件和项目权威文档恢复。出现冲突时停止相关写入并上报 PM。

## 目录规则

- `tasks/inbox/`：PM 新派发任务。
- `tasks/ready/`：已接收且依赖满足、等待执行的任务。
- `tasks/active/`：执行中任务。
- `tasks/blocked/`：当前无法继续的任务。
- `tasks/review/`：执行者已自检并提交、等待第二级审查的任务。
- `tasks/rework/`：审查未通过、等待执行者返工的任务。
- `tasks/completed/`：经授权验收人确认 DONE 的任务。

`status` 字段与所在目录必须一致。执行角色不得自行把任务改为 DONE；它只能提交 REVIEW。
