# Proposal — v02-docx-parser-and-rules

- **change**: `v02-docx-parser-and-rules`
- **中文名称**: v0.2 DOCX 解析、规则提取与 P0 与 P1 检查修改
- **apply_mode**: `strict`
- **complexity_mode**: `standard`
- **target_repos**: `[HAUT软件专业课设报告小助手]`
- **external_verification**: `none`
- **handoff**: `openspec/changes/v02-docx-parser-and-rules/exploration-handoff.md`

## 目标

将交付给腾讯 WorkBuddy 的课设报告格式审查技能 `haut-report-assistant` 从 `v0.1`（仅支持主文档简单默认正文段字号）升级为 `v0.2`：新增零第三方依赖的只读 DOCX 多部件解析器供教师规范提取与学生报告检查共用，建立区分「教师自然语言明文优先于自身底层格式」与「未规定、明确关闭、歧义待确认」三态的规则归并和冲突校验模块，并扩展报告检查修改入口以覆盖 P0 全部核心格式属性和可通过 OOXML 准确读写的 P1 项，同时保持原件保护、逐处选择、局部覆盖与写后复查等安全约束，完成后可打包导入 WorkBuddy 试用。

## 范围

1. **只读 DOCX 解析模块（`dev/haut-report-assistant/scripts/docx_reader.py`）**：
   - 解析 `word/document.xml`（含 `w:tbl`、`w:txbxContent`、`w:drawing`、域代码、`w:sectPr` 与分页标记）、`word/styles.xml`、`word/numbering.xml`、`word/comments.xml`、`word/header*.xml` 与 `word/footer*.xml`（暂不纳入脚注与尾注）。
   - 输出按阅读顺序排列的扁平节点列表 `blocks`、表格索引 `tables`、批注列表 `comments`、分节列表 `sections` 与元信息 `meta`；节点保留 `effective` 有效值、`direct_keys` 直接覆盖清单与 `mixed` 混合标记。
   - 跨容器仅附精简位置线索（表格行列与对应列表头、批注编号、页眉页脚与文本框节号和容器编号）。
   - 教师规范文档不截断文字；学生报告单段超过 400 字时保留前 400 字并标注总字数与省略提示。
   - 平时整份清单一次输出；估算总字符数超过 20000 字符时按章节标题或表格边界切块（不拆分同一张表格），相邻块保留末尾 3 段重叠。
   - 遇到旧版 `.doc` 时，仅当 Windows 本机检测到可调用的 Microsoft Word 才尝试静默另存为临时 `.docx`（绝不覆盖原件），否则提示学生手动另存为 `.docx`。
2. **规则与证据模块（`dev/haut-report-assistant/scripts/rules.py`）**：
   - 识别字典保留 `format-guide.md` 全部 55 个独立平级对象标识（无对象组、无继承），明确划分为 `CORE_OBJECTS`（15 个可检查与修改的高频核心对象）、`PROTECTED_READONLY_OBJECTS`（`header`、`footer`，只读防误改保护）与其余 38 个仅识别标注对象（`recognize_only`）。
   - 规则校验严格区分三态：未规定（省略键）、明确关闭（`false`）、歧义待确认（保留原文，不推定为 `false` 或 `0`）。
   - 规则顶层保留 `evidences` 与 `conflicts`；同一项同时存在 `explicit`（教师自然语言描述）与 `implicit`（自身底层格式）时优先采用 `explicit` 并保留被覆盖项在 `evidences`；跨材料明文矛盾或无法消解的冲突聚合进 `conflicts`，未确认前不写入生效规则。
   - 继续使用自然语言指南加 Python 标准库校验函数，不引入正式 JSON Schema 文件或第三方校验库。
   - 兼容 `v0.1` 的 `{"source", "size_pt"}` 演示规则输入。
3. **检查、局部修改与复查入口（`dev/haut-report-assistant/scripts/report.py`）**：
   - 保留 `check` 与 `apply` 命令行子命令并兼容既有 `demo.docx`、`demo.json` 行为。
   - 覆盖高频核心对象（一级至四级标题、正文、代码、图片与图题、表格与表题、表格文字、目录标题与正文、参考文献标题与正文、页眉页脚防误改校验）。
   - 覆盖 P0 属性（中文字体、英文字体、字号、加粗、文字颜色、水平对齐、左缩进、右缩进、首行与悬挂缩进、行距模式与数值、段前间距、段后间距）及可通过 OOXML 准确读写的 P1 项（段前分页、与下段同页、段中不分页、连续空行、编号形式与间隔、目录对应文字核验、图题表题相对顺序）；真实渲染分页结果统一标记为「需渲染复核」。
   - 保留底层原始单位（字号半磅/磅，按半磅精确匹配无容差；边距与长度 `twip` 与厘米，容差 `0.02` 厘米；字符缩进百分之一字符，容差 `0.05` 字符；行距与段距容差 `0.05` 磅，多倍行距与行单位段距容差 `0.01`），不四舍五入覆盖原始实测值。
   - 保持安全底线：SHA-256 `revision` 校验、不改共享样式、只写用户选定节点、独占模式 `"xb"` 拒写覆盖、写入后重新读取并核验未选项及页眉页脚字节/结构一致性。
4. **打包清单与技能说明（`dev/tools.py`、`dev/haut-report-assistant/SKILL.md`）**：
   - 将 `scripts/docx_reader.py`、`scripts/rules.py` 与完整的 `references/format-guide.md` 加入 `dev/tools.py` 的 `FILES` 打包清单。
   - 更新 `SKILL.md` 说明按需只读取 `references/format-guide.md` 对应对象章节、区分 `.doc` 与 PDF 辅助边界（PDF 仅只读辅助提取并标记待学生确认）、执行两阶段确认与 P1 渲染复核提示。

## 非目标

- 不处理 P2 项（任务书同栏细微缩进差异、图片裁切、复杂跨页视觉排版）。
- 不引入任何第三方 Python 包（仅使用标准库；旧版 `.doc` 转换仅可选调用 Windows 本机既有 Microsoft Word）。
- 不代写、润色或评价学生报告正文内容，也不更改代码内部空白与标点。
- 不在本轮引入正式 JSON Schema 校验文件，不修改全局 Word 样式以实现局部修复。
- 不改动参考仓库目录 `references/`、早期自测技能 `haut-skill-test/`，不自动向学生分发任何会话记录或本机配置。

## 风险与客观限制

1. **PDF 解析限制**：WorkBuddy 宿主内置 PDF 命令行工具此前返回退出码 `127`，且 PDF 页面视觉解析尚未验证；因此 PDF 仅作为只读辅助提取来源，提取结果必须由学生确认，并在 WorkBuddy 实机环境中复测。
2. **渲染分页限制**：纯 Python 标准库读取 OOXML 无法得到真实分页落点、页码与跨页视觉效果；涉及真实排版结果的 P1 检查统一输出「需渲染复核」。
3. **旧版 `.doc` 限制**：自动转换依赖学生 Windows 本机安装的 Microsoft Word；无 Word 或转换失败时必须明确提示学生手动另存为 `.docx`。
4. **技能积分成本**：WorkBuddy 单次自测曾消耗 `6.53` 积分；因此通过扁平节点清单、跨容器精简线索、学生报告 400 字截断以及在 `SKILL.md` 中要求按需读取 `format-guide.md` 章节来控制上下文开销。
