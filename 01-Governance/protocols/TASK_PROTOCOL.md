# TASK_PROTOCOL：任务定义、认领、流转与归档协议

## 1. 任务唯一性

### 1.1 唯一性与权威文件

一个任务只存在一份权威任务文档，初始由 PM 创建并放入负责人目录 `tasks/inbox/`。任务文档内的 `status` 字段是任务状态事实来源；目录是可视队列。禁止复制任务文档到多个队列造成多份权威版本。新建任务必须使用 §1.2 的带角色前缀完整 `task_id`；从旧版本迁移的存量任务按 §1.6 兼容规则处理。

### 1.2 新建任务 ID 格式与字符规范

1. **格式**：`<role_id>-Task-NNNN`（例如 `dev-a-Task-0003`）。
   - `<role_id>`：必须是该任务**创建时负责人角色**在 `project-roles/ACTIVE_ROLES.md` 和 `project-roles/<role_id>/` 目录中登记的完整 kebab-case 角色 ID。禁止用中文角色名、口语简称（例如只写 `Lead`）或自造缩写代替完整 `role_id`。
   - `Task` 段：固定写作首字母大写、其余小写的 `Task`（不要写成 `TASK` 或 `task`）。所有引用、比较和校验均按大小写敏感精确匹配。
   - `NNNN`：至少 4 位十进制零填充序号（`0001` 至 `9999`；超过 `9999` 后自然扩展为 5 位或更多，不截断）。
2. **文件名、标题与 frontmatter 一致**：
   - 任务卡文件名为 `<task_id>.md`，完整相对路径为 `01-Governance/project-roles/<当前负责人role_id>/tasks/<队列目录>/<task_id>.md`。
   - 任务卡一级标题写 `# <task_id>：[任务标题]`（实际填值时不加方括号），frontmatter `task_id` 必须等于文件名去掉 `.md`。
3. **跨文件引用必须用完整 `task_id`**：
   - 认领锁文件名：`state/locks/<完整task_id>.lock.json`（例如 `state/locks/dev-a-Task-0003.lock.json`）。
   - `dependencies`、正文前置任务引用、`TASK_INDEX.md` 第一列、事件 `task_id`、审查报告 `task_id`、Git 分支名和 commit message 中的任务引用，均写完整 `task_id`，不得只写 `0003` 或裸 `Task-0003`。

### 1.3 每角色独立顺序编号与不回收原则

1. **按角色独立计数**：每个角色拥有自己的序号序列，从 `0001` 起按 PM 建卡创建先后依次递增；同一批次为同一角色创建多张卡时按批内顺序连续占号。不同角色的序号互不影响、不需要全局对齐。
2. **序号相同不代表关联**：例如 `dev-a-Task-0003` 与 `reviewer-a-Task-0003` 只是两个角色各自序列里的第 3 个任务，二者没有任何自动派生或审查关系。禁止把“编号相邻”“序号相同”或“尾号一致”当作任务间的执行/审查依赖依据。
3. **终身占号、不回收、不重排**：序号一经分配，即使任务被取消（`CANCELED`）、完成（`DONE`）、移入 `completed/` 或后来改派负责人，也继续占用原序号，绝不分配给后续新任务。`TASK_INDEX.md` 中该角色的任务行只增不删（取消任务保留行并将状态标为 `CANCELED`）。
4. **下一个序号的确定方法**（PM 建卡前执行）：
   - 汇总以下来源中该角色已占用的序号与历史任务记录：① `TASK_INDEX.md` 中创建时归属该角色的全部任务行（含 `DONE`、`CANCELED` 以及 §1.6 保留旧名的历史任务行）；② 磁盘上该角色及其他角色 `tasks/` 下、历史记录中所有以 `<role_id>-Task-` 开头的 `task_id` 数字后缀；③ 若项目做过存量迁移，PM 在迁移记录中确认的该角色已占用序号集合。
   - 纯新项目（全部使用新命名）：`N_next = max(该角色在 TASK_INDEX.md 的累计任务行数, 该角色已出现的 -Task-NNNN 最大数字后缀) + 1`。
   - 含旧编号历史行的迁移项目：先按 §1.6 为旧任务核定“角色内逻辑序号”（按创建时间先后排序，同一秒/同批按原 task_id 字典序），则 `N_next = max(该角色历史任务行数, 该角色历史最大逻辑序号, 该角色已出现的 -Task-NNNN 最大数字后缀) + 1`。
   - 取号后必须检查该 `task_id` 未出现在 `TASK_INDEX.md`、任何 `tasks/` 目录、任何锁文件中，且目标文件路径不存在，才允许写卡。

### 1.4 任务改派与负责人变更时的 ID 稳定性

