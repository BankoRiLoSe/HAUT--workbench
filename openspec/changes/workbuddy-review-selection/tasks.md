# Tasks — workbuddy-review-selection

apply_mode: turbo

任务文件均相对业务仓库。每项先写合成测试，记录失败及预期；GREEN 为复现命令，turbo 在末尾集中执行。测试类位于 dev/tests，命令在业务仓库根目录运行，用 WorkBuddy 内置 Python 替代不可用的 python。第六项的自动测试只能验证说明和命令合同，真实对话另验。

## 任务依赖关系

| 任务 | 前置 | 原因 |
| --- | --- | --- |
| 1 | 无 | 确定实测值 |
| 2 | 1 | 固定可选条件 |
| 3 | 2 | 用同一批证据生成编号 |
| 4 | 3 | 固定选择范围 |
| 5 | 4 | 校验并执行计划 |
| 6 | 5 | 汇合并检查发布包 |

单个功能分支和工作树串行完成。前五项共享 report.py 及状态契约，第六项依赖完整命令，不能并行改动。样例设计可独立准备。任一上游接口变化先同步规格再继续。统一验证用 .\dev\run.cmd pack，要求全量测试通过、退出码 0、压缩包内容与白名单一致；集中审查通过后才批量勾选。

## 实施任务

- [x] Task 1: 判定继承格式与单位差异
  - type: code
  - 色标：🔴
  - files: dev/haut-report-assistant/scripts/docx_reader.py, dev/haut-report-assistant/scripts/report.py, dev/tests/test_effective_format.py
  - RED: 先用下列 unit 或 integration 测试复现缺失行为，基线失败应指向判定继承格式与单位差异。
    - 正常：report.check_v2（dev/tests/test_effective_format.py）断言标题样式沿用两端对齐且规则为左对齐，返回实际两端对齐和差异。
    - 终止：report.check_v2（dev/tests/test_effective_format.py）断言空规则表返回零项默认判定。
    - 异常：report.check_v2（dev/tests/test_effective_format.py）断言样式链循环且无有效值，返回待确认。
    - 边界：report.check_v2（dev/tests/test_effective_format.py）断言21 磅与 2 字符、7.8 磅与半行均返回待确认。
    - 顺序：report.check_v2（dev/tests/test_effective_format.py）断言直接左对齐覆盖继承值，返回匹配且不写文档。
  - GREEN: python -X utf8 -B -m unittest discover -s dev/tests -p "test_effective_format.py" -v，期望至少 5 项测试且输出 OK。
  - ASSERT: 直接左对齐覆盖继承值，返回匹配且不写文档。失败路径创建报告副本 0 次。
  - DoD: 对照 R1 的五个场景检查测试结果，标题样式沿用两端对齐且规则为左对齐，返回实际两端对齐和差异，失败数为 0。

- [x] Task 2: 区分规则证据与确认状态
  - type: code
  - 色标：🔴
  - files: dev/haut-report-assistant/scripts/rules.py, dev/haut-report-assistant/scripts/report.py, dev/tests/test_source_status.py
  - RED: 先用下列 unit 或 integration 测试复现缺失行为，基线失败应指向区分规则证据与确认状态。
    - 正常：report.review（dev/tests/test_source_status.py）断言确认 PDF 字号证据后，返回 22 磅和小四的可选差异。
    - 终止：report.review（dev/tests/test_source_status.py）断言未确认 PDF 时返回预览，可选数为 0。
    - 异常：report.review（dev/tests/test_source_status.py）断言冲突或来源缺失时返回诊断，不产生可写项。
    - 边界：report.review（dev/tests/test_source_status.py）断言模板示范给出实测依据，教师明文优先且未引用被覆盖证据。
    - 顺序：report.review（dev/tests/test_source_status.py）断言切换确认范围后重新生成版本，旧版本计划调用写入 0 次。
  - GREEN: python -X utf8 -B -m unittest discover -s dev/tests -p "test_source_status.py" -v，期望至少 5 项测试且输出 OK。
  - ASSERT: 切换确认范围后重新生成版本，旧版本计划调用写入 0 次。失败路径创建报告副本 0 次。
  - DoD: 对照 R2 的五个场景检查测试结果，确认 PDF 字号证据后，返回 22 磅和小四的可选差异，失败数为 0。

- [x] Task 3: 生成可溯源的学生明细
  - type: code
  - 色标：🟡
  - files: dev/haut-report-assistant/scripts/report.py, dev/tests/test_student_review.py
  - RED: 先用下列 unit 或 integration 测试复现缺失行为，基线失败应指向生成可溯源的学生明细。
    - 正常：report.review（dev/tests/test_student_review.py）断言正文返回章节、摘录、规范文件、定位和原文。
    - 终止：report.review（dev/tests/test_student_review.py）断言无渲染依据时输出不含推测页码。
    - 异常：report.review（dev/tests/test_student_review.py）断言缺原文时输出缺失说明，不伪造引语。
    - 边界：report.review（dev/tests/test_student_review.py）断言重复摘录、空段和无题注表格均返回可区分位置，表格给行列。
    - 顺序：report.review（dev/tests/test_student_review.py）断言同段两项差异输出一个位置和两项属性，生成一次明细，无内部编号和原始参数。
  - GREEN: python -X utf8 -B -m unittest discover -s dev/tests -p "test_student_review.py" -v，期望至少 5 项测试且输出 OK。
  - ASSERT: 同段两项差异输出一个位置和两项属性，生成一次明细，无内部编号和原始参数。失败路径创建报告副本 0 次。
  - DoD: 对照 R3 的五个场景检查测试结果，正文返回章节、摘录、规范文件、定位和原文，失败数为 0。

