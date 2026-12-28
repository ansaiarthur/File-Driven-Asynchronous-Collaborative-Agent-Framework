# 多 Agent 文件驱动项目协作框架 V2.5.0

> **核心原则：角色可以替换，会话可以销毁，模型可以更换，但项目的工作状态不能依赖它们而消失。**
> 
> **每个角色的工作状态必须持续保存，最新检查点必须能够被新会话明确定位和读取。任何角色不得依赖旧会话的内部记忆恢复工作。**

## 1. 框架定位

本框架用于组织多个不同 Agent 会话，通过共享本地文件、任务文档、事件回执和版本控制进行异步协作。它是项目治理与协作框架，不是项目源代码本体。

一个工作区分为两个并行空间：

- `01-Governance/`：角色组。保存角色定义、项目知识、需求、任务、决策、回执、审查报告、状态和协作协议。
- `02-Implementation/`：实践组。保存实际源代码、测试、构建配置、部署脚本、设计交付物等产品实现文件。

角色组管理“做什么、谁来做、依据是什么、进度如何、结果是否通过”；实践组保存“实际做出来的东西”。

## 2. V2.3 本次关键决策

1. **项目角色动态定制**：PM 先分析项目，再决定专业角色的数量、名称、职责和协作关系。任何示例角色都不是所有项目的固定配置。
2. **PM 是固定协调核心**：每个项目有一个 PM 角色，负责需求治理、角色规划、任务分发、进度协调、回执处理和项目状态维护。
3. **两重质量验证**：第一级由任务执行角色自检；第二级由独立专业审查角色审查。低风险、小规模项目经 PM 判断可以不建立独立审查角色，此时由 PM 承担第二级审查。PM 的行政关闭动作不是额外的第三级质量审查。
4. **异步文件回执**：执行角色不需要向 PM 会话实时发送消息，而是把提交通知、审查结果和阻塞报告写入 PM 文件收件箱。
5. **人工触发为默认调度方式**：PM 不需要常驻轮询。用户可在合适时机要求 PM 检查收件箱；未来可增加文件监听器和 Agent 启动接口。
6. **任务状态和文件夹双向一致**：任务文档内的 `status` 是任务状态的权威字段；文件夹是队列视图。状态变化时必须同步更新字段和移动文件。
7. **工作成果归属实践组**：源代码、测试、设计和部署产物放在实践组；角色组保存任务文件、日志、回执、审查证据索引和决策。
8. **角色组和实践组都建议使用 Git**：两个空间生命周期和权限不同，默认使用两个独立 Git 仓库。

## 3. 推荐工作区目录

```text
Project-Workspace/
├── AGENTS.md
├── 01-Governance/                 # 建议独立 Git 仓库
│   ├── AGENTS.md
│   ├── PM/
│   ├── knowledge/
│   ├── project-roles/             # 本项目实际启用的动态角色
│   ├── role-catalog/              # 可选的通用角色模板库
│   ├── ideas/
│   ├── changes/
│   ├── reviews/                   # 项目级审查记录索引（如需）
│   ├── registry/
│   ├── protocols/
│   └── templates/
└── 02-Implementation/            # 建议独立 Git 仓库
    ├── AGENTS.md
    ├── src/
    ├── tests/
    ├── docs/
    ├── config/
    ├── scripts/
    └── README.md
```

## 4. 从零启动项目

1. 复制本框架目录，建立项目工作区。
2. 填写 `01-Governance/knowledge/PROJECT_BRIEF.md`、`PRODUCT_VISION.md` 和初始需求。
3. 启动 PM：先读取根目录 `AGENTS.md`、治理组 `AGENTS.md`、PM `AGENTS.md` 和 `pm.md`。
4. PM 评估项目范围、复杂度、风险与交付路径，提出动态角色规划。
5. PM 建立 `project-roles/ACTIVE_ROLES.md`，创建必要角色文件夹和每个角色唯一的 Skill 文档。
6. PM 与用户确认角色规划及需要审批的项目基准。
7. PM 将任务文档放入对应角色的 `tasks/inbox/`。
8. 用户启动对应角色 Agent；Agent 按协议认领、执行、自检、提交回执。
9. PM 人工触发检查收件箱，分派独立审查，处理审查结果并关闭任务。