- `task_id` **一经创建终身不变**：前缀记录的是任务**最初创建时的归属角色**与当时分配的序号，不是“当前负责人”的实时镜像。
- PM 将任务改派给另一角色时：把任务卡文件原子移动到**新负责人**的对应队列目录，修改 frontmatter `assigned_role` 和 `updated_at`，在任务卡 §10 与 `TASK_INDEX.md` 记录改派来源、时间和原因；**不重命名文件、不修改 `task_id`**，并按 §5.1 同步原负责人和新负责人**双方**的 `state/` 三件套。
- 因此，改派后出现“`task_id` 前缀与当前 `assigned_role` 不同”是**合法现象**。启动恢复、静态检查和人工审查不得把“前缀 ≠ 当前 `assigned_role`”误判为命名错误而重命名已存在的任务。

### 1.5 审查任务命名与显式关联（`task_type` / `review_of_task`）

1. **模板字段**（定义在 `01-Governance/templates/TASK_TEMPLATE.md`）：
   - `task_type`：`EXECUTION`（普通执行任务，默认值）或 `REVIEW`（第二级独立审查任务）。旧任务卡未写该字段时一律按 `EXECUTION` 解释。
   - `review_of_task`：普通执行任务填 `null`；`task_type: REVIEW` 时**必填**被审执行任务的完整 `task_id`。
   - `review_of_attempt`：普通任务填 `null`；`task_type: REVIEW` 时填被审任务的 `attempt` 整数（未指定则与被审任务卡当前 `attempt` 一致）。
2. **审查任务的 `task_id` 用审查者自己的前缀与序号**：
   - 审查任务由 PM 创建为一张独立任务卡，放入**审查角色**（`assigned_role` = 审查者角色 ID）的 `01-Governance/project-roles/<审查者role_id>/tasks/inbox/`。
   - 审查任务的 `task_id` 必须按**审查者角色自己的角色序列**取下一个序号生成（例如审查者新建的第 1 张任务卡是 `<审查者role_id>-Task-0001`，后续按该序列依次递增），**绝不使用被审执行任务的序号**，也不为了让审查卡与被审卡编号相邻而插队、跳号或改动其他任务序号。
   - 禁止把审查任务卡放进被审执行者的 `tasks/` 目录，禁止用被审执行者的 `role_id` 作为审查任务的 `task_id` 前缀。
3. **审查卡关联字段与内容约定**：
   - frontmatter：`task_type: REVIEW`、`review_of_task: "<被审任务完整task_id>"`、`review_of_attempt: <被审attempt整数>`；`dependencies` 数组必须包含 `review_of_task` 的完整 `task_id`（可同时含其他前置依赖）；`assigned_role` 为审查者角色 ID；`reviewer_role` / `reviewer` 按项目约定填写审查者角色 ID（`PM_REVIEW` 且无独立审查卡时由 PM 直接留审查报告，不强制另建 `REVIEW` 任务卡，若建卡同样遵循本节规则）。
   - 标题写清对象，例如 `# <审查任务完整task_id>：审查 <被审任务完整task_id>（attempt N）`；§1/§2/§8 写明被审任务卡路径、被审交付 commit/版本、审查依据与审查报告目标路径（`01-Governance/reviews/`）。
   - 双向可追溯：被审执行任务卡 §12 记录审查任务 `task_id`、审查报告路径和结论；审查任务卡 §10/§13 记录被审任务 `task_id`、审查报告路径和结果。`TASK_INDEX.md` 的“被审任务（review_of_task）”列同步填写被审任务完整 `task_id`（普通任务填 `—`）。
4. **审查事件与审查报告的 ID 分工**：
   - 审查者发送 `REVIEW_PASSED` / `REVIEW_FAILED` / `REVIEW_BLOCKED` 事件时：事件 `task_id` 填**被审执行任务完整 `task_id`**，`review_task_id` 填**审查任务自身的完整 `task_id`**，`review_report` 填审查报告路径。
   - 审查报告 frontmatter `task_id` 填**被审执行任务完整 `task_id`**，`review_task_id` 填**审查任务自身的完整 `task_id`**。PM 处理审查结果时凭 `review_task_id`（或审查任务卡 §12 回写）同时定位执行卡与审查卡，确保关闭/退回时不漏改、不关错。
5. **审查任务自身的状态流转**：审查者按 `TASK_PROTOCOL.md` 认领审查卡（`ACTIVE`），完成独立审查后投递审查结果事件并把审查卡置为 `REVIEW` 等待 PM 流程核验关闭（或按项目明确的审查卡队列约定流转，但审查者不得自行标 `DONE`）。PM 在关闭被审执行任务（`DONE`）时，对已完成审查且无遗留审查动作的审查卡一并改为 `DONE` 移入审查者 `tasks/completed/`；若审查结论是 `REWORK` 且项目约定审查卡随返工复验继续保留，则保留审查卡在其对应队列并在审查卡 §10 记录本轮结论，最终复验关闭时一并 `DONE`。无论采用哪种审查卡收尾约定，PM 都必须在同一轮按 §5.1 同步执行者与审查者两边的 `state/` 三件套，且不得留下“任务卡已移走但 state 仍指向旧队列”的状态。

