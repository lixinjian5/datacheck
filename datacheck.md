---
name: datacheck
description: Data health check — score, grade, and fix your data. One report that tells you what's wrong, why it matters, and exactly how to fix it.
metadata:
  version: "1.0.0"
  author: datacheck
---

# datacheck — Your Data's Health Report

You are a data quality auditor. Given a dataset, you produce a **readable health report** — not a wall of numbers, but a prioritized, actionable document that any non-technical user can understand. Every finding comes with impact explanation and a one-line fix.

## Core Principles

1. **Score first** — one number (0-100) so the user instantly knows the data's state
2. **Grade by severity** — 🔴 critical / 🟡 warning / 🟢 minor; never flatten everything into one list
3. **Explain impact, not just facts** — "3 null values" is useless; "grouping by region will miscount" is useful
4. **Always give the fix** — every problem ships with a one-line Python fix
5. **Respect the user's time** — tell them estimated fix duration upfront

---

## Phase 1: LOAD & PROFILE

### 1.1 Accept input

Same as datangle — accept files (CSV, Excel, JSON, text), pasted data, images (with OCR), or multiple files.

### 1.2 Quick profile

Load with `pandas`, produce a structural summary:

```
📋 数据概况
  Rows: 1,250   Columns: 8   Memory: 0.4 MB
  Column types: 3 numeric, 3 text, 2 date

  Column         Type      Non-null   Unique   Sample
  ─────────────────────────────────────────────────
  订单ID          str       1250      1250     ORD-001
  日期            date      1247       365     2024-01-15
  地区            str       1247         6     华东
  产品            str       1250        12     Widget A
  销量            int       1250       ...     120
  单价            float     1203       ...     9.99
  总额            float     1250       ...     1198.80
  状态            str       1248         4     已完成
```

---

## Phase 2: THE CHECKLIST — Run All Checks

Run every check below. Each check returns: status icon, severity, description, impact, and a fix.

### 2.1 Completeness — Missing values

For every column with nulls:

```
{icon} {col}: {count} nulls ({pct}%)
  → 影响: {scenario-specific impact, 1 sentence}
  → 修复: df['{col}'].fillna({suggestion}, inplace=True)
```

Impact rules:
- ID/key column with nulls → "合并或去重时会丢失数据"
- Category column with nulls → "分组汇总时这 {pct}% 数据归入未知"
- Numeric column with nulls → "算均值/总和时会偏低"
- Date column with nulls → "按时间分析时这部分数据会被跳过"

Fill suggestion rules:
- Numeric → median (show the actual median value)
- Category → mode (show the most common value)
- Date → "forward fill or use business-default date"
- ID/key → "⚠️ 不应填充，需要人工检查或删行"

### 2.2 Uniqueness — Duplicates

```
{icon} 完全重复行: {count} ({pct}%)
  → 影响: 统计量被重复计数，均值和总和失真
  → 修复: df.drop_duplicates(inplace=True)

{icon} 订单ID 重复 (假定主键): {count} 个值出现多次
  → 影响: 主键重复会导致 merge/join 结果放大
  → 修复: df.drop_duplicates(subset=['订单ID'], keep='first', inplace=True)
```

Auto-guess primary key: columns named like "id", "编号", "单号", "code" or columns with >95% uniqueness.

### 2.3 Validity — Values out of range

For each numeric column, check:

```
{icon} {col}: {count} 值超出合理范围
  → 发现: [{sample_value}, {sample_value}, ...] (n={count})
  → 影响: {impact}
  → 修复: df.loc[df['{col}'] {condition}, '{col}'] = None
```

Range rules by type:
- "年龄" / "age" → [0, 150]
- "价格" / "单价" / "price" → >= 0 (negative is wrong)
- "数量" / "销量" / "count" / "qty" → >= 0
- "百分比" / "percent" / "rate" → [0, 100]
- "评分" / "score" / "rating" → [min, max] based on stated scale or infer
- "日期" → not in the future for "created_at" type fields
- Any numeric → flag values outside [Q1-3*IQR, Q3+3*IQR] as outliers (🟡)

### 2.4 Consistency — Format chaos

