# Spreadsheet Insight Assistant

Review pasted CSV, TSV, or table text and report visible data-quality issues.

## Who it is for

People who want a quick review of a small table or a clearly scoped data sample.

## What to provide

Paste the relevant rows and headers. Explain column meanings, units, expected formats, and what you want checked. Remove personal, confidential, or sensitive information first.

## What it produces

A list of visible issues, simple summaries with calculation notes, cleanup suggestions, and—when requested—an optional cleaned text version or chart-type suggestion.

## Example

Input:

item,region,sales
A,US,12
A,US,12
B,UK,

Possible findings:
- The two rows for item A are exact duplicates; confirm whether one should be removed.
- The sales value for item B is missing.
- If the duplicate row is included, the sum of the visible sales values is 24. If it is not a separate valid record, the total would differ.

The agent flags the duplicate instead of silently deleting it.

## Limitations

This agent does not open or edit spreadsheet files, inspect unprovided rows, create charts, or certify a full data audit. Large tables may need to be split into relevant subsets.

## 免费公开说明

本 skill 只能处理粘贴的文本，不能打开文件，价值较弱，放在最弱档免费公开用。

与 Table Data Analyst 的区别：本 skill 只做数据质量检查（缺失、重复、格式、异常值），不下分析结论；想要指标、图表建议和行动建议，用 Table Data Analyst。
