# Exploration Handoff — v02-docx-parser-and-rules

## 决策清单 (Decisions)

- **D1 [依赖核实] `report.py` 当前 XML 解析与样式继承能力**: 仅读取 `word/document.xml` 与 `word/styles.xml`，拒绝 DTD、重复部件和 `_xmlsignatures/`，按默认段落样式 `basedOn` 链解析 `w:sz` 并回退至 `docDefaults`；尚无 `numbering.xml`、表格、文本框、页眉页脚、批注或分节解析器。
  - 来源：代码 `parse_xml` / `inherited_size` / `inspect` @ `D:\vscode_dev\HAUT软件专业课设报告小助手\dev\haut-report-assistant\scripts\report.py:11-12,28-31,46-65,101-107`

- **D2 [依赖核实] `report.py` 当前检查范围、规则输入与跳过条件**: `get_rules` 仅接受 `{"source", "size_pt"}`；仅遍历 `w:body` 直接 `w:p` 子节点，截取 `preview = text.strip()[:48]`，跳过空段、非默认样式、带 `outlineLvl` 或 `numPr` 的段落及含复杂子节点或混合字号的段落；以文档与规则 SHA-256 生成 `revision`。
  - 来源：代码 `get_rules` / `inspect_paragraph` / `inspect` @ `D:\vscode_dev\HAUT软件专业课设报告小助手\dev\haut-report-assistant\scripts\report.py:34-43,68-98,116,119`

- **D3 [依赖核实] `report.py` 当前修改、复查与命令行行为**: `change_size` 仅向每个 `w:r` 写入直接 `w:rPr/w:sz`；`apply` 校验 `revision` 与可改段号，仅替换 `word/document.xml`，复查后以 `"xb"` 模式拒写覆盖并二次读回比对字节；提供 `check` 与 `apply` 子命令。
  - 来源：代码 `change_size` / `apply` / `main` @ `D:\vscode_dev\HAUT软件专业课设报告小助手\dev\haut-report-assistant\scripts\report.py:125-192`

- **D4 [依赖核实] `tools.py` 打包清单与开发入口**: `FILES` 当前仅含 `SKILL.md`、`assets/demo.docx`、`references/demo.json` 与 `scripts/report.py`，尚未包含 `references/format-guide.md`；提供 `demo`、`test` 与 `pack`。
  - 来源：代码 `FILES` / `demo` / `test` / `pack` @ `D:\vscode_dev\HAUT软件专业课设报告小助手\dev\tools.py:15,18-64`

- **D5 [依赖核实] `test_report.py` 现有测试覆盖**: 现有 5 个单元测试仅覆盖 `v0.1` 的 8 种字号选择组合、过期 `revision`、跳过标题图注、拒写覆盖与规则清单校验，尚无表格、编号、多属性或 IR 输出测试。
  - 来源：代码 `TestReport` @ `D:\vscode_dev\HAUT软件专业课设报告小助手\dev\tests\test_report.py:27-85`

- **D6 [依赖核实] `SKILL.md` 与 `demo.json` 当前边界**: `SKILL.md` 限定 `v0.1` 仅处理简单正文段字号、不做完整模板解析；`demo.json` 仅含 `source` 与 `size_pt: 12`。
  - 来源：代码 @ `D:\vscode_dev\HAUT软件专业课设报告小助手\dev\haut-report-assistant\SKILL.md:1-31` 与 `references/demo.json:1-4`

- **D7 [依赖核实] `format-guide.md` 现状**: 共 747 行，尚未接入 `v0.1`；索引 17 份材料（去重后 16 份：3 DOCX、7 DOC、7 PDF 共 11 页），含共享字段词汇表、55 个平级独立候选对象、8 组典型冲突与底层 XML 读数记录。
  - 来源：代码 @ `D:\vscode_dev\HAUT软件专业课设报告小助手\dev\haut-report-assistant\references\format-guide.md:3,19-56,60-663,714-747`

- **D8 [依赖核实] WorkBuddy 宿主已验证能力与限制**: 独立自测技能 `haut-skill-test` 已在 WorkBuddy 5.13.2 验证原生选择弹窗、图片字母识别、Python `3.13.14` 执行和局部字号修改；内置 PDF 命令行工具返回退出码 `127`；单次自测消耗 `6.53` 积分；正式包仍待实机验收。
  - 来源：记录 @ `D:\vscode_dev\HAUT软件专业课设报告小助手\dev\PROGRESS.md:14,22` 与 `features/2026/20261221_课设报告格式助手/10-requirements/prd/chatgpt-share-讨论交互式格式修改技能.md:90-104`

