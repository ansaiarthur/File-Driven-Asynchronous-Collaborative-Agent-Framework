# TASK_PROTOCOL：任务定义、认领、流转与归档协议

## 1. 任务唯一性

每项工作使用唯一 ID（例如 `TASK-0001`）。一个任务只存在一份权威任务文档，初始由 PM 创建并放入负责人目录 `tasks/inbox/`。任务文档内的 `status` 字段是任务状态事实来源；目录是可视队列。禁止复制任务文档到多个队列造成多份权威版本。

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

- **时间锚点记录**：认领任务进入 `ACTIVE` 并创建锁时，将本角色锁文件 `state/locks/<TASK-ID>.lock.json` 的 `acquired_at`（或任务卡 §10 本次 attempt 首次 `ACTIVE` 时间）作为本次执行窗口起点 `exec_started_at`，用于核对 POC/测试证据时间戳是否落在本次执行窗口内。外部输入扫描的下界 `input_since` 按以下规则确定：首次新鲜度核查固定取任务卡 frontmatter 的 `created_at`（不能只取 `acquired_at`，因为 PM/用户可能在任务创建后、认领前已更新外部条件，REWORK 的新 attempt 也可能需要吸收上一 attempt 期间发生的决策）；后续已落盘过新鲜度核查记录的里程碑增量核查，取 `max(created_at, 上一次已落盘 checked_at)`。此外，每次提交前还必须核对任务卡 `related_documents` 与 `related_requirements` 指向文件的当前版本/`updated_at`/内容哈希是否与任务卡 §3 或上次核查记录一致（提交前版本一致性兜底不受时间下界限制）。
- **基线环境实测（T0，认领后、开始实质执行前）**：对本任务验收和报告会用到的执行/目标环境事实做只读实测（非交互、不提权、不安装），例如 OS Build/版本、运行时与包管理器版本（注意可执行文件解析路径，避免 PATH 遮蔽）、依赖服务与监听端口、任务依赖的数据/工作目录存在性、任务要求的 OS 安全开关状态；记录原始命令与输出摘要、测量时间和证据路径（写入本任务证据、工作日志或任务卡 §10）。不得把上游任务报告中的环境值直接当作本次实测环境。
- **里程碑增量快查（T1，里程碑检查点保存前；开始高风险/系统级或涉及外部基线子步骤前）**：先按 `EVENT_PROTOCOL.md` §10 检查定向通知，再按 `input_since` 规则做增量外部输入快查：只先列出晚于 `input_since` 新增/修改的文件名与时间（`PM/decisions/`、`changes/`、`knowledge/`、`PM/outbox/` 及前置依赖任务状态、本角色 `locks/`/`handoffs/` 异常并发写入迹象），疑似与本任务相关才打开读对应段落；有实际阅读或处理时记录本次 `checked_at` 并落盘。

外部输入增量扫描采用并集辅助线索：文件系统 `LastWriteTime`/创建时间晚于 `input_since` 的文件、`git status --short` 未提交变更中的文件，以及 `git log --since="<input_since>" --name-only` 命中的提交内变更（因为 mtime 可能受复制/touch 影响，`git log` 又漏掉未提交新文件，两者都不能单独保证不漏）；最后阅读命中文件的头部或相关段落判断相关性，禁止整目录无差别读全文。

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

审查者收到独立审查任务后，按 QUALITY_GATE 检查实际交付物和证据，生成审查报告并发出审查结果事件。审查 PASS 后，PM 核验事件完整性和授权，更新任务为 DONE 并移动到 completed。审查 FAIL 时，PM 更新为 REWORK 并退回执行角色。BLOCKED 时记录阻塞原因。

PM 的关闭检查是流程与状态核对，不构成第三重专业质量审查。只有 PM 被明确指定为第二级审查者时，PM 才实际承担第二级审查。

## 8. 幂等与重复处理

每次提交有唯一 `event_id`；同一任务可有多次提交尝试，使用 `attempt` 递增。PM 依据事件索引去重。重复通知不得重复创建审查或重复关闭任务。

## 9. 任务完成定义

任务进入 DONE 前，必须有执行者自检记录、第二级审查 PASS 报告、必要交付物路径、版本/提交引用和授权验收记录。未满足则不得关闭。
