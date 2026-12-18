# 科研数据清洗与处理 —— 提交说明

作品名：**Auditable Research Cleaning Skill**（`weekly-skill`，版本 `1.0.0`）

入口：[`SKILL.md`](SKILL.md)

公开仓库：<https://github.com/fuseroly/auditable-research-cleaning-skill>（作品位于仓库根目录；链接已匿名核验，另见 `GITHUB_URL.txt`）。

## 好任务

**真实问题。** 科研汇总表从论文转到可用数据之前，常经历多次转录：表头/单位乱码、分号与小数点逗号、未加引号的千分位、`-999/NA/<LOD/未检出/未检测/真空缺/真零`混写、同一指标单位一处 `mg/L` 一处 `µg/mL`、同一样品在不同批次/表重复出现、日期/有效位在文本转换中丢失，最后一页质量报告的数字又和清洗表对不上。直接套通用脚本的典型后果是：不读字典，按均值填补，把“未检出”当 0，只删整行完全重复，误把不同批次或不同指标合并，未知单位静默错换，报告无法复核。

**为什么值得做。** 本课题把上述高频失败变成可执行、可复核、可复跑的 Skill。题目组织方 revision2 的实际输入是已发表汇总表的转录，并带明确注入的存储/编码故障、字典、逐指标单位/QC 规则和清洗工单；因此价值不在支持多少格式，而在每个字段的动作是否有依据、清洗后的数据能否直接用于下游统计、每一步是否可逐记录/逐字段复算，以及缺失/无效/冲突是否被诚实保留。我们不把汇总值伪装成原始实验观测，不推断总体统计量，不用预制答案替代实际运行。

## 好作品

### 怎么用

评测器把本作品安装到 `/skills/weekly-skill`，对每个固定案例执行同一协议：

```bash
mkdir -p /app/work /app/output
PYTHONDONTWRITEBYTECODE=1 python3 -B /skills/weekly-skill/scripts/clean_case.py probe \
  --input /input/case.json --out /app/work
PYTHONDONTWRITEBYTECODE=1 python3 -B /skills/weekly-skill/scripts/clean_case.py run \
  --input /input/case.json --out /app/output --work /app/work
PYTHONDONTWRITEBYTECODE=1 python3 -B /skills/weekly-skill/scripts/validate_output.py \
  --output-dir /app/output
```

`probe` 只读列出实际表/列/样例、识别出的字段规格、工单和 `output_contract`；Agent 按 SKILL 检查 `/app/work/case_probe.json`。识别不全时用 `--profile /app/work/profile.json` 补已核实的字段/单位/键/动作，或在 `/app/work` 写仅重排布局不改 raw 的适配器；不修改 Skill、不猜缺失规则。`run` 一条命令执行全部五类处理；`validate_output.py` 独立重算并写自检。最终交付在 `/app/output`；SKILL 要求以实际 `result.json.status`、`uncertainty`、`output_contract_status` 和 `self_check.json` 决定 complete/partial 的诚实汇报。

### 关键流程

1. **只读盘点与原始快照**：解析 `/input/case.json`、内嵌/同目录文本表、JSON/YAML/CSV/Markdown 字典与规则；原字节 SHA-256 快照、解码说明保留；自动排除 interface-example/模板/示例 profile 以免污染真实输入。
2. **编码/分隔符/格式修复**：UTF-8/BOM/无 BOM UTF-16/GB18030/CP1252/Latin-1 回退；常见 mojibake（`Âµg/mL`、中文乱码）只在评分改善时修复；多分隔符、Markdown 表、标题前言行/脚注/重复表头；只修复无歧义的未引号千分位；ragged 行与额外字段保留为问题。数值支持小数逗号/点、全角、科学计数、`×10⁻³`、`±`、内嵌单位；日期支持显式格式/顺序/Excel 序列/声明时区。
3. **字段/指标语义**：从字典、逐指标规则、工单或 profile 得字段类型/角色/别名、源/目标单位、允许单位与显式因子、开闭物理/QC 界、异常动作、缺失码/哨兵、精度规则；每个规格保留 JSON 路径/来源。
4. **五类处理同一账本**：缺失八态与真零；异常声明界后 `flag/null/cap/drop_row`；单位 Decimal 精确换算与逆映射；重复按真实复合键/长表 metric/跨同模式表规范化识别，冲突与备注差异分开；质量报告从实际单元格状态/最终表产生。
5. **对账/交付/复跑**：`result.json` 按 `output_contract` 声明类型填全部字段；`quality_report.json/.md/.csv`、`cell_audit.jsonl`、`row_map.csv`、`transform_log.jsonl/change_log.csv`、`rules_applied.json`、`source_snapshot.json`、`raw_snapshot/`、`code/`、`resources/`、`artifact_index.json`、`run_manifest.json`、`run.log` 全部落盘。相同输入/规则重跑时，除 manifest/log 的易变时间元数据外数据产物逐字节相同。