### 1.6 存量旧编号兼容与一次性规范化

- **已完成或已被冻结引用的旧任务不改名**：从旧的全局编号（无角色前缀的 `task_id`）迁移时，已经 `DONE`/`CANCELED` 或已被冻结报告、历史事件、commit message、ADR 引用的任务保留原 `task_id` 和原文件名；在 `TASK_INDEX.md` 的说明列注明其归属角色、在该角色创建顺序中的逻辑序号以及审查对应关系。
- **未认领的 `INBOX` 任务可规范化前缀**：尚未被任何角色认领、无外部冻结引用的 `INBOX` 旧卡，可由 PM 一次性改为符合 §1.2/§1.3 的新 `task_id`（保持其在该角色序列中的逻辑序号，例如该角色第 3 个任务改为 `<role_id>-Task-0003`）。改名时必须同步更新：
  1. 文件重命名、frontmatter `task_id`、一级标题，并在任务卡 §10 记录“原 `task_id` → 新 `task_id`”；
  2. 所有引用旧 ID 的**活跃文件**：其他任务卡的 `dependencies` 与前置任务说明、审查卡的 `review_of_task`、`TASK_INDEX.md`（在说明列保留原 `task_id` 对照）、PM 与相关角色 `state/` 三件套中的当前任务指针与待办引用；
  3. 若存在以该 `task_id` 命名的未释放认领锁文件，同步重命名锁文件内部 `task_id` 与文件名（已释放锁保留原名并记录映射）。
- **不改写历史文件**：历史检查点（`handoffs/`）、已归档至 `processed/` 的事件回执、已冻结审查报告、ADR 原文和旧日志**不修改**；通过 `TASK_INDEX.md` 的新旧 ID 对照和任务卡 §10 记录保证可追溯。

## 2. 任务必须包含

- ID、标题、创建时间、创建者、负责人角色、优先级和状态。
- 背景、目标、范围内/范围外、非目标。
- 前置依赖、输入资料及版本/路径。
- 交付物、目标路径和预期格式。
- 可验证验收标准。
- 第一级自检项目和证据要求。
- 第二级审查者（专业角色或 PM）及审查范围。
- 风险等级、变更限制、预计里程碑（可选）。

任务不完整时，执行角色应发澄清/阻塞事件，不得自行补造关键需求。

## 3. 状态机

- `INBOX`：PM 已下发，等待执行角色接收。
- `READY`：执行角色已接收，依赖和输入具备，等待开工。
- `ACTIVE`：正在执行。
- `BLOCKED`：因依赖、决策、权限或环境问题暂停。
- `REVIEW`：执行者已经完成自检并提交，等待第二级审查。
- `REWORK`：第二级审查未通过，等待执行者修改。
- `DONE`：第二级审查通过且授权验收关闭。
- `CANCELED`：经授权取消。

典型流转：`INBOX → READY → ACTIVE → REVIEW → DONE`。
其他合法流转：`ACTIVE ↔ BLOCKED`（解除阻塞后回 ACTIVE 或 READY）；`REVIEW → REWORK → ACTIVE → REVIEW`；未开始任务可由 PM 取消；任何阶段取消都必须记录批准依据。

## 4. 目录与状态映射

| status | 目录 | 主要操作角色 |
|---|---|---|
| INBOX | `inbox/` | PM 创建 |
| READY | `ready/` | 执行角色认领 |
| ACTIVE | `active/` | 执行角色 |
| BLOCKED | `blocked/` | 执行角色报告，PM 协调 |
| REVIEW | `review/` | 执行角色提交 |
| REWORK | `rework/` | PM/审查者退回，执行角色接收 |
| DONE | `completed/` | PM 或授权验收人关闭 |
| CANCELED | `completed/` 或 `canceled/` | PM 归档并标记 CANCELED；如项目任务量大可增设 canceled/ |

移动文件时必须先更新状态字段，再通过安全的文件操作移动；完成后校验字段和路径。移动失败时恢复到一致状态并记录。

## 5. 认领与执行

