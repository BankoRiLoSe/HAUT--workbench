# Spec — docx-reader

定义 `dev/haut-report-assistant/scripts/docx_reader.py` 的只读 DOCX 多部件解析、扁平中间表示输出、节点编号规则、文本截断、长文档切块及可选 `.doc` 转换契约。

## ADDED Requirements

### Requirement: 多部件只读解析与安全校验

解析器 MUST 使用 Python 标准库只读打开 `.docx` 压缩包，拒绝损坏压缩包（`BadZipFile`）、加密文件、缺少常规 `w` 命名空间前缀（`http://schemas.openxmlformats.org/wordprocessingml/2006/main`）、包含 `<!DOCTYPE`、重复部件名或 `_xmlsignatures/` 数字签名的文档，并且 SHALL 在不修改原文件的前提下解析 `word/document.xml`（含表格 `w:tbl`、文本框 `w:txbxContent`、图片 `w:drawing`、域代码、分节 `w:sectPr` 与分页标记）、`word/styles.xml`、`word/numbering.xml`、`word/comments.xml`、`word/header*.xml` 与 `word/footer*.xml`（暂不纳入脚注与尾注）。

#### Scenario: 读取包含表格、编号、批注与页眉页脚的合成 DOCX

- **GIVEN** 一份包含正文段落、表格单元格、自动编号、批注、文本框、分节边距及页眉页脚的合法 `.docx` 文档
- **WHEN** 调用 `docx_reader.read_docx(path, mode="report")`
- **THEN** 返回字典顶层 MUST 包含 `blocks`、`tables`、`comments`、`sections` 与 `meta`
- **AND** `meta.sha256` 等于原文件原始字节的 SHA-256 摘要，且原文件字节与修改时间未改变

#### Scenario: 拒绝非法或带安全风险的输入

- **GIVEN** 一份包含 `<!DOCTYPE`、重复压缩部件名、`_xmlsignatures/`、损坏 ZIP 或非标准 `w` 命名空间的 `.docx` 文件
- **WHEN** 调用 `docx_reader.read_docx(path)`
- **THEN** 解析器 MUST 抛出 `ValueError`（损坏 ZIP 抛出 `ValueError` 或 `BadZipFile`）并说明拒绝原因，不得继续解析

### Requirement: 稳定节点字符串编号与有效值分离

解析器 MUST 为 `blocks` 中每个节点分配唯一、可回定位的字符串 `id`（全部从 `1` 开始编号）：
- 主文档直接段落：`p:<n>`（如 `p:42`）
- 表格单元格段落：`t:<ti>/r:<ri>/c:<ci>/p:<pi>`（如 `t:1/r:3/c:1/p:1`）
- 文本框段落：`tbx:<bi>/p:<pi>`
- 页眉与页脚段落：`hdr:<si>/p:<pi>` 与 `ftr:<si>/p:<pi>`

解析器 MUST 沿着 `basedOn` 样式继承链（带环路检测）与 `docDefaults` 解析每个段落及文本片段（Run）的最终有效格式值 `effective`，同时 MUST 通过 `direct_keys` 列表标明段落或文本片段上直接设置的格式属性名，并在同段存在多个不一致取值时将对应属性标记为 `"mixed"`。

#### Scenario: 区分样式继承值与手动关闭加粗

- **GIVEN** 正文默认样式定义了加粗为真，而目标段落的 `w:rPr` 明确写入 `<w:b w:val="0"/>`
- **WHEN** 解析该段落
- **THEN** `effective.bold` 应为 `False`
- **AND** `"bold"` MUST 出现在 `direct_keys` 中

#### Scenario: 同段混合字号

- **GIVEN** 同一段落内两个文本片段分别显式设置为 `10.5` 磅和 `12` 磅
- **WHEN** 解析该段落
- **THEN** `effective.size_pt` 应为 `"mixed"`，且 `"size_pt"` 出现在 `direct_keys` 中

### Requirement: 扁平节点清单与精简跨容器上下文

