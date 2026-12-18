# Changelog

## 1.0.0 — 2026-12-18

首个完整待提交版本（Python ≥3.9，标准库）。

### 核心能力

- `clean_case.py probe/run`：只读体检、自动发现内嵌/同目录文本表、数据字典/规则/工单、合同映射、原始快照、代码副本、manifest、稳定重跑与早期 partial 结果。
- `cleaning_core.py`：UTF-8/BOM/无 BOM UTF-16/GB18030/CP1252/Latin-1 解码与常见/中文 mojibake 修复；多分隔符/Markdown/前言/脚注/重复表头/未引号千分位修复；JSON/YAML/CSV/Markdown 字段字典与 per-metric 规则解析；自然语言主键/保留/隔离/单位文本因子/保留原日期辅助；116 个单位+别名的 Decimal 换算（含温度仿射）。
- `cleaning_pipeline.py`：缺失八态与真零不误删、逐指标长表规则、有效位展示、单位源证据/未知拒绝/显式因子、QC 开闭界/动作 flag/null/cap/drop_row、日期 ISO/显式格式顺序/Excel 序列/时区、键规范化/跨同模式表去重/冲突分离/备注列不制造冲突、账本事件。
- `validate_output.py`：独立重算 25 项左右（字段报告、行守恒、CSV↔JSON↔账本、缺失不填补、真零、单位 Decimal 回放、重复账目、manifest SHA-256、凭证扫描）。
- `resources/`：`default_policy.json` 与 `unit_rules.json` 完全离线、文本可审。
- 文档：SKILL/README/SUBMISSION/docs USAGE/METHOD/LIMITATIONS/CHANGELOG；合成示例与离线 `scripts/selftest.py`。
- 兼容增强：`resources` 下内嵌表与 `media_type`；字符串内 JSON 行记录；`units:{target,factors}` / 顶层 `unit_conversions`；字段 `missing` token；带描述性括号列名（如 `(lab)`）不被误判为单位；更多缺失字典分组别名。

### 吸收的公开同题经验（非官方评分声明）

- 唯一公开可核验平台分数来自 `8731030lu/scientific-data-cleaning-skill` v1：70.6667/100（partial）；其 v2 披露的空对账、日期、确定性、异常/重复冲突、证据复算缺陷在本实现中以真实重算、日期流水线、稳定产物、冲突账本和 manifest/验证器闭环对应。
- 参考多个公开作品共性：`output_contract` 类型化映射、原始快照、逐格账本、字段级报告、独立复算、早期 partial、无网络/无强依赖；本实现未复制其源码或预制答案。

### 已知限制

见 `LIMITATIONS.md`；包括原始二进制/扫描/旧 Office 不解析、复杂自然语言不猜、40 位 Decimal 重复小数标记、无声明范围不自动删异常。