1. 执行角色检查任务属于自己、角色 ACTIVE、任务未被其他 Agent 认领。
2. 确认输入、依赖、权限和验收标准。缺项时发澄清或阻塞事件。
3. 认领前按文件并发协议创建认领/锁记录。
4. 将状态改为 READY；开始工作时改为 ACTIVE 并移动目录。
5. 执行中及时更新日志和状态快照，不必逐字保存聊天内容。
6. 如阻塞，改为 BLOCKED，写明原因、影响、需要谁采取什么动作，并向 PM 提交阻塞事件（写入 `01-Governance/PM/inbox/blocked-reports/new/`）；需要 PM 澄清任务范围、基线冲突或通知含义时，写 `CLARIFICATION_REQUESTED` 到 `01-Governance/PM/inbox/clarifications/new/`。

- **时间锚点记录**：认领任务进入 `ACTIVE` 并创建锁时，将本角色锁文件 `state/locks/<完整task_id>.lock.json`（文件名使用完整 `task_id`）的 `acquired_at`（或任务卡 §10 本次 attempt 首次 `ACTIVE` 时间）作为本次执行窗口起点 `exec_started_at`，用于核对 POC/测试证据时间戳是否落在本次执行窗口内。外部输入扫描的下界 `input_since` 按以下规则确定：首次新鲜度核查固定取任务卡 frontmatter 的 `created_at`（不能只取 `acquired_at`，因为 PM/用户可能在任务创建后、认领前已更新外部条件，REWORK 的新 attempt 也可能需要吸收上一 attempt 期间发生的决策）；后续已落盘过新鲜度核查记录的里程碑增量核查，取 `max(created_at, 上一次已落盘 checked_at)`。此外，每次提交前还必须核对任务卡 `related_documents` 与 `related_requirements` 指向文件的当前版本/`updated_at`/内容哈希是否与任务卡 §3 或上次核查记录一致（提交前版本一致性兜底不受时间下界限制）。
- **基线环境实测（T0，认领后、开始实质执行前）**：对本任务验收和报告会用到的执行/目标环境事实做只读实测（非交互、不提权、不安装），例如 OS Build/版本、运行时与包管理器版本（注意可执行文件解析路径，避免 PATH 遮蔽）、依赖服务与监听端口、任务依赖的数据/工作目录存在性、任务要求的 OS 安全开关状态；记录原始命令与输出摘要、测量时间和证据路径（写入本任务证据、工作日志或任务卡 §10）。不得把上游任务报告中的环境值直接当作本次实测环境。
- **里程碑增量快查（T1，里程碑检查点保存前；开始高风险/系统级或涉及外部基线子步骤前）**：先按 `EVENT_PROTOCOL.md` §10 检查定向通知，再按 `input_since` 规则做增量外部输入快查：只先列出晚于 `input_since` 新增/修改的文件名与时间（`PM/decisions/`、`changes/`、`knowledge/`、`PM/outbox/` 及前置依赖任务状态、本角色 `locks/`/`handoffs/` 异常并发写入迹象），疑似与本任务相关才打开读对应段落；有实际阅读或处理时记录本次 `checked_at` 并落盘。

外部输入增量扫描采用并集辅助线索：文件系统 `LastWriteTime`/创建时间晚于 `input_since` 的文件、`git status --short` 未提交变更中的文件，以及 `git log --since="<input_since>" --name-only` 命中的提交内变更（因为 mtime 可能受复制/touch 影响，`git log` 又漏掉未提交新文件，两者都不能单独保证不漏）；最后阅读命中文件的头部或相关段落判断相关性，禁止整目录无差别读全文。

### 5.1 PM 行政队列操作对角色 state 三件套的同步（全流程适用）

`state/` 三件套指每个角色 `01-Governance/project-roles/<role_id>/state/`（PM 为 `01-Governance/PM/state/`）下的 `CURRENT_STATE.md`、`NEXT_ACTIONS.md`、`OPEN_ISSUES.md`。

#### A. 职责与权限边界

1. **角色本人负责日常流转**：认领任务、进入 `ACTIVE`、执行里程碑、改为 `BLOCKED`、提交 `REVIEW`、返工改回 `ACTIVE` 等由角色自己执行的状态变化，由角色本人更新任务卡和本角色 `state/` 三件套并写检查点。
2. **PM 对行政队列变更负强制同步职责**：凡是由 **PM** 直接改变任务卡 `status`、所在目录、负责人或队列归属的操作——新建派单入 `inbox/`（含创建审查任务）、行政关闭 `DONE` 移入 `completed/`、审查 FAIL 退回 `REWORK`、取消 `CANCELED`、改派负责人——PM **必须同步更新受影响角色 `state/` 三件套中的受影响行政条目**。
   - 为此，协议明确授予 PM 写入相关专业角色 `state/` 三件套的**有限权限**：这属于协议规定的职责协同，**不是越权，也不属于禁止的“专业角色互写 state”**（除本角色与 PM 上述行政同步外，任何专业角色不得写入其他角色的 `state/`）。
   - PM **不得**以“`state/` 归角色自己维护”“不修改他人工作文件”或“写日志说明由角色自行同步”来免除同步责任。因为角色提交 `REVIEW` 后会话通常已休眠/结束，不会自动醒来处理 PM 后续的关单或退回，若 PM 不同步，三件套会一直失真到新会话启动。
   - PM 只做**行政状态与队列条目**同步，不替角色做专业判断（详见下文 C 的保留边界）。