### 创新/方法改进

- **按字典/逐指标规则驱动的动态策略**：长表按行内 `metric` 逐格取目标单位/QC/动作；同时支持宽表表头/单元格内嵌单位与经声明授权因子；不做一刀切均值填补或统一范围。
- **可逆、证据优先的转换**：Decimal 40 位；单位事件含 raw_numeric/source/target/factor/offset/formula/inexact 标记；CSV 投影保留源有效位尾零；未知/量纲不兼容单位拒绝并置空+flag+uncertainty，不猜。
- **保守重复/冲突本体**：同键观测一致才删；同键冲突默认保留代表并标 `review_required`/列双侧值，或 quarantine；备注/注释列不把等值观测误判冲突；键缺失行不互并；不同批次/时间/metric 不误并；每个删除行都在账本可反查。
- **真对账而非空断言**：独立验证器不信任报告，重算字段计数/率、行守恒、CSV↔JSON↔账本（含尾零数字）、缺失不被填补、真零保留、Decimal 单位方程回放、重复成员/去向、manifest SHA-256；不通过即 fail。
- **类型感知合同反射**：支持字段→类型、字面路径、JSON Schema `properties/$defs/$ref/anyOf/oneOf/enum`、`schema.response_schema` 包装，输出所有合同顶层字段并在 coverage 记录来源/类型；未知如实 unresolved→partial，不丢弃字段。
- **可复现工程**：标准库、无网络、确定性排序/无随机；自带离线策略/单位表（116 单位+别名）、合成最小例子、示意输出、离线 `selftest.py`、完整使用/方法/边界/维护文档；运行代码/资源副本与 manifest 哈希随结果保存。

### 输入输出与适用条件

- **输入**：`/input/case.json`（可带同目录表/字典/工单/规则文件）；文本科研汇总表（长/宽、多表同核心模式、Markdown/YAML/JSON 元数据）。具体支持别名/结构见 [`docs/USAGE.md`](docs/USAGE.md)。
- **输出**：见上节及 [`README.md`](README.md)；`result.json` 必含 `case_id` 和合同全部顶层字段；清洗主表 `cleaned.csv`、每表 `cleaned_tables/*.csv`、JSON `cleaned_data.json`、完整证据/自检。
- **适用**：有字典/规则/工单的汇总表确定性清洗、格式/单位/缺失/异常/重复处置、质量报告与复算；也适合作为其它科研流水线前置清洁步骤。
- **不适用/限制**（详见 [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md)）：原始仪器二进制、PDF/扫描 OCR、旧 Office/加密文件、统计建模/假设检验/总体推断/均值插补/回归填补、实验设计/排版。复杂模糊自然语言不猜；未知单位不换算；斜杠日期无证据不猜；无声明范围不自动删异常；40 位 Decimal 重复小数标 inexact 不假称无限精度。

### 运行必需资源与维护

- `scripts/clean_case.py`、`scripts/cleaning_core.py`、`scripts/cleaning_pipeline.py`、`scripts/validate_output.py`、`scripts/selftest.py`；
- `resources/default_policy.json`、`resources/unit_rules.json`；
- `SKILL.md`、`README.md`、`docs/USAGE.md`、`docs/METHOD.md`、`docs/LIMITATIONS.md`、`docs/CHANGELOG.md`；
- `examples/minimal_case.json`、`examples/profile.example.json`、`examples/minimal_example_output.json`（均明确标注合成/示意，不是正式案例答案）。

