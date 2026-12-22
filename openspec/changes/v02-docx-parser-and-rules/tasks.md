# Tasks — v02-docx-parser-and-rules

apply_mode: strict

> 本行必须与 `.helm-state.yaml` 的 `apply_mode` 一致；不一致触发 Reverse Sync。

## 图例

| 标记 | 含义 |
| --- | --- |
| 🟢 | 低风险：单文件、无跨模块、无外部依赖 |
| 🟡 | 中风险：多文件或涉及既有逻辑修改 |
| 🔴 | 高风险：核心链路、多属性 OOXML 写入、兼容契约 |

## 任务依赖关系

```text
Task 1 (docx_reader 基础解析)
  └── Task 2 (docx_reader 扁平 IR、截断、切块、.doc 辅助)
        ├── Task 4 (report.py P0 检查与局部修改)
        │     └── Task 5 (report.py P1 扩展、空段保护与页眉页脚防误改)
        │           └── Task 6 (tools.py FILES 打包清单与新建 test_tools.py)
        └── (经 Task 5 汇合)
Task 3 (rules.py 55 对象、三档互斥、三态、显式优先与冲突)
  └── Task 4
Task 6 ── Task 7 (SKILL.md 流程与边界更新，及 dev/PROGRESS.md 追加记录)
```

- **可并行小组**：`Task 1` 与 `Task 3` 互不共享文件，理论上可并行；因 `apply_mode: strict` 且 `execution_mode: serial`，本轮按 `Task 1 → 2 → 3 → 4 → 5 → 6 → 7` 串行推进。
- **串行原因**：`Task 2` 依赖 `Task 1` 修改同一文件 `docx_reader.py`；`Task 4` 同时依赖 `docx_reader.py` 与 `rules.py` 并重构 `report.py`；`Task 5` 与 `Task 4` 共享 `report.py`；`Task 6` 的 `tools.pack()` 会执行全量测试并打包 `docx_reader.py`、`rules.py` 与 `report.py`，因此依赖 `Task 5` 完成后才能验证；`Task 7` 需等全部脚本与打包校验落定。
- **Git Worktree 分组建议**：单一业务仓 `HAUT软件专业课设报告小助手` 内按单分支串行执行，无需额外创建多个 Worktree。

## Wave 1

- [ ] Task 1: 在 `docx_reader.py` 实现 DOCX 多部件解包与样式编号批注分节解析
  - type: code
  - 色标：🟡
  - files:
    - `dev/haut-report-assistant/scripts/docx_reader.py`
    - `dev/tests/test_docx_reader.py`
  - RED:
    - 正常路径：`docx_reader.read_docx` 读取含正文、表格、编号、批注、文本框、分节及页眉页脚的合成 DOCX，断言返回 `blocks`、`tables`、`comments`、`sections`、`meta` 且 `meta.sha256` 等于原文件 SHA-256，节点 `id` 严格匹配 `p:<n>`/`t:<ti>/r:<ri>/c:<ci>/p:<pi>`/`tbx:<bi>/p:<pi>`/`hdr:<si>/p:<pi>`/`ftr:<si>/p:<pi>` 格式
    - 终止条件：`docx_reader.parse_style_chain` 遇到 `basedOn` 循环引用或空 `styleId` 时立即停止递归，返回已解析值或 `None`，断言无死循环
    - 异常路径：`docx_reader.read_docx` 遇到含 `<!DOCTYPE`、重复部件名、`_xmlsignatures/`、损坏 ZIP 或非标准 `w` 命名空间的文件时抛出 `ValueError`（或损坏 ZIP 抛出 `BadZipFile`），断言报错信息包含拒绝原因
    - 边界条件：`docx_reader.read_docx` 读取样式加粗为真但段落 run 写入 `w:b="0"` 的段落，断言 `effective.bold` 等于 `False` 且 `"bold"` 在 `direct_keys` 中；同段混合 `10.5` 与 `12` 磅时断言 `effective.size_pt` 等于 `"mixed"`
    - 调用次数与顺序：`docx_reader.read_docx` 解析过程中仅使用只读方式打开压缩包，断言原文件字节与修改时间变更次数为 0
  - GREEN:
    - 在业务仓库根目录运行 `.\dev\run.cmd test`（跑通 `test_docx_reader.py` 对应测试方法，全部转绿）
  - ASSERT:
    - 断言 `docx_reader.py` 顶部导入仅含 Python 标准库模块
    - 断言循环 `basedOn` 与缺失可选部件（如无 `comments.xml` 或无 `numbering.xml`）均不抛异常且返回空列表或 `None`
    - 断言混合字号与混合加粗标记为 `"mixed"`，不吞掉 `w:b="0"` 覆盖值
  - DoD:
    - 在业务仓库根目录运行 `.\dev\run.cmd test` 退出码为 `0` 且 `test_docx_reader.py` 对 6 类部件（主文档、样式、编号、批注、页眉、页脚）及不含脚注尾注的断言全部转绿
  - 最小验证:
    - `.\dev\run.cmd test`