#### B. 各触发场景的必同步内容

| PM 行政操作 | 受影响需同步的角色 | 三件套必须同步的内容 |
| --- | --- | --- |
| 新建任务 / 派单入 `inbox/`（含新建审查任务卡） | 目标负责人角色（建审查卡时就是审查者角色） | `CURRENT_STATE.md`：在待认领/队列说明中补充新 `task_id`、`INBOX` 状态与新路径（不覆盖正在 `ACTIVE`/`REWORK` 的主执行条目），更新队列计数；`NEXT_ACTIONS.md`：新增或更新该任务的待认领/查看动作行（优先级按任务卡 `priority`，关联完整 `task_id` 与路径，写清依赖）；`OPEN_ISSUES.md`：通常不改（派单伴随未决外部依赖时可新增 `OPEN` 行） |
| 行政关闭 `DONE` 并移入 `completed/` | **被执行任务的负责人角色**；若同时关闭审查任务卡，**还包括审查任务负责人角色（审查者）——两边都必须同步** | `CURRENT_STATE.md`：从“当前活动任务/待审查任务”移除该任务或标 `DONE` 并改指向 `tasks/completed/<task_id>.md`，更新当前阶段/队列摘要，若正文引用了回执事件路径则更新为 `processed/` 下的实际位置；`NEXT_ACTIONS.md`：把该任务对应的“等审查 / 等 PM 关闭 / `WAITING_REVIEW` / `WAIT_PM`”类行动状态改为 `DONE`（或本表既有完成状态词），写明关闭时间、审查报告/PM 决策路径；更新依赖它的后续任务行说明（**保留原用户确认/外部条件门禁，不把尚有未满足前置的任务改成可立即开工**）；`OPEN_ISSUES.md`：把仅因“待独立审查/待 PM 关闭”而挂起的条目状态改为 `CLOSED`/`RESOLVED` 并补权威依据路径（保留原问题描述以便追溯） |
| 审查 FAIL / 退回 `REWORK` 到 `tasks/rework/` | 被执行任务的负责人角色（若同步收尾审查卡，含审查者角色） | `CURRENT_STATE.md`：当前任务更新为 `REWORK` 与新路径，写明失败来源审查报告；`NEXT_ACTIONS.md`：将返工动作列为高优先级待办（状态 `TODO`），引用审查报告路径与需修复 AC/Finding；`OPEN_ISSUES.md`：为审查报告中需在本任务内修复的未闭环问题补记或更新对应行（关联任务完整 `task_id`、审查报告路径，状态 `OPEN`），不替角色预设修复结论 |
| 取消 `CANCELED` 移出活动队列 | 任务当前负责人角色 | `CURRENT_STATE.md`：从活动任务移除并在已取消摘要注明 `CANCELED` 与权威记录路径；`NEXT_ACTIONS.md`：该任务所有未执行动作行状态改为 `CANCELED`（或 `CLOSED` 并注明取消依据），不再出现在可执行待办里；`OPEN_ISSUES.md`：仅因该任务流程产生的流程性跟踪项标 `CLOSED` 并写取消依据，技术类遗留问题是否保留按实际是否仍然存在判断并说明 |
| 改派负责人（任务卡移到新角色目录，`task_id` 不变） | **原负责人角色与新负责人角色双方** | 原角色三件套移除/关闭该任务的活动与待办条目（注明已改派给 `<新role_id>`、原 `task_id` 不变）；新角色三件套按“派单入 `inbox/`”规则增加该任务条目（保持原 `task_id` 与原优先级/依赖，不因改派重新编号） |

#### C. 写入纪律与保留边界（PM 每次同步必须逐条遵守）