- **D9 [战略] 对象组织方式**: 保留 HAUT 常用对象标准名称，各对象独立平铺，不引入对象组、继承与点分路径。
  - 来源：用户原话（历史归档）「三 这里就算了吧。还是规整化来说吧 不要搞这么复杂了。另外 我觉得不需要细分各区域 他们彼此之前是独立的最好吧。正文是正文 代码是代码 表格是表格这种 而不是说 正文代码这种事情。」（`features/2026/20261221_课设报告格式助手/10-requirements/prd/chatgpt-share-讨论交互式格式修改技能.md:188-190`）

- **D10 [战略] 技术路线与记录方式**: 默认采用零第三方依赖的 Python 标准库直接读写 OOXML，不通过修改全局样式修复局部段落；每轮进展以追加方式同步至 `dev/PROGRESS.md`。
  - 来源：用户原话（历史归档）「我们每次讨论的进展 同步到dev中呗。以便于后续读取记忆。附加更新。」与代码约定 @ `D:\vscode_dev\HAUT软件专业课设报告小助手\AGENTS.md:9,19-24`、`dev/PROGRESS.md:16,52`

- **D11 [战略] 本轮 Change 拆分**: 将只读 DOCX 解析、供大模型提取规则的 JSON 结构与基础多属性检查修改合并为 **1 个 Change**，本轮完成后即可打包进 WorkBuddy 试用。
  - 来源：用户原话「方案二」

- **D12 [战略] `v0.2` 覆盖的优先级边界**: 将 P0（中英文字体、字号、加粗、行距、缩进、段前段后间距、水平对齐）与 P1（图表位置、编号、目录、分页、连续空行）全部纳入检查与修改；P2（任务书同栏细微差异、图片裁切、复杂跨页）暂缓保留原样。需渲染排版的 P1 结果按客观技术限制标记为「需渲染复核」。
  - 来源：用户原话「方案三。」

- **D13 [命名] Change 标识与中文名称**: 英文标识为 `v02-docx-parser-and-rules`，中文显示名称为「v0.2 DOCX 解析、规则提取与 P0 与 P1 检查修改」。
  - 来源：用户原话「确认」

- **D14 [命名] 新增 Python 脚本命名、分工与打包清单**: 在 `dev/haut-report-assistant/scripts/` 下维护 `docx_reader.py`（只读解包解析与可选 `.doc` 转临时 `.docx`）、`rules.py`（规则校验、三态、显式优先归并与冲突检测）和 `report.py`（保留兼容入口，执行 P0 与 P1 检查、局部修改与复查），并将新增脚本与 `references/format-guide.md` 加入 `dev/tools.py` 的 `FILES`。
  - 来源：用户原话「同意。」

- **D15 [命名] IR JSON 与规则证据字段命名**: 解析输出顶层使用 `blocks`、`tables`、`comments`、`sections`、`meta`；节点使用 `id`、`text`、`location`、`style`、`effective`、`direct_keys`、`flags`；格式与约束属性名直接沿用 `format-guide.md:45-56` 已有英文标识；证据与冲突顶层使用 `evidences`、`conflicts`，证据类型取值为 `explicit`、`implicit`、`inferred`。
  - 来源：用户原话「同意。」

- **D16 [选型] 解析器复用策略**: 拆分独立的只读 DOCX 解析模块 `docx_reader.py`，供教师规范提取与学生报告检查共同复用同一套 XML 读取与样式继承逻辑。
  - 来源：用户原话「方案一。」

- **D17 [选型] Python 传递给大模型的 JSON 结构**: 采用按阅读顺序排列的扁平节点列表 `blocks`，配合紧凑位置字段 `location`、样式线索、有效值与直接覆盖摘要以及简短标记 `flags`，不重复抄写相邻段落文字；存在表格时另附表格索引 `tables`。
  - 来源：用户原话「方案一」

- **D18 [选型] `v0.2` 读取的 DOCX 内部部件范围**: 纳入 `word/document.xml`（含表格 `w:tbl`、文本框 `w:txbxContent`、图片 `w:drawing`、域代码、分节 `w:sectPr` 与分页标记）、`word/styles.xml`、`word/numbering.xml`、`word/comments.xml`、`word/header*.xml` 与 `word/footer*.xml`；脚注与尾注本轮暂不纳入。
  - 来源：用户原话「方案一」

- **D19 [选型] 有效值与直接覆盖区分及规则三态**: 解析输出同时保留 `effective` 最终有效值、`direct_keys` 直接覆盖字段清单，混合样式标为 `mixed`；规则层严格区分「未规定（省略键）」「明确关闭（`false`）」「歧义待确认（保留原文，不推定为 `false` 或 `0`）」。
  - 来源：用户原话「方案一。」