解析器 MUST 以阅读顺序输出扁平数组 `blocks`，每个节点含 `id`、`text`、`location`、`style`、`effective`、`direct_keys` 与 `flags`。表格内段落 MUST 仅附 `table_id`、`row`、`col` 与对应列表头文字 `header`（取该表格第 1 行对应列拼接文本，为空时置空字符串 `""`，不重复整表全文）；带批注段落 MUST 仅附 `comment_ids`（正文统一存顶层 `comments`）；页眉页脚与文本框段落 MUST 仅附对应节号与容器编号。

#### Scenario: 表格单元格段落位置线索

- **GIVEN** 一张第 1 行为表头（第 1 列为「主要内容」）的表格，其第 3 行第 1 列包含段落文字
- **WHEN** 调用 `docx_reader.read_docx(path)`
- **THEN** 该段落节点的 `id` 为 `"t:1/r:3/c:1/p:1"`，`location` 包含 `table_id`、`row=3`、`col=1` 与 `header="主要内容"`
- **AND** 该节点不重复嵌入整张表的其他行文本

### Requirement: 分场景文本截断与长文档切块

解析器在 `mode="spec"`（教师规范文档）下 MUST 保留完整段落文字不截断；在 `mode="report"`（学生报告）下 MUST 对不超过 400 字的段落保留全文，对超过 400 字的段落截取前 400 字并标注 `truncated=True` 与 `total_chars`。默认整份清单一次输出；当调用 `docx_reader.chunk_document(doc, max_chars=20000, overlap=3)` 且估算字符数超过 `20000` 时，MUST 按章节标题或表格边界切块且不拆分同一张表格，相邻两块保留末尾 3 段重叠参考。

#### Scenario: 规范文档与学生报告的截断差异

- **GIVEN** 一段 600 字的格式说明段落与一段 600 字的学生报告代码段落
- **WHEN** 分别以 `mode="spec"` 与 `mode="report"` 读取
- **THEN** `mode="spec"` 保留全部 600 字且 `truncated` 为假
- **AND** `mode="report"` 保留前 400 字，`truncated` 为真，并记录 `total_chars=600`

#### Scenario: 超长报告切块不拆分表格

- **GIVEN** 估算字符数超过 `20000` 且包含跨边界表格的文档清单
- **WHEN** 调用 `docx_reader.chunk_document(doc, max_chars=20000, overlap=3)`
- **THEN** 返回多个分块，同一 `table_id` 的全部单元格段落 MUST 位于同一分块内，且相邻两块共享末尾 3 段参考

### Requirement: 旧版 `.doc` 可选转换边界与资源清理

当输入文件后缀为 `.doc` 时，解析器 MUST 先检测当前是否为 Windows 平台且本机存在可调用的 Microsoft Word；仅在条件满足时通过系统临时目录静默另存为 `.docx` 再调用只读解析（绝不覆盖或修改原 `.doc` 文件）。转换完成或发生异常后，解析器 MUST 在 `finally` 逻辑中关闭文档、退出 Word 应用实例并清理临时 `.docx` 文件，防止残留后台 `WINWORD.EXE` 进程。未检测到 Word 或转换失败时，MUST 抛出清晰提示要求学生手动另存为 `.docx`。

#### Scenario: 非 Windows 或未检测到 Word 时回退提示

- **GIVEN** 输入为 `.doc` 文件，且注入的 Word 探测桩返回不可用
- **WHEN** 调用 `docx_reader.convert_doc_to_temp_docx(path)`
- **THEN** 函数抛出 `RuntimeError`，错误信息包含「另存为 .docx」，且原 `.doc` 文件字节未改变

## Verification: 验收

- [ ] 在业务仓库根目录运行 `python -m unittest dev/tests/test_docx_reader.py` 全部通过（含合成 DOCX、损坏/非标准命名空间拒绝、样式环路、混合格式、表格位置、批注去重、400 字截断、20000 字切块与 `.doc` 降级及清理）
- [ ] `docx_reader.py` 仅导入 Python 标准库模块
