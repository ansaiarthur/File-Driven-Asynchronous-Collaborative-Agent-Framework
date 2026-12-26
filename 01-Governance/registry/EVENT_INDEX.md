# EVENT_INDEX：异步事件处理索引

| event_id | event_type | task_id | from_role | received_at | processing_status | result/ack | processed_at |
|---|---|---|---|---|---|---|---|
| `[EVT-ID]` | `[TYPE]` | `[TASK-ID]` | `[role-id]` | `[时间]` | `RECEIVED` | `[说明]` | `[时间]` |

处理状态：`RECEIVED / PROCESSING / PROCESSED / DUPLICATE / REJECTED`。相同 event_id 只处理一次。一个任务可以因返工有多个 attempt 和多个不同 event_id。