## 5. 关键操作口令

### 启动/接管任意角色

```text
请接管本项目中的【角色ID】角色。
项目工作区路径：【本地路径】。
请先读取项目根目录 AGENTS.md，再读取 01-Governance/AGENTS.md、该角色目录的 AGENTS.md 和该角色唯一的 Skill 文档。读取 state/CURRENT_STATE.md、NEXT_ACTIONS.md、OPEN_ISSUES.md，并根据 CURRENT_STATE.md 中的 latest_checkpoint_path 读取 handoffs/ 中最新有效检查点；不要批量读取全部历史 handoffs。严格执行会话恢复协议，并核对当前任务文件和权威项目资料，并检查 01-Governance/PM/outbox/notices/【角色ID】/ 中未处理的定向通知（若目录不存在则跳过）。不要依赖其他会话的聊天记忆。恢复后向我报告状态版本、最新检查点、当前任务、最后完成步骤、下一步行动、未处理定向通知、未解决问题和发现的冲突，然后等待指示。
```

### 要求 PM 检查所有回执

```text
请按 EVENT_PROTOCOL.md 检查 PM 收件箱中的新任务提交通知、审查结果、阻塞报告以及 clarifications 中的澄清请求；对 task-submissions 和 review-results 中的文件先按 event_type 分流，EVENT_CORRECTION 按更正规则处理、不要新建重复审查任务。对每个事件进行去重、核对关联任务和交付证据，并顺带核对回执未决项与最新 PM 决策是否一致（差异在 ACK 和审查说明中注明，不改原回执），按 QUALITY_GATE.md 处理；需要独立审查的，请向 ACTIVE_ROLES.md 中具备相应审查能力的角色下发审查任务：审查任务 task_id 使用审查者角色自己的 <role_id>-Task-NNNN 前缀与序号并放在审查者 tasks/inbox/，填写 task_type: REVIEW 与 review_of_task（关联被审任务完整 ID）并加入 dependencies。通过后按协议关闭任务；不通过则安排返工。不要把未验收任务标记为 DONE。每次派单、关单、退回返工、取消或改派后，必须按 TASK_PROTOCOL.md §5.1 同步受影响角色（关单含执行者与审查者两边）state/ 下的 CURRENT_STATE.md、NEXT_ACTIONS.md、OPEN_ISSUES.md（保留角色 latest_checkpoint_path 与通知游标、不关闭角色技术未决项），并更新索引、写 PM/logs 同步留痕后再更新 PM 自己的状态与检查点，最后向我汇报结果。
```

### 专业角色完成后

执行角色只需按角色 AGENTS 和协议完成工作并写回执；用户不必在聊天中替它向 PM 转述“任务完成”。用户可以在方便时提醒 PM 检查收件箱。

## 6. 重要边界

- Markdown 协议不会自行唤醒 Agent，也不会自动监听文件。自动化需要本地监听程序、调度器和 Agent 软件可调用的启动接口。
- 如果 Agent 没有本地文件读写权限，必须由用户提供文件或使用支持工作区访问的工具，不能假设它会自动访问目录。
- PM 的任务验收关闭以第二级审查结论为主要专业依据。PM 做的是流程完整性和项目状态关闭，不重复充当第三名技术审查员。
- 对安全、隐私、资金、生产数据、不可逆迁移或合规等高风险事项，不得因为项目小就跳过有能力的独立审查；必要时指定外部人工专家。
- 本模板是通用起点。项目启动后，PM 应按项目实际规模裁剪，不要机械启用全部角色和流程。

## 7. 文档地图

**模板内容（随项目工作区复制）**

- 全局入口：`AGENTS.md`
- PM 职责：`01-Governance/PM/pm.md`
- 动态角色总表：`01-Governance/project-roles/ACTIVE_ROLES.md`
- 两重质量验证：`01-Governance/protocols/QUALITY_GATE.md`
- 任务流转：`01-Governance/protocols/TASK_PROTOCOL.md`
- 文件回执：`01-Governance/protocols/EVENT_PROTOCOL.md`
- 会话接管：`01-Governance/protocols/SESSION_RECOVERY.md`
- 其他协议见 `01-Governance/protocols/`。