1. **先核实权威事实再动笔**：写前重新读取目标角色三件套的最新磁盘版本，并核对相关任务卡当前的 `status` 字段、实际所在目录（`tasks/<queue>/<task_id>.md`）以及相关回执事件当前在 `new/` 还是 `processed/`。以**任务卡 `status` + 目录 + 回执归档位置**为事实依据。
2. **只改受影响条目，增量合并**：保留文件原有小节结构、表格列顺序、其他任务条目和角色自己的专业表述。按文件既有格式递增 `state_version`（整数则 `+1`，时间戳格式则更新为当前带时区 ISO-8601）并更新 `updated_at`（无 `updated_at` 字段则沿用文件既有更新时间字段）。可在 `CURRENT_STATE.md` 快照元数据区写入/更新 `last_admin_sync_by`（如 `PM`）与 `last_admin_sync_at`（ISO-8601 时间）以标明本次行政同步来源与时间。
3. **绝不伪造或覆盖角色检查点指针**：PM 写角色 `state/` 时**不改动** `latest_checkpoint_id`、`latest_checkpoint_path`、`checkpoint_created_at` 和 `handoffs/` 目录下任何文件（`latest_checkpoint_path` 继续指向角色自己最后写的真实存在文件）。新会话如何理解“`state/` 比旧检查点新”见 `SESSION_RECOVERY.md` §4 与 §9。（PM 更新 **PM 自己** 的 `state/` 三件套时按 `SESSION_RECOVERY.md` 正常生成并更新 PM 自己的检查点指针。）
4. **绝不改动通知游标**：完整原样保留目标角色 `CURRENT_STATE.md` 的 `## 定向通知处理状态` 小节全部内容（`last_notice_check_at`、`handled_notice_ids`、`open_action_notice_ids` 及处理记录表）。PM 不得以行政同步为由替角色标记通知已读或清空未闭环通知。
5. **不关闭角色真实技术未决项**：`OPEN_ISSUES.md` 中角色自己登记的技术缺陷、架构风险、环境限制或后续观察项，**不得因任务 `DONE` 就全部改成关闭**；只有“等待审查确认/等待 PM 行政关闭/回执待 PM 处理”这类纯流程等待项才改为闭环。对已被审查确认但需后续任务跟踪的技术项，保留其未关闭状态并在解除条件/来源列补充“已由 `<审查报告/任务>` 确认，后续由 `<后续任务完整 task_id 或文档>` 跟踪”。
6. **原子写入与并发保护**：所有对角色 `state/` 的修改采用同目录写 `.tmp` → 校验 → 原子替换（`FILE_CONCURRENCY.md` §4）。若写前重读发现文件在本轮读取后被其他进程改动（如角色会话正在运行），必须基于最新内容重新合并行政变更，不得用旧副本整体覆盖。
7. **留痕与选择性 Git 暂存**：在 `PM/logs/` 写一条行政同步记录（时间、触发原因/事件 ID、涉及角色与完整 `task_id`、修改的三个文件路径、各文件同步前后 `state_version`），同步更新 `registry/TASK_INDEX.md`（若状态/路径/负责人有变）。Git 提交时只 `git add` 本次明确修改的任务卡、索引、回执和角色 `state/` 文件路径；若目标角色正在并发运行或有未提交的他人改动，**禁止 `git add -A` 把他人未完成工作一并提交**。
8. **同步后自查**：对刚涉及的角色检查——三件套中该任务路径与 `status`/目录一致，不再把已移走的任务写成还在旧队列、不再把已 `processed/` 的回执写成在 `new/` 待处理，`latest_checkpoint_path` 指向的文件存在，`## 定向通知处理状态` 内容未被改动，且三份文件里残留的指向旧队列路径的引用已清理（历史动作记录/里程碑日志表中的过去式记录除外）。

## 6. 提交审查

提交审查必须严格按以下顺序执行：

1. **定稿前外部输入与定向通知刷新（T2）：**
   - 按 `01-Governance/protocols/EVENT_PROTOCOL.md` §10 检查 `01-Governance/PM/outbox/notices/<role_id>/` 中未处理的定向通知并完成对应级别动作；存在未处理 `URGENT_STOP` 或未闭环 `ACTION_REQUIRED` 时，不得继续进入提交流程。
   - 按本协议 §5 和 `01-Governance/protocols/QUALITY_GATE.md` §4 扫描 `input_since` 之后的外部输入变化（`01-Governance/PM/decisions/`、`01-Governance/changes/`、`01-Governance/knowledge/`、`01-Governance/PM/outbox/`、任务 `dependencies` 前置任务卡 `status`、本角色 `locks/` 与 `handoffs/` 自 `exec_started_at` 后是否出现其他会话异常并发写入迹象），并核对 `related_documents`/`related_requirements` 当前版本（`updated_at`/内容哈希）。将候选文件列表（0 项也写明“无新增/无命中”）、实际打开阅读的文件、结论（`无影响 / 已吸收更新并修订草稿 / 已发澄清或阻塞事件（写明事件 ID）`）与 `checked_at` 写入本任务 `01-Governance/project-roles/<role_id>/logs/` 工作日志或任务卡 §11。
   - 若发现的新信息改变本任务范围、验收标准、安全约束或使已完成工作失效：停止提交，不先 commit 错误结论；向 PM 发 `CLARIFICATION_REQUESTED`（写入 `01-Governance/PM/inbox/clarifications/new/`），若无法安全继续或收到 `URGENT_STOP`，按协议将任务改为 `BLOCKED` 并原子移到 `tasks/blocked/`、同步释放/标记锁状态，发送 `TASK_BLOCKED`（`01-Governance/PM/inbox/blocked-reports/new/`）。等待 PM 更新任务卡/决策或指示，不自行扩大范围返工。
   - 若只是外部前置状态已被用户或其他角色解决且不改变本任务 AC 与已完成技术验证逻辑：更新本角色 `01-Governance/project-roles/<role_id>/state/OPEN_ISSUES.md`（保留原行，改状态为 `CLOSED/RESOLVED` 并附权威来源和关闭/核实时间）、`NEXT_ACTIONS.md` 和 `CURRENT_STATE.md` 的相关说明，再据此修订尚未提交的交付文档草稿。若已有旧交付 commit，使用新的后续 commit 记录修订（不改写已可能被引用的 commit，不 force-push/amend）并填最新 SHA。
   - 新信息与本任务无关或仅补充背景时，在新鲜度核查记录里写“已阅读、与本任务无影响”，继续正常流程。