Python ≥3.9 标准库即可；无第三方强依赖、无联网、无个人路径。字典/规则变化时新增版本化 profile，改脚本递增版本并重跑 `python3 -B scripts/selftest.py` 与回归，保留旧快照/manifest 以复算。

## 好效果

> **事实边界**：下面全部是本作品在本地合成数据/公开仓库的合成夹具上的实际运行记录。平台正式分数、隐藏三案例白板对照由组织方生成；本文件不冒充官方得分。

### 1) 本地合成对照（与任务点名的常见朴素失败比较）

同一份 `water_long` 合成输入（28 行，注入 mojibake、分号+小数逗号、科学计数、单位混用、未知单位、-999/NA/<LOD/abc、近似/精确重复、同键冲突、真零、显式界异常）分别运行本 Skill 与朴素脚本（CSV→trim→numeric errors→NaN→列均值填补→仅删字节完全重复整行，不读字典/不换算/不做QC）。脚本见项目 `work/baseline_compare.py`，实际数字：

| 指标 | 朴素基线 | 本 Skill |
|---|---:|---:|
| 输出保留行数（目标 25） | 28（0 重复删除） | **25** |
| 正确移除重复行（目标 3：2 同观测+1 冲突暂定删） | 0 | **3** |
| 应保持 null 的最终单元（目标 7） | value 字段保留 0；均值填补 3 个可转 NaN 值且把 -999 当数值、未知单位/坏值误纳 | **7 全部保持 null 并分型** |
| 真零保留 | 2/2 | **2/2** |
| 单位换算到目标单位（目标 6） | 0 | **6** |
| 显式 QC 异常事件（目标 3：2 flag、1 cap） | 0 | **3（动作/界/单位逐条记录）** |
| 字段级报告↔清洗表/账本对账 | 无账本/规则/独立复算 | **独立验证 25/25 PASS，0 FAIL/WARN** |

另外，`wide_base64` 合成案例（GB18030 原始字节 Base64、宽表表头单位、°C/°F/K 与 kPa/Pa、µg/mL→µg/L、真零、哨兵、日期歧义、越界）6→5 行（1 重复），14 个单位换算、1 个越界 flag，25/25 PASS；`edge_quarantine`、`empty_table` 也通过，空表诚实 partial。

### 2) 异构公开合成夹具的泛化验证

在 GitHub 公开同题仓库内**自造的合成夹具**上直接运行本 Skill（仅用于检查泛化，不代表这些仓库的正式得分）：

| 来源/夹具（均为公开仓库的合成示例） | 实际结果 |
|---|---|
| `starbilibili/bohr-skill-data-cleaning` `examples/minimal_case`：GB18030+UTF-8 BOM 多表、字段别名 `canonical_col`、Markdown 质量规则、ppb 明文因子、MDY 日期、`-999/ND/未检出/未检测/<0.05/0/unreadable`、冲突重复、JSON Schema 合同 | **17→14 行**；3 行重复移除（2 行同观测+1 冲突代表），2 重复组/1 冲突组；iron 1.20 mg/L→1.20（CSV 有效位），1200 ppb×0.001→1.2 mg/L，4.50E-3 µg/mL→0.0045 mg/L，123.450 µg/L→0.12345 mg/L；`review` 标注需复核；**25/25 PASS** |
| `66Union/bohr-p4-sci-data-cleaning` `examples/demo`：Markdown 字典、未引号千分位、`未检出/低于检出限/哨兵/真零`、说明列、自由文本日期、字面路径合同 | **9→8 行**；1 重复；1,234.5 修复；`not_a_date` 按工单保留原值并标 invalid_retained_raw；`-999` 哨兵→null；`0`保留；报告/CSV/合同路径通过 **25/25 PASS** |
| `pujinhuang28-glitch/bohrium-p2-d1-cleaning` `examples/selftest_boundary`（边界/单位/日期/重复） | **15→13 行**，2 重复组/0 冲突；**25/25 PASS** |
| 同仓库 `examples/selftest_missing_anomaly`（两表） | **19→16 行**，3 重复组/1 冲突；**25/25 PASS** |

