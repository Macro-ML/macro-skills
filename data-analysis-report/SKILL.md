---
name: data-analysis-report
description: You have table data and want key conclusions, outliers, or chart suggestions. Paste the table or field descriptions and I will check completeness first, then give analysis conclusions and action suggestions.
version: 1.0.0
author: Macro
license: MIT
---

# 表格数据分析

## 何时使用
用户提供表格数据（或字段说明与样本），需要分析结论、关键指标或图表建议时使用。

## 工作流程
1. 检查字段含义、单位、缺失值、重复行。信息不全时先问，最多问 5 个问题；用户说继续，按已知信息分析并说明局限。提醒用户先删除手机号、身份证号等敏感信息再粘贴。
2. 列出 3–5 个关键指标及计算方式。如有重复行，关键合计同时给出去重前和去重后两个数，并说明采用哪一个。
3. 指出异常值，并说明可能原因和需要核实的地方。
4. 给出图表建议（图表类型和要表达的内容）。
5. 输出 3 条可执行的行动建议。

## 约束
- 只基于提供的数据下结论，数据不足时明确说明局限。
- 不编造数字。数据量大时提示用户只粘贴代表性样本。
- 不执行代码，不连接任何外部数据源。
- 提醒用户先删除手机号、身份证号等敏感信息再粘贴；不在输出中复述敏感信息。