- [ ] Task 2: 在 `docx_reader.py` 实现跨容器线索、文本截断、长文档切块与可选 `.doc` 转换
  - type: code
  - 色标：🟡
  - files:
    - `dev/haut-report-assistant/scripts/docx_reader.py`
    - `dev/tests/test_docx_reader.py`
  - RED:
    - 正常路径：`docx_reader.read_docx` 解析带表头表格的第 3 行第 1 列段落与挂批注段落，断言 `id` 为 `"t:1/r:3/c:1/p:1"`、`location` 仅含 `table_id`、`row=3`、`col=1` 与对应列表头文字（无表头时为 `""`）且不重复整表全文，批注段落仅含 `comment_ids` 引用
    - 终止条件：`docx_reader.chunk_document` 接收字符数小于等于 `20000` 的文档清单时直接返回单块 `[doc]`，断言切分次数为 0
    - 异常路径：`docx_reader.convert_doc_to_temp_docx` 在注入的 Word 探测桩返回不可用时抛出 `RuntimeError`，断言错误消息包含 `"另存为 .docx"` 且原 `.doc` 文件未改变，且模拟转换抛错时临时文件清理与退出逻辑均被调用
    - 边界条件：`docx_reader.read_docx` 对 600 字的段落在 `mode="spec"` 下保留完整 600 字且 `truncated` 等于 `False`，在 `mode="report"` 下截断为前 400 字且 `truncated` 等于 `True`、`total_chars` 等于 `600`
    - 调用次数与顺序：`docx_reader.chunk_document` 切分超过 `20000` 字符且含跨边界表格的文档时，断言同一 `table_id` 所有节点位于同一块内且相邻块共享末尾 3 段重叠参考
  - GREEN:
    - 在业务仓库根目录运行 `.\dev\run.cmd test`（`test_docx_reader.py` 全部转绿）
  - ASSERT:
    - 断言 `tables` 索引与 `comments` 列表去重不重复内嵌正文
    - 断言 `convert_doc_to_temp_docx` 使用 mock 或桩验证未检测到 Word 时 COM 转换函数调用 0 次，且已启动时 `finally` 清理调用 1 次
    - 断言 CLI 模式 `python scripts/docx_reader.py <docx> --mode spec` 输出合法 UTF-8 JSON
  - DoD:
    - 在业务仓库根目录运行 `.\dev\run.cmd test` 退出码为 `0` 且覆盖截断、切块、跨容器线索、`.doc` 降级与临时资源清理全部用例
  - 最小验证:
    - `.\dev\run.cmd test`

- [ ] Task 3: 在 `rules.py` 实现 55 对象字典、三档分类、三态校验、显式优先归并与冲突聚合
  - type: code
  - 色标：🟡
  - files:
    - `dev/haut-report-assistant/scripts/rules.py`
    - `dev/tests/test_rules.py`
  - RED:
    - 正常路径：`rules.OBJECT_CATALOG` 解析对照 `dev/haut-report-assistant/references/format-guide.md` 中 55 个对象标题，断言数量等于 `55` 且集合完全一致（无 `.` 分隔符）；断言 `CORE_OBJECTS`（15）、`PROTECTED_READONLY_OBJECTS`（2：`header`、`footer`）与 `RECOGNIZE_ONLY_OBJECTS`（38）两两无交集且并集等于 `OBJECT_CATALOG`
    - 终止条件：`rules.resolve_rules` 接收空证据列表时返回空 `objects`、空 `evidences` 与空 `conflicts`，断言无默认填充值写入
    - 异常路径：`rules.load_rules` 遇到未知对象标识、未知属性名或非法字号 `size_pt=12.3` 时抛出 `ValueError`，断言返回明确字段错误
    - 边界条件：`rules.resolve_rules` 遇到原文为 `"—"` 的歧义证据时不得写入 `format` 或 `constraints` 生效字段，断言归入顶层 `conflicts` 且 `reason="ambiguous_value"`、候选 `raw="—"`；传入 `v0.1` `demo.json` 时归一化为 `objects.body.format.size_pt == 12`
    - 调用次数与顺序：`rules.resolve_rules` 对同一 `(object_id, section, key)` 同时接收 `explicit`（15 磅）与 `implicit`（12 磅）时，断言生效值为 `15` 且 `conflicts` 为空、被覆盖项保留在 `evidences` 并带 `overridden_by`；两份不同材料均提供不一致 `explicit`（16 磅与 15 磅）时，断言生效字段留空且 `conflicts` 记录 `reason="explicit_conflict"`
  - GREEN:
    - 在业务仓库根目录运行 `.\dev\run.cmd test`（`test_rules.py` 全部转绿）
  - ASSERT:
    - 断言返回 JSON 顶层仅含 `objects`、`evidences`、`conflicts`（无 `pending` 字段）
    - 断言每条 `evidences` 含 `id`/`object_id`/`section`/`key`/`value`/`raw`/`origin`/`source`/`locator`/`overridden_by`，每条 `conflicts` 含 `id`/`object_id`/`section`/`key`/`reason`/`candidates`
    - 断言 `rules.py` 仅导入 Python 标准库模块
  - DoD:
    - 在业务仓库根目录运行 `.\dev\run.cmd test` 退出码为 `0` 且上述 5 类用例（含与 `format-guide.md` 55 标题自动对照）全部转绿
  - 最小验证:
    - `.\dev\run.cmd test`

