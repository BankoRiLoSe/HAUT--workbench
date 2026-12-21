---
feature: "20261221_课设报告格式助手"
label: "report-format"
created: "2026-12-21"
status: "active"
ticket_id: ""
branch_name: "feature/20261221-report-format"
---

# 课设报告格式助手

## 背景

河南工业大学软件工程专业的课设报告常把教师写明的格式要求和模板排版示例放在一起。说明文字的字号可能与它所要求的字号不同，不同课程的要求也可能冲突。

学生在 WorkBuddy 中提供课程规范和待检查的 Word 报告。助手先澄清适用标准，再只读检查，逐处列出位置、依据、实际值和建议值。学生选择修改范围并确认后，助手生成可编辑副本，复查并说明未处理项。原件和未选内容保持不变。第一阶段不代写或评价正文。

详见[需求快照](10-requirements/requirement-snapshot.md)。

## Change 清单

| # | Change | 状态 | 涉及系统 | 依赖 | 优先级 |
|---|--------|------|---------|------|--------|
| 1 | `v02-docx-parser-and-rules`（v0.2 DOCX 解析、规则提取与 P0 与 P1 检查修改） | explore | `HAUT软件专业课设报告小助手` | 无 | P0 |