- [x] Task 4: 生成逐属性选择计划
  - type: code
  - 色标：🔴
  - files: dev/haut-report-assistant/scripts/report.py, dev/tests/test_selection_plan.py
  - RED: 先用下列 unit 或 integration 测试复现缺失行为，基线失败应指向生成逐属性选择计划。
    - 正常：report.plan（dev/tests/test_selection_plan.py）断言同段字号和行距选字号，返回一个动作及保留行距的摘要。
    - 终止：report.plan（dev/tests/test_selection_plan.py）断言空选时返回终止，不创建副本。
    - 异常：report.plan（dev/tests/test_selection_plan.py）断言未知、重复、不可选编号均返回错误，写入 0 次。
    - 边界：report.plan（dev/tests/test_selection_plan.py）断言类别与逐项展开同一选择时返回相同动作集。
    - 顺序：report.plan（dev/tests/test_selection_plan.py）断言原件或映射变化后旧编号返回失效，复述计划前写回 0 次。
  - GREEN: python -X utf8 -B -m unittest discover -s dev/tests -p "test_selection_plan.py" -v，期望至少 5 项测试且输出 OK。
  - ASSERT: 原件或映射变化后旧编号返回失效，复述计划前写回 0 次。失败路径创建报告副本 0 次。
  - DoD: 对照 R4 的五个场景检查测试结果，同段字号和行距选字号，返回一个动作及保留行距的摘要，失败数为 0。

- [x] Task 5: 按已确认计划写回并复查
  - type: code
  - 色标：🔴
  - files: dev/haut-report-assistant/scripts/report.py, dev/tests/test_selected_apply.py
  - RED: 先用下列 unit 或 integration 测试复现缺失行为，基线失败应指向按已确认计划写回并复查。
    - 正常：report.apply_v2（dev/tests/test_selected_apply.py）断言仅选字号时输出新副本，行距、缩进、正文及原件保持不变。
    - 终止：report.apply_v2（dev/tests/test_selected_apply.py）断言缺确认或同时传计划及整段编号，返回错误且零副本。
    - 异常：report.apply_v2（dev/tests/test_selected_apply.py）断言计划篡改、复查失败或路径已存在时返回错误，不覆盖。
    - 边界：report.apply_v2（dev/tests/test_selected_apply.py）断言安全空段删除后映射正确，保护段和删除编辑冲突均拒绝。
    - 顺序：report.apply_v2（dev/tests/test_selected_apply.py）断言成功时内存复查 1 次再独占写入 1 次，旧接口回归通过。
  - GREEN: python -X utf8 -B -m unittest discover -s dev/tests -p "test_selected_apply.py" -v，期望至少 5 项测试且输出 OK。
  - ASSERT: 成功时内存复查 1 次再独占写入 1 次，旧接口回归通过。拒绝路径不触碰已有输出。
  - DoD: 对照 R5 的五个场景检查测试结果，仅选字号时输出新副本，行距、缩进、正文及原件保持不变，失败数为 0。

- [x] Task 6: 约束宿主交互并验证发布包
  - type: code
  - 色标：🟡
  - files: dev/haut-report-assistant/SKILL.md, dev/haut-report-assistant/references/AGENTS.md, dev/tests/test_workbuddy_flow.py, dev/tools.py, dev/README.md, dev/PROGRESS.md, dev/haut-report-assistant/scripts/read.py
  - RED: 先用下列 unit 或 integration 测试复现缺失行为，基线失败应指向约束宿主交互并验证发布包。
    - 正常：test_workbuddy_flow.test_contract（dev/tests/test_workbuddy_flow.py）断言解包后合成样例依次返回明细、计划、局部修改副本。
    - 终止：test_workbuddy_flow.test_contract（dev/tests/test_workbuddy_flow.py）断言仅查看或取消时输出零副本。
    - 异常：test_workbuddy_flow.test_contract（dev/tests/test_workbuddy_flow.py）断言宿主说明明确禁止自建脚本，超范围操作返回手动说明。
    - 边界：test_workbuddy_flow.test_contract（dev/tests/test_workbuddy_flow.py）断言无原生按钮时输出编号并等待选择，含糊意愿不得代答。
    - 顺序：test_workbuddy_flow.test_contract（dev/tests/test_workbuddy_flow.py）断言发布包示例命令按展示、选择、复述、确认顺序执行，确认前写回 0 次。
    - 底稿：read.main（dev/tests/test_workbuddy_flow.py）断言旧版转换底稿字节一致，同名重试不覆盖。
  - GREEN: python -X utf8 -B -m unittest discover -s dev/tests -p "test_workbuddy_flow.py" -v，期望至少 5 项测试且输出 OK。
  - ASSERT: 发布包示例命令按展示、选择、复述、确认顺序执行，确认前写回 0 次。拒绝路径不触碰已有输出。
  - DoD: 对照 R6 的五个场景检查测试结果，解包后合成样例依次返回明细、计划、局部修改副本，失败数为 0。