## Wave 2

- [ ] Task 4: 重构 `report.py` 实现 P0 全属性容差检查、局部修改与写后复查
  - type: code
  - 色标：🔴
  - files:
    - `dev/haut-report-assistant/scripts/report.py`
    - `dev/tests/test_report_v2.py`
  - RED:
    - 正常路径：`report.values_match` 断言 `("margin_cm", 3.175, 3.18)` 返回 `True`、`("indent_chars", 1.72, 2.0)` 返回 `False`、`("size_pt", 10.5, 12)` 返回 `False`、`("line_mult", 1.505, 1.5)` 返回 `True`；`report.apply_v2` 仅改选中段 `p:2` 与 `p:4` 的 `size_pt`、`font_zh`、`line_spacing` 后断言新副本复查 `verified == True`
    - 终止条件：`report.apply_v2` 传入空选中集合或与规则完全匹配的段落 ID 时拒绝写入并抛出 `ValueError`，断言输出文件写入 0 次
    - 异常路径：`report.apply_v2` 收到过期 `revision`、未知 `object_id` 的 `targets` 或试图修改 `header`/`footer` 时抛出 `ValueError`；输出路径已存在时抛出 `FileExistsError`，断言原文件与既有输出字节均未修改
    - 边界条件：`report.apply_v2` 修改共用正文样式的第 2 段并保留第 3 段和含局部加粗的第 4 段，断言 `word/styles.xml` 字节完全不变、第 3 段 XML 不变且第 4 段局部加粗保留；行单位段距与磅值目标单位不一致时标为待确认而不擅自换算
    - 调用次数与顺序：`report.apply_v2` 在写入前调用 `docx_reader.read_docx` 检查，在写入后再次读取校验全部节点与页眉页脚，断言复查读取精确执行 1 次；CLI 按 `--rules` 格式与 `--targets` 自动路由至 `v0.1` 或 `v0.2` 分支
  - GREEN:
    - 在业务仓库根目录运行 `.\dev\run.cmd test`（未修改的 `test_report.py` 既有 5 项测试与 `test_report_v2.py` P0 用例全部转绿）
  - ASSERT:
    - 断言 `report.get_rules`、`report.inspect`、`report.apply` 签名与返回结构完全兼容 `v0.1`
    - 断言 `report.py` 从不修改 `word/styles.xml` 中的任何共享样式节点
    - 断言原始测量值（如 `twip`、百分之一字符）在检查报告 JSON 中未被四舍五入覆盖
  - DoD:
    - 在业务仓库根目录运行 `.\dev\run.cmd test` 退出码为 `0`，既有 5 项回归测试不变且 P0 全部 12 项属性通过合成 DOCX 检查与局部修改测试
  - 最小验证:
    - `.\dev\run.cmd test`

