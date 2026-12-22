# Spec — report-checker

定义 `dev/haut-report-assistant/scripts/report.py` 的新旧接口契约、命令行路由、`--targets` 映射结构、单位容差比对、P0 核心属性与 P1 可机检项、受保护空段拒绝、页眉页脚只读防误改校验及写后稳定复查契约。

## ADDED Requirements

### Requirement: 新旧接口兼容与命令行路由

`report.py` MUST 保留既有 `v0.1` 函数签名与返回结构以兼容 `dev/tools.py` 与未修改的 `dev/tests/test_report.py`：`get_rules(path)`、`inspect(raw, rule)` 与 `apply(raw, rule, revision, ids, out)`（整数段号）。

同时 `report.py` MUST 新增 `v0.2` 模块函数：
- `values_match(unit_kind, actual, expected)`
- `check_v2(raw, rules_doc, targets=None)`
- `apply_v2(raw, rules_doc, revision, selected_ids, out, targets=None)`

命令行 `check` 与 `apply` 路由规则：当 `--rules` 为 `v0.1` 格式（`{"source", "size_pt"}`）且未传入 `--targets` 时，走 `v0.1` 分支（`--ids` 按整数段号解析）；当 `--rules` 为 `v0.2` 格式（含 `objects`、`evidences`、`conflicts`）或传入 `--targets` 时，走 `v0.2` 分支（`--ids` 按 `docx_reader` 定义的字符串节点 `id` 解析，如 `p:2`、`t:1/r:3/c:1/p:1`）。

`--targets` JSON 精确结构为扁平对象映射 `{ "<node_id>": "<object_id>" }`（例如 `{"p:2": "body", "p:5": "heading_1", "t:1/r:2/c:1/p:1": "table_text"}`）。若出现未知 `object_id` 或将 `PROTECTED_READONLY_OBJECTS`（`header`、`footer`）选入修改列表，MUST 抛出 `ValueError`。

### Requirement: 单位保留与容差比对

检查器在比对实测值与目标值时 MUST 保留底层原始测量值（绝不四舍五入覆盖原值）。`values_match(unit_kind, actual, expected)` MUST 支持以下单位键名与容差：
- `size_pt`：半磅精确匹配（无容差，`actual == expected`）。
- `margin_cm` 与 `length_cm`：同时保留原始 `twip` 整数与厘米，按厘米比对容差 `0.02`。
- `indent_chars`：保留百分之一字符原值，容差 `0.05` 字符。
- `line_pt` 与 `space_pt`：按磅比对，容差 `0.05` 磅。
- `line_mult`：多倍行距与行单位段距（如 `w:beforeLines`/`w:afterLines` 换算为行数）按倍数/行数比对，容差 `0.01`。若实测单位与目标单位不一致（例如「0.5 行」对照「6 磅」），不得擅自按字体估算换算，MUST 标为待确认。

#### Scenario: 边距舍入差在容差内判为匹配

- **GIVEN** 目标左边距为 `3.18` 厘米，文档底层 `twip` 换算后为 `3.175` 厘米（差值 `0.005` 厘米）
- **WHEN** 调用 `report.values_match("margin_cm", 3.175, 3.18)`
- **THEN** 返回 `True` 且检查结果保留实测原值 `3.175` 与 `twip` 整数不变

#### Scenario: 字符缩进超出容差判为差异

- **GIVEN** 目标首行缩进为 `2.0` 字符，文档实测值为 `1.72` 字符（差值 `0.28` 字符）
- **WHEN** 调用 `report.values_match("indent_chars", 1.72, 2.0)`
- **THEN** 返回 `False` 并报告差值

### Requirement: P0 全属性检查与局部修改