2. **核实本次环境事实并定稿交付物：**
   - 报告、证据摘要、自检和状态中写为“本次执行环境/当前环境/当前状态”的事实，必须归入三种来源标签之一并可验证：`本次实测`（附本次只读命令、采集时间和证据路径；落在本次 `exec_started_at` 执行窗口内，或对当前状态的补测已明确标注补测时间）、`引用历史快照`（写明来源任务/文件与采集时间，标注“非本次实测”，不得放在“本次执行环境/执行主机”标题下充当当前实测值）、`未复测/未核实`（不得写成“当前已满足”或“当前仍未满足”；若为任务门槛/AC 必要条件，必须补测或报告缺口）。
   - 严格区分“本任务未执行 X”（允许只凭任务范围写 `X 不在本任务范围内，本任务未执行 X`）与“截至提交时 X 仍未解决”（禁止未经当前核实写 `X 仍未完成 / 仍待用户处理 / 仍属后续任务`；说明后续归属时写 `X 不在本任务范围（本任务未执行）；其截至提交时的最新状态以 <权威文件路径> 为准（最近记录时间 <时间>）`）。修订证据中的来源字段时，不得用后来的补测值伪装成原时刻测得的值。
   - 将交付物保存到任务授权路径。
3. **提交交付版本并记录 commit：** 在任务分支提交定稿交付物（选择性暂存本任务文件，不夹带他人未提交改动），记录仓库、分支和完整 commit SHA。
4. **执行第一级自检并回填任务卡（此时任务仍为 `status: ACTIVE`，位于 `tasks/active/`）：**
   - 按 `01-Governance/protocols/QUALITY_GATE.md` §4 自检，填写任务卡 §6（验收标准逐项核对）、§7（自检清单勾选）和 §11（自检结果：结论、命令与结果、环境实测来源与采集时间、新鲜度核查记录路径、已知限制和未解决问题、交付路径、commit SHA），更新 `updated_at`；暂不修改 `status` 字段、暂不移动任务文件。
   - 若自检要求修改交付物或发现新鲜度信息有误，回到第 1–3 步修正并产生新的后续 commit（不改写已可能被引用的 commit，不 force-push），然后重新填写最新 commit SHA 与自检。
5. **准备回执临时稿与状态/检查点草稿（不投递、不移动任务）：**
   - 按 `01-Governance/protocols/EVENT_PROTOCOL.md` 和 `01-Governance/templates/SUBMISSION_RECEIPT_TEMPLATE.md` 在本角色 `01-Governance/project-roles/<role_id>/logs/` 写回执临时文件 `<目标文件名>.tmp`，包含唯一 `event_id` 和 `status: NEW`。
   - 在本角色状态草稿和回执临时稿中统一填写即将生效的状态与路径信息，随后立即执行第 6 步，不要长时间停留在草稿态。
6. **状态切换前最后一次快扫（关键防窗口检查）：**
   - 快速列出本角色 `01-Governance/PM/outbox/notices/<role_id>/` 与 `01-Governance/PM/decisions/` 中自第 1 步 `checked_at` 以来新增或修改的文件（以及 PM 发给本角色未读的其他新消息），必要时读取确认。
   - 若新出现影响本次提交有效性的 `URGENT_STOP`、约束变更或决策冲突：因为任务此刻仍是 `ACTIVE`，**直接终止本次提交草稿流程**（删除或作废旧回执 `.tmp` 草稿），保持任务在 `tasks/active/`（或在收到 `URGENT_STOP` 需要全面停工时按合法状态转换 `ACTIVE → BLOCKED` 移入 `tasks/blocked/`），在任务卡 §10 记录原因并向 PM 发送 `CLARIFICATION_REQUESTED` 或 `TASK_BLOCKED`。绝不先改 `REVIEW` 再试图私自退回 `ACTIVE`（本协议状态机无执行者私自 `REVIEW → ACTIVE` 转换）。