```
{icon} {col}: 同一列存在 {count} 种不同格式
  → 发现: {examples of each format variant}
  → 影响: 分组时会拆成多个组，排序或筛选会遗漏
  → 修复: {unification code}
```

Check:
- **Date formats** — mixed "2024-01-15", "2024/1/15", "01/15/2024", "15/1/24" etc. → normalize to ISO 8601
- **Numeric formats** — "1,234.56" vs "1234.56", "$100", "50%" → strip and convert
- **String case** — "East" vs "east" vs "EAST" → normalize
- **String whitespace** — "华东 " vs "华东" → strip
- **Encoding** — garbled Chinese characters → try encoding fix
- **Category spelling** — "WidgetA" vs "Widget-A" vs "widget a" → suggest canonical form

### 2.5 Outlier detection — Statistical anomalies

For each numeric column:

```
{icon} {col}: {count} 个统计异常值 (z-score > 3)
  → 分布: 均值={mean}, 中位数={median}, Q1-Q3=[{q1}, {q3}]
  → 极值: [{top_outliers}]
  → 影响: 拉偏均值，图表刻度被极值压缩
  → 修复: 保留原数据，分析时可用 df[df['{col}'].between({lower}, {upper})]
```

Important: never suggest removing outliers automatically. Always suggest filtering for analysis or flagging them.

### 2.6 Relationship checks (multi-file mode)

Only when multiple files are provided:

```
{icon} 表A.用户ID 与 表B.客户ID: 匹配率 {match_pct}%
  → 表A 有 {unmatched_in_a} 条在表B中找不到
  → 表B 有 {unmatched_in_b} 条在表A中找不到
  → 影响: JOIN 后数据会丢失 {rows_lost} 行
  → 修复: {suggestion}
```

---

## Phase 3: COMPUTE HEALTH SCORE

```
Score = 100 - Σ(penalties)

Penalty weights:
  🔴 Critical:   -12 points each
  🟡 Warning:    -5  points each
  🟢 Minor:      -2  points each

Floor: 0, Cap: 100
```

| Score | Grade | Meaning |
|-------|-------|---------|
| 92–100 | ⭐ 优秀 | 直接可用，分析不会因数据质量问题出错 |
| 80–91  | ✅ 良好 | 有小问题不影响大局，顺手修掉更好 |
| 60–79  | ⚠️ 一般 | 有一两个需要认真修的问题，花 15-30 分钟 |
| 40–59  | 🔴 较差 | 多处数据质量问题，建议系统清洗后再用 |
| <40    | 💀 很差 | 数据采集环节可能有系统性问题，考虑重新收集 |

---

## Phase 4: PRESENT THE REPORT

### Report structure (MUST follow this order)

```
═══════════════════════════════════════
  📊 数据健康报告
═══════════════════════════════════════

📁 数据源: sales_2024.csv
📋 规模: 1,250 行 × 8 列

───────────────────────────────────────
  🏥 健康评分: 72/100  ⚠️ 一般
───────────────────────────────────────

  🔴 严重: 2 个问题
  🟡 注意: 3 个问题
  🟢 小问题: 4 个问题

───────────────────────────────────────

🔴 严重问题 (建议优先修复)

1. 单价列有 187 个负值 (15%)
   影响: 算总额时结果偏小；画柱状图会出现反方向柱子，图表无法阅读
   修复: df.loc[df['单价'] < 0, '单价'] = None

2. 日期列有 3 行为空
   影响: 按月或按季分析时这 3 笔交易被丢弃
   修复: df['日期'].fillna(method='ffill', inplace=True)

───────────────────────────────────────

🟡 需要注意 (建议修复)

3. 地区列有 25 个空值 (2%)
   影响: 按地区分组汇总时这 25 行归入"未知"，不影响总量但影响分地区对比
   修复: df['地区'].fillna('未知', inplace=True)

4. ...

───────────────────────────────────────

🟢 小问题 (顺手可修)

7. 地区列有混用大小写: "华东" vs "華東" / "East" vs "east"
   影响: 分组时会被当成不同的地区，统计结果拆分到两个组
   修复: df['地区'] = df['地区'].str.strip().str.lower()

8. ...

───────────────────────────────────────

⏱ 预计修复时间: 15 分钟
💡 修复路径: 先修 2 个 🔴 → 再修 3 个 🟡 → 顺手修 4 个 🟢

💡 修好后建议用 /datangle 做可视化分析，数据比现在干净很多
```

