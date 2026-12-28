# notices 说明（PM 定向通知）

本目录用于存放 PM 发给专业角色的**定向通知**，按目标角色的实际 `role_id` 分子目录存放：

`01-Governance/PM/outbox/notices/<target-role-id>/YYYYMMDD-HHMMSS-<notice_id>.md`

规则摘要（完整规则见 `01-Governance/protocols/EVENT_PROTOCOL.md` §10）：

1. **PM 单一写入，角色只读**：只有 PM 在本目录下创建角色子目录和通知文件；目标角色只读取，绝不修改、移动或删除通知原件，也不在本目录写回执。
2. **不预建全部角色子目录**：PM 给某角色发第一条通知时按需创建 `<target-role-id>/`。没有子目录表示该角色没有定向通知。
3. **扁平只追加、不分 new/processed**：接收者的已读和处理状态记录在接收角色自己的 `state/CURRENT_STATE.md` 的“定向通知处理状态”中，不通过搬动 PM 的文件表达。
4. **通知不进 `tasks/inbox/`，也不登记进 `registry/EVENT_INDEX.md`**：不要往角色的 `tasks/inbox/` 放通知文件（那里只放任务卡）。本目录通知不占用 `EVENT_INDEX` 的收件处理状态。
5. **原子发布、不可覆盖**：先写同目录 `*.tmp` 临时文件，确认正式文件名不存在后原子改名为 `.md`。文件名中的 `YYYYMMDD-HHMMSS` 精确到秒；`notice_id` 为 `NTC-YYYYMMDD-NNNN`。
6. **通知不是任务卡或需求正文**：PM 改变任务范围/验收标准时必须按 `CHANGE_CONTROL` 更新正式任务卡/基线文件，通知只负责触发角色去重读并执行安全动作。通知不能授予超出角色权限的危险操作许可。
