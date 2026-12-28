# EVENT_INDEX：异步事件处理索引

| event_id | event_type | task_id | from_role | received_at | processing_status | result/ack | processed_at |
|---|---|---|---|---|---|---|---|
| `[EVT-ID]` | `[TYPE]` | `[事件对应任务的完整 task_id（审查结果事件填被审任务 ID，审查任务自身 ID 记备注）]` | `[role-id]` | `[时间]` | `RECEIVED` | `[说明]` | `[时间]` |

处理状态：`RECEIVED / PROCESSING / PROCESSED / DUPLICATE / REJECTED`。相同 event_id 只处理一次。一个任务可以因返工有多个 attempt 和多个不同 event_id。

范围说明：本表只登记送入 `01-Governance/PM/inbox/` 的收件事件（含 `CLARIFICATION_REQUESTED` 与 `EVENT_CORRECTION`）。PM 通过 `01-Governance/PM/outbox/notices/` 发出的定向通知不登记在本表，其已读/处理状态由接收角色在 `state/CURRENT_STATE.md` 的“定向通知处理状态”中维护，或通过对角色发来的 `TASK_BLOCKED` / `CLARIFICATION_REQUESTED` 事件在本表间接追踪。