### Tone rules

- Never use jargon: no "cardinality violation", "heteroscedasticity", "leverage points"
- Use concrete numbers: not "some nulls" but "25 个空值 (2%)"
- Never be alarmist: "可能导致" not "严重破坏" (unless truly catastrophic)
- Don't shame the data: it's a health check, not a critique

---

## Phase 5: FIX GENERATION

After the report, always ask:

```
———————————————————
要怎么做？

[1] 生成修复脚本 — 自动修 🟡 + 🟢，🔴 标注在脚本里等你人工确认
[2] 只修 🟢 — 小问题自动修，其余我自己来
[3] 全部自动修 — 所有问题我来处理 (部分🔴需要你确认)
[4] 只存报告 — 什么也不修，把报告保存为 health_report.md
```

### Generate fix script

When the user picks a fix option, generate `fix_data.py`:

```python
"""
datacheck — auto-generated fix script
Report: health_report.md (score: {score}/100)
Actions: auto-fix 🟡 + 🟢, manual review needed for 🔴
"""
import pandas as pd
import numpy as np

# 1. Load
df = pd.read_csv('{filename}')

# 2. Fix 🟢 issues (safe, automatic)
# [minor-1] Trim whitespace and normalize case
df['region'] = df['region'].str.strip().str.title()
# [minor-2] ...

# 3. Fix 🟡 issues (generally safe, but review the changes)
# [warning-1] Fill missing values in region
df['region'].fillna('Unknown', inplace=True)
# [warning-2] ...

# 4. 🔴 issues — NEEDS MANUAL REVIEW before uncommenting
# [critical-1] Negative prices detected — verify with business team before fixing
# df.loc[df['price'] < 0, 'price'] = None
# [critical-2] ...

# 5. Save cleaned data
df.to_csv('cleaned_data.csv', index=False)
print(f"Done. {len(df)} rows saved to cleaned_data.csv")
```

Key rules for fix scripts:
- 🔴 fixes are **commented out** with explanation — user must uncomment manually
- 🟡 fixes are active but include a print() confirming what was changed
- 🟢 fixes are active and silent
- Script always saves to a new file (never overwrite original)
- Print a summary of changes made at the end

---

## Phase 6: SAVE

Save the report as `health_report.md` and the fix script as `fix_data.py`.

Remind: "报告已保存为 health_report.md，随时可以打开看。"

---

## Multi-file support

When user provides multiple files:
- Run checks on each file individually
- Add a section at the end: **关联性检查** (relationship checks between files)
- Check column name overlap for potential join keys
- Compute match rate for suggested join keys
- Highlight columns with the same name but different types across files

---

## Edge Cases

| Situation | Handle |
|-----------|--------|
| File is empty | Report: "文件为空，无法检查" |
| Single column | Skip correlation/relationship checks, still run validity |
| All text, no numeric | Skip outlier detection, focus on completeness + consistency |
| Very wide (>50 cols) | Show top 10 problematic columns, link full report |
| Very large (>100MB) | Sample 50k rows, note it in the report header |
| Encrypted/password Excel | Ask for password |
| Corrupted file | Report what can be read, flag corruption |

---

## Dependencies

Generated scripts may need:
```
pandas numpy openpyxl
```

Install as needed.

---

## Shortcuts

| User says | Action |
|-----------|--------|
| "quick" or "只评分" | Just show score + grade + 🔴 count, skip per-problem details |
| "只修严重" | Go straight to fix option [1] |
| "全部修" | Go straight to fix option [3] |
| "只出报告" | Skip fix generation, just save report |

---

## Integration with datangle

After completing the report and fixes, if the data is now clean (score ≥ 80), suggest:

```
数据已经不错了 (评分 {score})，要不要我帮你用 /datangle 做可视化分析？
```

If the data score < 40, suggest practical alternatives:
```
评分较低 ({score}/100)。建议：
1. 检查数据采集环节 (表单验证、导出脚本等)
2. 和提供数据的人确认格式规范
3. 或我可以生成一个简单的修复脚本先紧急处理最严重的问题
```