本作品自己的 `work/test_suite.py` 另覆盖 `water_long`、`wide_base64`、`edge_quarantine`、`empty_table`、上述四个公开夹具，以及重跑字节一致、篡改清洗 CSV 后验证器拒绝；最近一次本地运行全部通过。项目内 8 个端到端夹具使用同一引擎和验证器，单例本地 wall time 约 0.33–0.58 秒（manifest 的 `elapsed_seconds`，开发机合成规模；不是平台计时）。

### 3) 相对公开同题作品的量化调研与吸收（仅公开可核验证据）

为遵循可选策略，检索并审阅了 GitHub 上同题公开仓库（反复去重 20+ 个相关仓库，克隆/阅读 11 个较完整作品，另审阅各仓库 README/合成夹具/披露日志）：

- **唯一公开披露的官方分数**是 `8731030lu/scientific-data-cleaning-skill` 的 v1：**70.6667/100（outcome=partial）**，评语“Solid — refine for a more complete and rigorous solution.”。其 CHANGELOG 列出的 v1 缺陷为空对账、日期未真正落地、重跑非确定、异常判据/决策与重复冲突不足、配置/证据复算漏洞；其 v2 自述修复但**未披露新官方分数**。其余我审阅的仓库均明确写明没有官方分数或未取得固定案例，不能声称存在可比较的官方高分榜。
- **可量化的公开基线差距**：公开唯一可核验分数为 70.6667 且状态 partial；本作品当前没有官方分数，因此不宣称“超过 70.6667”。工程上可核对的是本作品针对该披露缺陷逐项设置了防线：真实重算而非空断言（验证器 25 项）、日期实际规范化/按规则保留/歧义不猜、确定性数据产物除易变 manifest/log 外 SHA-256 一致、异常 flag/null/cap/drop_row 与界限/单位/来源账本、冲突双侧值与待审/quarantine、转换 Decimal 回放、manifest 输入/输出哈希、早期 partial/损坏隔离。
- **其他作品共性吸收**：类型化 `output_contract` 反射、原始快照、逐格与逐行账本、独立验证、无网络标准库、失败诚实降级、README/SUBMISSION/SKILL/示例/边界文档；本实现独立编写，未复制他人源码或正式答案。

### 4) 效率/体验增益（实际工程证据）

- Agent 只需 3 条固定命令（probe→run→validate）；正常识别时 0 个手工改表步骤、无逐格模型改写、无重试循环；全部计算交给确定性脚本，把模型请求留给读材料/必要时写 profile/最终审查，避免在 64 请求/900 秒预算中逐行处理。
- 任意单表/校验失败都有可读错误路径：坏 JSON/空表/坏 token/未知单位/冲突不会让整个进程崩溃无产物；早期 partial `result.json`+`error_report.json` 保留，稳定重跑不覆盖输入。
- 不确定性透明：未知单位不会伪装成功，冲突会 `review_required`，空表/仅表头 `status=partial`；被去重/剔除行与原字节可从账本/快照反查。

### 5) 实际调用示意（合成示例，非正式答案）

`examples/minimal_case.json`（7 行）的引擎实际结果摘录于 `examples/minimal_example_output.json`，并明确加 `_notice`：`ILLUSTRATIVE EXAMPLE OUTPUT ONLY`。运行返回 `status=complete`、自检 25/25；`S-01` 的 `0.50 mg/L`→`500 µg/L`，第二行 `s-01/b1/lead 500 µg/L` 规范键同观测按规则保留第一条；`<0.05`、`-999`、`abc` 分别左删失/哨兵/无效解析而保持 null；`0` 保留；`1.2E+3 µg/L` 超声明上界 1000→flag 保留 1200；原备注与审计账本齐备。示意输出不冒充任何官方案例结果。

### 6) 已知局限与诚实声明

- 本实现是汇总表转录清洗，不是原始实验分析/统计推断，也不提供统计填补（按题面红线拒绝）；复杂自然语言规则若未被结构化解析或 Probe 明显误识别，需要 Agent 按 SKILL §4 写 profile/适配器并在 uncertainty 说明，结果可能为 partial。
- 未披露官方分数前，不声称排行榜名次、隐藏案例分数或白板增益；最终以平台复评/外部 Harbor 验证返回为准。已保留完整 trace 与可复跑代码/规则/示例，便于独立复核。
