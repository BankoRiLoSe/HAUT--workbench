# 需求建档记录

### Skills Loaded

| skill | 来源 | 加载方式 |
| --- | --- | --- |
| helm-workflow-new | 本地 | `read_file` |
| helm-workflow-router | 本地 | `read_file` |
| helm-workflow-chat-style | 本地 | `read_file` |

feature_date_granularity: YYYY (default applied)
label: docx-parser | 长度: 11 | 是否合规: ✅

2026-12-22 用户确认 `/helm:new` 确认卡（口头需求，无需求单号与外部链接）。按 S5 完成幂等检查、目录建树、`00-feature.md`、`10-requirements/requirement-snapshot.md` 与本地 `.state/session-context.yaml` 写入。未修改业务仓库或提交 Git。