**框架仓库自用文档（不随模板复制）**

- 版本更新日志总索引：`CHANGELOG.md`
- 每个版本的详细说明：`docs/releases/`
- 功能总览：`docs/FEATURES.md`
- 维护手册（怎么改、怎么自检、怎么发版）：`docs/MAINTENANCE.md`
- 维护日志（某天改了什么、待办）：`docs/MAINTENANCE_LOG.md`

## 8. V2.3.2 工作状态持续保存原则

- 所有角色（包括 PM）必须持续保存工作状态；完成重要里程碑、任务状态变化、关键文件/交付物修改、决策或阻塞变化后，应及时更新任务、日志、三个状态文件并创建检查点。
- 所有角色启动新会话时，都必须读取 `state/CURRENT_STATE.md` 指向的最新有效 `handoffs/` 检查点。
- 三份状态文件均需引用最新检查点；`CURRENT_STATE.md` 是最新检查点路径的唯一指针来源。
- 检查点采用里程碑式增量保存，不等待上下文快满才写入。
- 任何角色不得依赖旧会话内部记忆恢复工作；任务状态、最后完成步骤、准确停留位置、下一步和未决问题必须在项目文件中可定位。
- 同一会话发生可识别的上下文压缩或上下文缺失时，应重新读取最新检查点、当前任务和必要权威文件后再继续。
- 自动上下文压缩是否能触发保存/重读，取决于 Agent 软件是否提供警告或生命周期钩子；不能仅靠 Markdown 协议保证，故必须采用里程碑式增量保存。

## 9. V2.4.0 提交前新鲜度与 PM 定向通知

- 提交审查前：执行角色必须核实“本次环境”来自本次实测，扫描任务创建后（含认领前后）的外部权威决策与基线变化，更新自己的未决问题后再定稿交付 commit，避免把旧快照写进冻结版本和不可变回执。
- 运行中重大约束变化：PM 更新正式决策和受影响任务卡后，向 `01-Governance/PM/outbox/notices/<角色ID>/` 发布只读定向通知；执行角色在开始高风险步骤前、里程碑保存前和提交前检查（`URGENT_STOP` 需随时先停受影响动作）。
- 通知不是任务：通知不放进 `tasks/inbox/`，接收者在自己的 `state/CURRENT_STATE.md` 记录处理状态；更正已发事件用 `EVENT_CORRECTION`，澄清请求统一进 `01-Governance/PM/inbox/clarifications/`。

## 10. V2.5.0 任务角色前缀命名与 PM 角色状态行政同步

- **任务 ID 规范**：新任务 `task_id` 与文件名统一为 `<role_id>-Task-NNNN`（完整角色 ID 前缀 + 角色内独立递增序号，`Task` 大小写固定）；序号取消不回收，`task_id` 改派负责人时不变。审查任务使用审查者角色自己的前缀和序号，通过 `task_type: REVIEW` 与 `review_of_task` 显式关联被审任务（事件与报告以 `review_task_id` 指向审查任务自身）。详见 `01-Governance/protocols/TASK_PROTOCOL.md` §1。
- **PM 角色状态行政同步**：角色负责自己日常执行流转的 `state/` 更新；PM 在派单、关单（执行卡与审查卡一并关闭时同步执行者与审查者两边）、退回 `REWORK`、取消、改派时，必须同步受影响角色 `state/` 下的 `CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md` 行政队列条目（保留角色 `latest_checkpoint_path` 与通知游标，不关闭角色真实技术未决项）。详见 `TASK_PROTOCOL.md` §5.1 与 `QUALITY_GATE.md` §8。
- **恢复权威顺序**：新会话按“任务卡 `status` + 实际目录（及回执 `new/`/`processed/` 位置） > `state/` 三件套最新内容 > 旧检查点历史任务状态描述”核对；发现 `state/` 滞后先修正本角色三件套，绝不按旧检查点回退任务状态。详见 `SESSION_RECOVERY.md` §4、§9。
