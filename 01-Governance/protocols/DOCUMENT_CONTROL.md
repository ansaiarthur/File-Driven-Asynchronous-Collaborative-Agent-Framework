# DOCUMENT_CONTROL：文档权威性、版本与维护规则

## 1. 文档类型与事实来源

- 角色职责：对应角色唯一 Skill 与 `ACTIVE_ROLES.md`。
- 项目需求：`knowledge/REQUIREMENTS.md` 及其明确引用的需求分册。
- 架构/技术决定：已批准 ADR。
- 当前技术约束：`knowledge/TECH_BASELINE.md`。
- 当前 UI 标准：`knowledge/UI_BASELINE.md`。
- 任务状态：唯一任务文件的 status 字段（与所在队列目录对应）。
- 角色当前队列与待办导航：角色 `state/` 三件套（由角色本人日常维护，PM 在派单/关单/退回/取消/改派时按 `TASK_PROTOCOL.md` §5.1 同步其中行政队列条目；若与任务卡 `status`/目录不一致，以任务卡 `status` 与目录为准并修正三件套）。
- 事件是否处理：事件索引及 processed 归档。
- PM 收件箱事件（含 `CLARIFICATION_REQUESTED` 与 `EVENT_CORRECTION`）是否已处理：`registry/EVENT_INDEX.md` 及对应 `01-Governance/PM/inbox/` 目录的 `processed/` 归档。
- PM 定向通知是否已处理：接收角色 `state/CURRENT_STATE.md` 的“定向通知处理状态”及任务卡执行记录/事件回执；通知文件本身不作为需求、任务 AC 或基线的权威来源（其 `source_refs` 指向的文件才是权威依据）。
- 代码/实现状态：实践组 Git 仓库和对应交付物。

## 2. 文档元数据

权威文档建议包含：标题、文档 ID、版本、状态（DRAFT/REVIEW/APPROVED/DEPRECATED）、维护角色、最后更新时间、批准人/关联 RFC（适用时）。

## 3. 单一事实来源

角色 context、PM 状态和任务报告应引用权威文档，不复制全文。需要复制的摘要必须标记“非权威摘要”、标注来源路径和来源版本。引用历史环境快照作为对照时，必须标注原采集时间和“非本次实测”，且不得通过改写旧来源字段把补测值伪装成历史实测值。

## 4. 修改流程

编辑前确认权限和当前版本；涉及语义变化走 RFC；修改后更新版本/变更记录并提交 Git。历史决策通过新文档取代，不静默改写历史。

## 5. 文档失效

被替代的文档标记 DEPRECATED，说明替代文档和生效时间。不要直接删除有审计价值的文件。

## 6. 状态快照

CURRENT_STATE 是索引快照，可定期重建；不得把它当成需求、任务或 ADR 的权威来源。