- [ ] Task 5: 在 `report.py` 扩展 P1 可机检项、受保护空段拒绝、页眉页脚防误改与稳定写后复查
  - type: code
  - 色标：🔴
  - files:
    - `dev/haut-report-assistant/scripts/report.py`
    - `dev/tests/test_report_v2.py`
  - RED:
    - 正常路径：`report.check_v2` 对含连续 3 个普通空段、未开 `page_break_before` 的一级标题、图题在图片上方、编号间隔缺失和目录标题文字不一致的合成报告，断言精确识别全部对应 P1 差异项
    - 终止条件：`report.check_v2` 面对需要真实排版才能确认的约束（如 `starts_new_page` 实际落点与 `no_orphan_heading`）时停止自动判定，断言输出状态为 `"needs_render_review"` 而非 `"match"` 或 `"different"`
    - 异常路径：`report.apply_v2` 在选中含 `w:sectPr`/`w:br`/`w:drawing`/`w:fldChar`/`w:bookmarkStart` 的空段（`"protected_blank"`）时抛出 `ValueError` 拒删；模拟篡改 `word/header1.xml` 或 `word/footer1.xml` 字节后触发防误改校验抛出 `ValueError` 且不产出副本文件
    - 边界条件：`report.apply_v2` 按用户选中 ID 仅移除指定普通空段并开启 `page_break_before`、`keep_with_next`、`keep_together`，断言未选中的其余空段与代码段内部空白字符保持原样
    - 调用次数与顺序：`report.apply_v2` 删除普通空段后按「过滤被删节点 ID 后的存活序列」逐项比对 XML（而非原始下标 `zip`），断言存活未选段落 100% 字节一致、`after_count == before_count - len(deleted_ids)` 且所有 `word/header*.xml` 与 `word/footer*.xml` 字节不变
  - GREEN:
    - 在业务仓库根目录运行 `.\dev\run.cmd test`（全部单元测试转绿）
  - ASSERT:
    - 断言 `needs_render_review` 项绝不计入「已通过」统计
    - 断言页眉页脚防误改检查覆盖所有 `word/header*.xml` 与 `word/footer*.xml`
    - 断言删除空段后的复查不依赖等长下标 `zip`
  - DoD:
    - 在业务仓库根目录运行 `.\dev\run.cmd test` 退出码为 `0`，覆盖全部 P1 可机检项、受保护空段拒删、存活序列写后复查与页眉页脚保护用例
  - 最小验证:
    - `.\dev\run.cmd test`

## Wave 3

- [ ] Task 6: 更新 `dev/tools.py` 打包清单并在新建 `dev/tests/test_tools.py` 增加打包校验测试
  - type: code
  - 色标：🟢
  - files:
    - `dev/tools.py`
    - `dev/tests/test_tools.py`
  - RED:
    - 正常路径：`tools.FILES` 断言精确包含 `SKILL.md`、`assets/demo.docx`、`references/demo.json`、`references/format-guide.md`、`scripts/docx_reader.py`、`scripts/rules.py`、`scripts/report.py`
    - 终止条件：`tools.pack` 在测试失败桩返回非零时立即停止，断言不生成或覆盖目标 zip 文件
    - 异常路径：`tools.pack` 校验解压后压缩包内若缺失任一 `FILES` 清单项则抛出异常并返回非零状态
    - 边界条件：`tools.pack` 产物压缩包内断言不包含 `dev/PROGRESS.md`、`dev/out/`、`__pycache__/`、`*.pyc` 或任何本机绝对路径文件
    - 调用次数与顺序：`tools.pack` 先执行测试套件再写入 zip 并校验 CRC，断言打包后可从解压临时目录独立执行 `scripts/report.py check`
  - GREEN:
    - 在业务仓库根目录运行 `.\dev\run.cmd pack`（测试全部通过并生成 `dev/dist/haut-report-assistant.zip`）
  - ASSERT:
    - 断言 zip 文件列表中条目集合严格等于 `set(tools.FILES)`
    - 断言 `tools.pack` 退出码为 `0` 且 `zipfile.testzip()` 返回 `None`，且 `dev/tests/test_report.py` 保持未修改状态
  - DoD:
    - 在业务仓库根目录运行 `.\dev\run.cmd pack` 退出码为 `0`，生成的 `dev/dist/haut-report-assistant.zip` 包含全部 7 个清单文件且无冗余开发文件
  - 最小验证:
    - `.\dev\run.cmd pack`

- [ ] Task 7: 更新 `dev/haut-report-assistant/SKILL.md` 交互流程与按需加载约束并追加 `dev/PROGRESS.md`
  - type: docs
  - 色标：🟢
  - files:
    - `dev/haut-report-assistant/SKILL.md`
    - `dev/PROGRESS.md`
  - 验证:
    - 链接与步骤核对：检查 `SKILL.md` 中引用的脚本路径 `scripts/docx_reader.py`、`scripts/rules.py`、`scripts/report.py`、参考文件 `references/format-guide.md`、`--targets` 参数结构说明均存在且与 `tools.py` 清单一致；说明按需只读取 `format-guide.md` 对应对象章节、区分 `.doc` 降级提示与 PDF 仅辅助提取待学生确认、`header`/`footer` 只读防误改保护、受保护空段不可删以及 P1 项「需渲染复核」反馈方式；确认 `dev/PROGRESS.md` 末尾已按只追加规则记录本轮变更
    - 打包复现检查：在业务仓库根目录运行 `.\dev\run.cmd pack` 退出码为 `0`，并核对压缩包根目录 `SKILL.md` 的 YAML 前置元数据含 `name: haut-report-assistant` 与完整 `description`
  - DoD:
    - `SKILL.md` 通过前置元数据校验，`dev/PROGRESS.md` 追加记录完整且不改写旧条目，`.\dev\run.cmd pack` 退出码为 `0`
  - 最小验证:
    - `.\dev\run.cmd pack`
