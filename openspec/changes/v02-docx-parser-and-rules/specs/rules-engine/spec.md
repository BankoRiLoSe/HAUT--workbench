# Spec — rules-engine

定义 `dev/haut-report-assistant/scripts/rules.py` 的 55 对象识别字典、三态规则校验、最小字段契约、`explicit` 优先证据归并、冲突聚合与 `v0.1` 兼容性契约。

## ADDED Requirements

### Requirement: 55 个独立对象标识与三档启用分类

规则模块 MUST 内置与 `references/format-guide.md` 全部 55 个章节标题严格一致的平级独立对象标识 `OBJECT_CATALOG`（无对象组、无继承、无 `.` 分隔符），并严格划分为三个互不重叠的集合：
- `CORE_OBJECTS`（15 个可检查且可局部修改的核心对象）：`heading_1`、`heading_2`、`heading_3`、`heading_4`、`body`、`code`、`figure`、`figure_caption`、`table`、`table_caption`、`table_text`、`toc_title`、`toc_body`、`references_title`、`references_body`。
- `PROTECTED_READONLY_OBJECTS`（2 个只读防误改保护对象，本版严禁自动修改）：`header`、`footer`。
- `RECOGNIZE_ONLY_OBJECTS`（其余 38 个仅做识别标注、暂未接入自动检查修改的对象，状态为 `"recognize_only"`）。

#### Scenario: 查询对象字典完整性与三档分类互斥

- **GIVEN** `rules.OBJECT_CATALOG` 与 `references/format-guide.md` 已加载
- **WHEN** 检查对象总数、与指南标题对照及三档集合关系
- **THEN** `OBJECT_CATALOG` 数量 MUST 等于 `55` 且与 `format-guide.md` 的 55 个对象标识集合完全一致（无 `.` 分隔符）
- **AND** `CORE_OBJECTS`（15）、`PROTECTED_READONLY_OBJECTS`（2：`header`、`footer`）与 `RECOGNIZE_ONLY_OBJECTS`（38）两两无交集且并集等于 `OBJECT_CATALOG`

### Requirement: 最小规则、证据与冲突字段契约

规则文档 JSON 顶层 MUST 包含 `objects`、`evidences` 与 `conflicts` 三个字段：
- `evidences[]` 单条最小字段：`id`（字符串）、`object_id`（合法对象标识）、`section`（`"format"` 或 `"constraints"`）、`key`（合法属性或约束名）、`value`（规范化取值或歧义时 `None`）、`raw`（原文片段字符串）、`origin`（`"explicit"`、`"implicit"` 或 `"inferred"`）、`source`（来源文件名）、`locator`（段落 `id` 或位置说明）、`overridden_by`（被更高优先级证据覆盖时填入对方 `id`，否则 `None`）。
- `conflicts[]` 单条最小字段：`id`（字符串）、`object_id`、`section`、`key`、`reason`（`"ambiguous_value"`、`"explicit_conflict"` 或 `"inferred_unconfirmed"`）、`candidates`（候选列表，每项含 `evidence_id`、`value`、`raw`、`origin`、`source`、`locator`）。
- `objects`：仅包含已确认且无冲突的生效规则 `{ "<object_id>": { "format": { ... }, "constraints": { ... } } }`。

### Requirement: 三态规则表达与数值校验

规则校验器 MUST 严格区分三种状态：未规定（对象下省略该属性或约束键）、明确关闭（布尔值 `false`）、歧义待确认（全部归入顶层 `conflicts` 且 `reason="ambiguous_value"`，保留原文 `raw`，绝不自动转换为 `false` 或 `0`，不另设 `pending` 字段）。字号 MUST 校验为 `[1, 1638]` 的整数或半磅小数；未知对象或未知属性 MUST 抛出 `ValueError`；`v0.1` 仅含 `{"source", "size_pt"}` 的 JSON MUST 可通过 `rules.load_rules(path)` 兼容读取。

#### Scenario: 短横线歧义归入 `conflicts` 且不得转为 false 或 0

- **GIVEN** 一条来自格式汇总表的证据，其 `raw` 为 `"—"` 且标记为歧义
- **WHEN** 调用 `rules.resolve_rules(evidences)`
- **THEN** 该属性不得出现在对应对象的 `format` 或 `constraints` 生效字段中
- **AND** 顶层 `conflicts` 必须包含一条 `reason="ambiguous_value"` 且候选 `raw="—"` 的记录

#### Scenario: 兼容 v0.1 演示规则

- **GIVEN** 既有 `references/demo.json`（仅含 `source` 与 `size_pt: 12`）
- **WHEN** 调用 `rules.load_rules(path)`
- **THEN** 归一化后的规则结构包含 `objects.body.format.size_pt == 12`，且保留原 `source` 到 `evidences`

### Requirement: 显式优先证据归并与冲突聚合

当同一 `(object_id, section, key)` 同时存在 `explicit`（教师自然语言描述）与 `implicit`（自身底层排版格式）证据时，规则引擎 MUST 优先采用 `explicit` 作为生效候选，同时将已被覆盖的 `implicit` 证据完整保留在顶层 `evidences` 中并填写 `overridden_by`；当仅存在 `implicit` 时采用 `implicit`；当同一优先级存在多个不一致取值（例如跨材料明文冲突）时归入 `conflicts`（`reason="explicit_conflict"`），仅有 `inferred` 未确认证据时归入 `conflicts`（`reason="inferred_unconfirmed"`），且均不得写入生效 `format` 或 `constraints`。

#### Scenario: 同项同时存在显式明文与隐式底层格式

- **GIVEN** Java 模板第 97 段对 `heading_1.size_pt` 提供两条证据：一条 `explicit`（小三，15 磅），一条 `implicit`（说明文字自身 12 磅）
- **WHEN** 调用 `rules.resolve_rules(evidences)`
- **THEN** `objects.heading_1.format.size_pt` 应为 `15`
- **AND** `conflicts` 为空，且 `evidences` 同时保留两条记录并标记 `implicit` 条目 `overridden_by` 指向该 `explicit` 条目

#### Scenario: 两份材料显式明文冲突

- **GIVEN** 两份不同课程材料对 `toc_title.size_pt` 分别提供 `explicit` 证据（`16` 磅与 `15` 磅）
- **WHEN** 调用 `rules.resolve_rules(evidences)`
- **THEN** `objects.toc_title.format` 中不得包含 `size_pt`
- **AND** `conflicts` 必须包含一条 `reason="explicit_conflict"` 且涵盖两个候选值与来源位置的记录

## Verification: 验收

- [ ] 在业务仓库根目录运行 `python -m unittest dev/tests/test_rules.py` 全部通过（含与 `format-guide.md` 55 个对象标题对照、三档互斥、最小字段契约、三态、显式优先、跨材料冲突、`v0.1` 规则兼容与非法输入拒绝）
- [ ] `rules.py` 仅导入 Python 标准库模块，不依赖第三方 JSON Schema 校验库
