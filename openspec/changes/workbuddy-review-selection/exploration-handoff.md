# WorkBuddy 审查展示与局部写回

## 决策清单 (Decisions)

- **D1 规则范围**　本次保留空表。Word 样式继承只解释实际格式，不能产生课程标准。
  - 来源：A，用户原话「保留空模板，先修复展示、判定、选择和写回，公共规则另行讨论」。
- **D2 判定，依赖 D1**　解析直接格式和样式继承，缺少可靠实测值、固定长度与字符或磅与行无法比较时保留待确认。未确认 PDF 只预览。冲突、未检查、受保护、需渲染的项目不能计作通过或写入。
  - 来源：B，业务仓库 dev/haut-report-assistant 下 scripts/docx_reader.py:347–365,415，scripts/report.py:599,646–653,710–722，SKILL.md:26,35–37。
- **D3 定位、证据和单位，依赖 D2**　复用 48 字预览，结合章节、前后文、表题及行列定位。仅显示可靠页码。保留机器精度，学生看到 Word 常用单位、字体全名和操作名称。逐项展示文件、位置、原文或模板实测值。统计区分类别、位置与属性。
  - 来源：A，用户原话「来源于哪个文件的哪个位置 怎么说的怎么要求的」。B，scripts/report.py:728–754,1244,1315–1316，SKILL.md:48。
- **D4 选择粒度和命名，依赖 D2、D3**　复用 apply_v2 的版本校验和 node_id、section、key。学生按类别、逐处或编号选择，写回精确到属性。只改字号时不得顺带修改同段行距、缩进或文字。
  - 来源：B，scripts/report.py:1999–2015,2068–2073,2144,2307，需求快照 requirement-snapshot.md:12–14。
- **D5 写入边界，依赖 D4**　泛称修改只表达意愿。先选范围，再复述修改与保留项，明确确认才生成副本。无弹窗时编号提问并等待。取消、空选、版本失效不写。禁止自建脚本绕过统一入口，插入心得体会、重建目录、改页眉页脚等超范围事项提示人工处理。复查报告已改、跳过和未验证项。
  - 来源：B，SKILL.md:56–67，scripts/rules.py:95，requirement-snapshot.md:12–14。A，用户原话「并没有 逐项决定是否修改的那种」。

## 客观阻塞 (Real Blockers)

- 业务仓库在当前会话可写范围外。实施需具备业务仓库写权限。［理由：技术限制］
- 本地检查脚本无法证明 WorkBuddy 真实弹窗和用户确认行为。［理由：技术限制］

## 下一步建议 (Next Step)

提案以 abf8f69 为基线。旧转换副本、规则和对象映射只读复跑得到 326 个属性差异、1609 个匹配、118 个待确认、1 个仅识别。35 个位置有多项差异。正文第一段字号为 22 磅，要求小四（12 磅），首行缩进固定 21 磅与要求 2 字符需确认。“1 引言”对齐值为空却判为不同。以上是程序输出，不能替代 PDF 来源确认。回归使用合成样例，不打包学生文档。

### Skills Loaded

| skill | 来源 | 加载方式 |
| --- | --- | --- |
| helm-workflow-router | 本地 | Skill 工具 |
| helm-workflow-chat-style | 本地 | Skill 工具 |
| helm-workflow-explore | 本地 | Skill 工具 |
| superpowers:brainstorming | T0 | 缺失-降级 |
| openspec-explore | T0 | 缺失-降级 |

WARN: superpowers:brainstorming missing (external)
WARN: openspec-explore missing (external)

本地技能通过文件读取加载。外部依赖按加载契约第 2.5 节采用内联规则。
