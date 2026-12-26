---
review_id: REV-YYYYMMDD-0001
task_id: TASK-0000
attempt: 1
reviewer_role: "[review-role-id 或 PM]"
review_mode: INDEPENDENT_ROLE
reviewed_commit: "[commit SHA / artifact version]"
reviewed_at: "[ISO-8601]"
result: PENDING
---

# 第二级专业审查报告

## 1. 审查范围

`[明确检查了什么、未检查什么]`

## 2. 审查依据

- 任务文件：`[路径]`
- 需求/接口/基准：`[路径+版本]`
- 交付版本：`[commit/hash]`

## 3. 验收标准逐项检查

| 标准 ID | 结论（PASS/FAIL/N/A） | 检查方法 | 证据/位置 | 说明 |
|---|---|---|---|---|
| AC-1 | PENDING | `[方法]` | `[路径]` | `[说明]` |

## 4. 独立检查与测试

| 检查项 | 命令/方法 | 结果 | 证据 |
|---|---|---|---|
| `[检查]` | `[命令]` | `[结果]` | `[路径]` |

## 5. 发现项

| Finding ID | 严重程度 | 位置/复现 | 问题 | 必须修复？ |
|---|---|---|---|---|
| `[ID]` | `[阻断/高/中/低]` | `[位置]` | `[问题]` | `[是/否]` |

## 6. 结论

`PASS / PASS_WITH_NOTES / FAIL / BLOCKED`

## 7. 结论理由与限制

`[说明是否覆盖全部强制标准，限制和未检查范围]`

## 8. 后续动作

`[PASS 时建议；FAIL 时返工要求；BLOCKED 时需要的输入]`

## 9. 审查独立性声明

本人/本角色未执行本任务所审查的交付工作；如存在利益冲突或能力边界，必须披露并请求重新分配。
