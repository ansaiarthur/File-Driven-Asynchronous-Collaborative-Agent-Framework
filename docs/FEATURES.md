# 框架功能总览（FEATURES）

本文件是“现在的框架有什么功能”的入口，**只描述当前状态**，不写历史。功能新增、改名或入口变化时请直接改本表；历史变化写成 `docs/releases/` + `CHANGELOG.md`。

| 功能 | 解决什么问题 | 入口 / 关键文件 | 怎么使用 |
| --- | --- | --- | --- |
| 两空间工作区 | 治理与实现分离，权限和生命周期不同 | `01-Governance/`、`02-Implementation/` | 每个项目工作区按此划分；两空间可各自独立建 Git 仓库 |
| PM 中心制 | 谁拆任务、谁分派、谁关闭任务 | `01-Governance/PM/pm.md`、`PM/AGENTS.md` | 用户启动 PM 会话，按 `EVENT_PROTOCOL.md` 检查收件箱 |
| 动态角色规划 | 不同项目需要不同专业角色 | `01-Governance/project-roles/ACTIVE_ROLES.md`、`_ROLE_TEMPLATE/` | PM 先分析项目，再创建角色目录与唯一 Skill；不要机械启用全部角色 |
| 异步文件回执 | 多个 Agent 会话不互相等待 | `01-Governance/protocols/EVENT_PROTOCOL.md`、`PM/inbox/` | 执行角色把提交通知、审查结果、阻塞报告和澄清请求写入 PM 收件箱对应目录；更正用 `EVENT_CORRECTION` 引用原事件 |
| 提交前新鲜度与环境实测来源 | 防止把上游旧快照/旧未决项写进冻结交付和回执 | `01-Governance/protocols/TASK_PROTOCOL.md` §5–§6、`QUALITY_GATE.md` §4、`TASK_TEMPLATE.md`、`SUBMISSION_RECEIPT_TEMPLATE.md` | 定稿交付 commit 前核对本次实测环境与增量决策/基线变化，严格区分“本任务未做”与“当前未解决” |
| PM 定向通知（Outbox Notices） | 运行中的任务错过 PM 中途写入的安全/范围/停止变更 | `EVENT_PROTOCOL.md` §10、`PM/outbox/notices/`、`ROLE_NOTICE_TEMPLATE.md`、角色 `AGENTS.md` | PM 先落正式依据再发只读通知；角色在启动、高风险子步骤前、里程碑和提交前检查；已读状态记自己 `CURRENT_STATE.md` |
| 事件更正与澄清回执 | 回执错句不能改、更正触发重复派审、澄清无收件目录 | `EVENT_PROTOCOL.md` §2–§6、`PM/inbox/clarifications/`、`EVENT_CORRECTION_TEMPLATE.md` | `EVENT_CORRECTION` 关联原 `event_id` 投对应 `new/`，PM 登记关联但不新建审查；`CLARIFICATION_REQUESTED` 进 `clarifications/new/` |
| 人工触发调度 | 不要求 PM 常驻轮询 | `README.md` §5 操作口令 | 用户在合适时机让 PM 检查收件箱 |
| 任务状态双向一致 | 任务文件与文件夹队列不同步 | `01-Governance/protocols/TASK_PROTOCOL.md`、`project-roles/*/tasks/` | `status` 字段是权威，状态变化同步移动文件 |
| 角色前缀任务 ID 与显式审查关联 | 全项目共用一个流水号导致审查任务与被审任务编号跳号混乱、靠前缀简称或尾号猜关系 | `TASK_PROTOCOL.md` §1、`TASK_TEMPLATE.md`、`TASK_INDEX.md`、`REVIEW_REPORT_TEMPLATE.md`、`EVENT_PROTOCOL.md` | 新任务 `<role_id>-Task-NNNN`（完整角色 ID，序号按角色独立递增、取消不回收，改派不改 `task_id`）；审查卡用审查者前缀序号，以 `task_type: REVIEW` 与 `review_of_task` 关联被审任务 |
| PM 行政同步角色 state 三件套 | PM 关单/派单/退回只移任务卡，角色会话已休眠导致 `state/` 三件套长期失真；权限边界模糊 | `TASK_PROTOCOL.md` §5.1、`QUALITY_GATE.md` §8、`SESSION_RECOVERY.md` §2/§4/§9、`FILE_CONCURRENCY.md` §2、`PM/pm.md` §5、角色 `AGENTS.md` | 角色管日常流转，PM 在派单/关单/退回/取消/改派时强制同步受影响角色三件套行政条目（关单含执行者与审查者两边）；保留角色 `latest_checkpoint_path` 与通知游标、不关技术未决项；新会话按任务卡 `status`+目录权威顺序自愈核对 |
| 两重质量验证 | 防止“自己说完成就算完成” | `01-Governance/protocols/QUALITY_GATE.md` | 执行角色自检 + 独立专业审查；低风险项目由 PM 兼任二级审查 |
| 变更控制（Idea / RFC / ADR / Changelog） | 区分想法、提案、决策与已落地变化 | `01-Governance/protocols/CHANGE_CONTROL.md`、`changes/` | Idea 放 `ideas/`；实质变更走 RFC；重大技术取舍写 ADR；落地后写 changelog |
| 文档治理 | 多份文档互相冲突、失真 | `01-Governance/protocols/DOCUMENT_CONTROL.md` | 单一事实来源；引用不复制；被替代文档标 `DEPRECATED` |
| 会话恢复与检查点 | 上下文压缩、换会话、换模型后任务断档 | `01-Governance/protocols/SESSION_RECOVERY.md`、各角色 `state/` 与 `handoffs/` | 启动读三个状态文件，按 `CURRENT_STATE.md` 的 `latest_checkpoint_path` 读最新检查点（v2.3.1、v2.3.2） |
| 角色模板 | 新建角色时少漏文件 | `01-Governance/project-roles/_ROLE_TEMPLATE/` | 复制模板目录后填写 `role-id.md`、`AGENTS.md` 和唯一 Skill |
| 实践组开发流程 | 代码实现与治理流程脱节 | `01-Governance/protocols/IMPLEMENTATION_WORKFLOW.md`、`02-Implementation/AGENTS.md` | 任务关联代码提交与测试证据 |
| 文件并发控制 | 多角色同时写同一文件 | `01-Governance/protocols/FILE_CONCURRENCY.md` | 单一写入者、认领/锁、Git 版本记录 |
| 安全与信任边界 | 隐私、权限、不可逆操作风险 | `01-Governance/protocols/SECURITY_AND_TRUST.md` | 高风险事项不跳过独立审查 |
| 角色生命周期 | 角色何时启用、暂停、归档 | `01-Governance/protocols/ROLE_LIFECYCLE.md`、`ACTIVE_ROLES.md` | 只有 `ACTIVE` 状态角色可领取新任务 |
| 想法池 | 未评估想法直接变开发指令 | `01-Governance/ideas/` | `inbox → evaluating → accepted/rejected` |
| 注册表与索引 | 任务、事件、决策难追踪 | `01-Governance/registry/` | 维护 `TASK_INDEX.md`、`EVENT_INDEX.md`、`DECISION_INDEX.md` |