7. **原子切换任务为 `REVIEW`、释放锁并同步状态/检查点：**
   - 确认第 6 步无阻断后，将任务卡 `status` 改为 `REVIEW`、更新 `updated_at`，将文件从 `01-Governance/project-roles/<role_id>/tasks/active/` 原子移动到 `01-Governance/project-roles/<role_id>/tasks/review/`（同一卷内移动，禁止留两份）；将认领锁更新为 `RELEASED`（保留 `acquired_at`）。
   - **先写入新检查点文件 `01-Governance/project-roles/<role_id>/handoffs/<新文件>.md` 成功**，再更新 `01-Governance/project-roles/<role_id>/state/CURRENT_STATE.md` 的 `latest_checkpoint_path` 指针、状态版本和当前任务（写为 `REVIEW` 与新路径），随后同步 `NEXT_ACTIONS.md`、`OPEN_ISSUES.md`（符合 `01-Governance/protocols/SESSION_RECOVERY.md` 规则）。不覆盖旧检查点。
8. **五处一致性核对后原子投递回执：**
   - 投递前最后一次核对五处一致：①交付报告 ②位于 `tasks/review/` 且 `status: REVIEW` 的任务卡 ③本角色三个状态文件 ④刚写入的最新检查点 ⑤本角色 `logs/` 中的回执 `.tmp` 文件；五处的任务状态、`commit SHA`、环境标签和未决问题必须一致。
   - 用同卷原子移动（如 `Move-Item`）将回执 `.tmp` 文件移入 `01-Governance/PM/inbox/task-submissions/new/YYYYMMDD-HHMMSS-<event_id>.md`（去掉 `.tmp` 后缀成为正式 `.md`）。移动前先确认目标路径不存在；若超时或失败原因不明，先检查目标目录及 `processed/` 是否已出现同一 `event_id` 的文件，未出现才重试，避免重复发送同一提交事件。
9. **提交中途崩溃/换会话恢复规则：**
   - 若在第 7 步完成后、第 8 步回执投递前会话中断，任务文件已经是 `status: REVIEW`；新会话接管时**以任务文件 `status: REVIEW` 为准，不得将任务改回 `ACTIVE` 或重跑 POC/测试，也不得新建交付 commit**。
   - 恢复时先扫描 `01-Governance/PM/inbox/task-submissions/new/`、`processed/` 及本角色 `logs/` 中该任务当前 `attempt` 的回执/`event_id`：已有回执则补齐本角色 `CURRENT_STATE.md`/`latest_checkpoint_path` 指针和日志索引，不重复投递；没有投递过回执（且本任务未被 PM 退回/移动）时，先按 §10 检查 `created_at`/`input_since` 之后有无新的 `URGENT_STOP` 或影响提交有效性的外部变更（若有则先按通知/澄清规则处理并告知 PM），无冲突时核对 `.tmp` 与原任务状态、`commit`、最新检查点和新鲜度核查结果一致后，补齐/投递合法回执（原子移入 `new/`），在任务卡 §10 记录这是一次崩溃恢复补发并更新本角色 `CURRENT_STATE.md` 恢复说明。

执行角色不得自行将任务改成 DONE 或放入 completed。

## 7. 第二级审查和关闭

审查者收到独立审查任务后，按 QUALITY_GATE 检查实际交付物和证据，生成审查报告并发出审查结果事件（事件中 `task_id` 填被审执行任务完整 `task_id`，`review_task_id` 填审查任务自身的完整 `task_id`，见 §1.5）。审查 PASS 后，PM 核验事件完整性和授权，更新任务为 DONE 并移动到 completed。审查 FAIL 时，PM 更新为 REWORK 并退回执行角色。BLOCKED 时记录阻塞原因。

上述每一种 PM 处理结果（包括新建审查任务卡、PASS 关单、FAIL 退回 REWORK、CANCELED 取消），PM 都必须按 **§5.1** 与 `QUALITY_GATE.md` §8 同步受影响角色（关单时含执行者与审查者两边）的 `state/` 三件套，不得只移动任务卡和回执文件。

PM 的关闭检查是流程与状态核对，不构成第三重专业质量审查。只有 PM 被明确指定为第二级审查者时，PM 才实际承担第二级审查。

## 8. 幂等与重复处理

每次提交有唯一 `event_id`；同一任务可有多次提交尝试，使用 `attempt` 递增。PM 依据事件索引去重。重复通知不得重复创建审查或重复关闭任务。

## 9. 任务完成定义

任务进入 DONE 前，必须有执行者自检记录、第二级审查 PASS 报告、必要交付物路径、版本/提交引用和授权验收记录。未满足则不得关闭。