- **D20 [选型] 显式明文、隐式示范与冲突处理策略**: 规则文件顶层单独保留 `evidences` 与 `conflicts` 数组，对象下仅存放生效规则；当同一项同时存在教师自然语言描述（`explicit`）和自身底层格式（`implicit`）时，优先采用自然语言描述，无自然语言描述时采用自身底层格式，被覆盖项仍保留在 `evidences` 中；跨材料明文矛盾或无法靠优先级消解的冲突记入 `conflicts` 并交由学生确认。
  - 来源：用户原话「一般来说：应该是自然语言描述的格式优先于自身的底层格式的。如果同时有两个来源 那么优先采用自然语言描述的 否则采用自身的底层格式。应该是这样的。」

- **D21 [选型] 旧版 `.doc` 与 PDF 材料处理边界**: 默认自动解析 `.docx`；遇旧版 `.doc` 且检测到 Windows 本机装有可调用的 Microsoft Word 时，尝试静默另存为临时 `.docx` 再读取（不覆盖原件），未检测到 Word 或转换失败时提示学生手动另存为 `.docx`；遇 PDF 时允许大模型结合备用文字提取与页面截图做只读辅助提取，结果必须标为待学生确认。
  - 来源：用户原话「方案三吧。」

- **D22 [选型] 自然语言指南与 JSON Schema 演进时机**: 本版继续仅使用自然语言格式指南与 Python 标准库校验函数，暂不引入正式 JSON Schema 文件。
  - 来源：用户原话「方案一」

- **D23 [选型] `format-guide.md` 打包与加载方式**: 将完整的 `references/format-guide.md` 原样加入 `dev/tools.py` 的 `FILES` 打包清单，并在 `SKILL.md` 中约束大模型按需只读取对应对象的章节。
  - 来源：用户原话「方案二吧。」

- **D24 [数值/常量] 跨容器上下文线索粒度**: 表格内段落仅附表格编号、行号、列号与对应列表头文字（不重复整表全文）；带批注段落仅附批注编号（原文统一存顶层 `comments`）；页眉页脚与文本框段落仅附对应节号与容器编号。
  - 来源：用户原话「合适。」

- **D25 [数值/常量] 段落文字保留与截断上限**: 读取教师格式规范文档时不截断段落文字；读取学生报告时，400 字以内保留全文，超过 400 字的超长段落仅保留前 400 字并附原文总字数与省略提示（Python 检查与修改始终读取完整原文件）。
  - 来源：用户原话「我觉得合适。」

- **D26 [数值/常量] 长文档清单分块策略**: 默认不切分，整份清单一次传入；仅当估算总字符数超过 `20000` 个字符时，按章节标题或表格边界切分（不拆分同一张表格），相邻两块之间保留末尾 `3` 段作为重叠参考。
  - 来源：用户原话「合适。」

- **D27 [数值/常量] `v0.2` 首批支持对象子集**: 识别字典保留全部 55 个对象标识，`v0.2` 优先实现高频核心对象的自动检查与局部修改（一级至四级标题、正文、代码、图片与图题、表格与表题、表格文字、目录标题与正文、参考文献标题与正文，以及页眉页脚防误改校验）；其余对象在本版仅做识别标注并提示暂未接入自动修改。
  - 来源：用户原话「方案一」

- **D28 [数值/常量] 属性清单、单位标准与小数容差**: 字号统一用磅（`pt`，保留半磅精确值）；边距与长度同时保留原始 `twip` 与厘米，按厘米比对容差为 `0.02` 厘米；字符缩进保留百分之一字符原值，容差为 `0.05` 字符；行距与段距容差为 `0.05` 磅；绝不强制四舍五入覆盖原始实测值。
  - 来源：用户原话「合适」

## 客观阻塞 (Real Blockers)

- WorkBuddy 宿主内置 PDF 命令行阅读组件此前返回退出码 `127`，且 PDF 页面视觉解析尚未验证，因此 PDF 视觉核验需在 WorkBuddy 实机环境中复测。[理由：技术限制]
- 真实分页落点、跨页结果和最终版面效果无法仅靠纯 Python 标准库解析 OOXML 获得，因此这类 P1 项目只能输出「需渲染复核」状态并在 Word 或 PDF 渲染环境中核对。[理由：技术限制]
- 旧版二进制 `.doc` 文档的静默转换依赖学生 Windows 本机是否安装了可调用的 Microsoft Word，未安装或转换失败时无法自动读取。[理由：技术限制]

## 下一步建议 (Next Step)

- 进入 `/helm-workflow-propose` 阶段，基于本交接文档生成 `v02-docx-parser-and-rules` 的 `proposal.md`、`specs/`、`design.md`、`tasks.md` 与 `.helm-state.yaml`，并确认 `complexity_mode`（因涉及跨模块拆分与多部件 XML 解析修改，建议按 `standard` 档处理并先完成设计审查再进入实现）。