检查器 MUST 支持对 `CORE_OBJECTS`（15 个可修改核心对象）检查并按选定节点 ID 局部修改 P0 属性：`font_zh`、`font_en`、`size_pt`、`bold`、`color`、`alignment`、`left_indent`、`right_indent`、`special_indent`（首行或悬挂）、`line_spacing`（单倍、多倍、固定值、最小值）、`space_before` 与 `space_after`。修改 MUST 直接写入目标段落或文本片段（Run）的属性节点，严禁修改 `word/styles.xml` 中的共享样式，并保留未选中节点与文本内容完全不变。

#### Scenario: 只改选中段落的多属性且不动共享样式

- **GIVEN** 一份包含共用正文样式的第 2、3 段与手动覆盖字号且含局部加粗的第 4 段的合成报告
- **WHEN** 仅选中 `p:2` 与 `p:4` 调用 `report.apply_v2` 将 `size_pt` 改为 `12`、`font_zh` 改为 `宋体`、`line_spacing` 改为 `1.5` 倍
- **THEN** 第 2、4 段按要求更新且第 4 段局部加粗保留
- **AND** 第 3 段 XML 与 `word/styles.xml` 字节完全保持不变

### Requirement: P1 可机检项、受保护空段拒绝与稳定写后复查

检查器 MUST 支持以下可通过 OOXML 准确读写的 P1 项：段前分页（`page_break_before`）、与下段同页（`keep_with_next`）、段中不分页（`keep_together`）、连续空行检测与按选中 ID 移除、编号形式与编号后间隔核验、目录条目与正文标题文字对应核验、图题与表题相对顺序核验。对真实分页落点、跨页视觉效果和最终页码，检查器 MUST 统一标注状态为 `"needs_render_review"`（需渲染复核），不得虚报为已通过。

删除连续空段的安全约束：空段若包含 `w:sectPr`、`w:br`、`w:drawing`、`w:pict`、`w:object`、`w:fldChar`、`w:instrText`、`w:bookmarkStart`、`w:bookmarkEnd`、`w:commentRangeStart`、`w:commentRangeEnd` 中任一结构节点，MUST 标记为 `"protected_blank"` 并拒绝删除。

写后复查约束：当发生段落删除导致后续节点位置前移时，`apply_v2` 的写后复查 MUST 按「删除前过滤掉被删节点 ID 后的存活序列」与删除后序列逐项比对（而不是按原始下标等长 `zip`），确保所有存活且未选中的段落 XML 与修改前完全一致，且 `after_count == before_count - len(deleted_ids)`。

#### Scenario: 检测连续空行与分页开关并拒删受保护空段

- **GIVEN** 一份包含 3 个普通连续空段、1 个含 `w:sectPr` 的空段以及未开启 `page_break_before` 的一级标题的合成报告
- **WHEN** 执行 `report.check_v2`
- **THEN** 普通连续空段被报告为 P1 可选移除差异项，含 `w:sectPr` 的空段被标为 `"protected_blank"` 且若在 `apply_v2` 中被选中则抛出 `ValueError` 拒写
- **AND** 「章标题实际是否落在新页顶部」输出为 `"needs_render_review"`

#### Scenario: 页眉页脚防误改校验与写后复查

- **GIVEN** 一份包含页眉「数据库课程设计」与页脚页码的报告
- **WHEN** 执行 `report.apply_v2` 仅修改正文段落
- **THEN** 输出副本的所有 `word/header*.xml` 与 `word/footer*.xml` 字节与原件完全一致
- **AND** `verified` 仅在重新解析比对全部存活节点一致、未选项未变且以 `"xb"` 独占写入后返回 `True`

## Verification: 验收

- [ ] `.\dev\run.cmd test` 全部通过（含未修改的 `dev/tests/test_report.py` 既有 5 项测试及新增测试，退出码 `0`）
- [ ] `.\dev\run.cmd pack` 生成包含 `SKILL.md`、`assets/demo.docx`、`references/demo.json`、`references/format-guide.md`、`scripts/docx_reader.py`、`scripts/rules.py`、`scripts/report.py` 的有效 zip 包且 CRC 校验通过
