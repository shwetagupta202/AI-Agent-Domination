# Build a Monthly Sales Reporting Pipeline with Claude Agents

In this exercise you turn raw CSV files into a PowerPoint and an HTML report, and save each stage as a reusable agent file.

## What you will learn
- Doing a task once in chat, checking it, then saving it as an agent file
- Chaining agents so one step's output feeds the next
- Using `CLAUDE.md` to run the whole pipeline, with two steps in parallel
- Stopping Claude from guessing when data is missing

## Setup
1. Use the Claude desktop app (or Claude Code).
2. Create a folder `data_analysis_demo` with a subfolder `input`.
3. Add two files to `input`, then add the folder to your chat.

| File | Columns |
|---|---|
| `sales_may_2026.csv` | Order ID, Customer Name, Product SKU, Order Date, Revenue |
| `inventory_costs_may_2026.csv` | SKU, Product Name, Category, Unit Cost |

Use sample data, never real customer data. Include some messiness such as `shoe-001`, `SHOE001`, `ORD1002` and lowercase names.

## The method
For each step: **Prompt → Check the output → Save as an agent file**.

### Step 1: Clean
> Read input files. Remove duplicate rows, fix date and number formats, and fill or flag missing values. List every fix you made. Save the result as _clean.csv in output.

> Create a step1_clean_data.md agent so that next time you know what to do when we have new input data.

**Check:** row counts, the list of fixes, and that input files are unchanged.

### Step 2: Merge
> Read output of this month and the previous months' clean files if available. Combine them into one merged file. Check for duplicates the merge created and remove them. Save the result as _merged.csv in output.

> You should have merged sales and inventory costs in one merged file instead of separate files.

> Create an agent called step2_merge_data.md.

**Lesson:** if the result is not what you meant, correct it *before* saving the agent. Be specific the first time.

### Step 3: Summarise
> Read _merged.csv files from output. Use Python to calculate revenue, orders, AOV, units, discount % and return rate. Break them down by category, region, channel and top/bottom 10 products. Save the result as _summary.csv in output. Never guess numbers.

> Create step3_summary.md file.

**Lesson:** our data had no quantity, discount, return, region or channel columns, so these show `Not available`. Good agents report gaps.

### Step 4: Analyse
> Read _summary.csv from output. Compare with last month (MoM) and the same month last year (YoY). Flag changes and explain the likely reason. Write 3 recommendations. Save the result as _insights.csv in output.

> Create step4_analysis.md file.

**Lesson:** with only one month there is nothing to compare. A "likely reason" must come from the data.

### Step 5a: PowerPoint report
> Read _summary.csv and _insights.csv from output. Build a deck: executive summary, KPI table, 3–4 charts, anomalies and 3 recommendations. Use only numbers from the files. Save it as month_report.pptx.

> Create step5a_pptreport.md file.

### Step 5b: HTML report
> Read _summary.csv and _insights.csv from output. Build one self-contained HTML page: KPI cards, charts, anomalies table and recommendations. Use only numbers from the files. Save it as output/month_report.html.

> Create step5b_htmlreport.md file.

### Step 6: Orchestrate
> Create a CLAUDE.md file where all these agents run in the same sequence but pptreport and html report run in parallel. It should handle the next month's data and comparison as new month's reports come in.

### Step 7: Run it on new data
Add `sales_june_2026.csv` and `inventory_costs_june_2026.csv` to `input`, keeping May's files. Then:

> Run the agents now and give me output.

## Folder structure
```
data_analysis_demo/
├── CLAUDE.md
├── README.md
├── agents/
│   ├── step1_clean_data.md
│   ├── step2_merge_data.md
│   ├── step3_summary.md
│   ├── step4_analysis.md
│   ├── step5a_pptreport.md
│   └── step5b_htmlreport.md
├── input/            raw files, never edited
└── output/           latest results
    └── reports/      one folder per month
```

## Flow
```
Step 1 → Step 2 → Step 3 → Step 4 ─┬─ Step 5a (PowerPoint)
                                   └─ Step 5b (HTML)
```

## Anatomy of an agent file
```markdown
---
name: step1_clean_data
description: What it does and when to use it
---
# Task    - the goal, input and output
## Rules  - what must and must not happen
## Steps  - the order of work and what to report
## Script - code, so calculations repeat consistently
```

The files in `agents/` are instruction files that `CLAUDE.md` tells Claude to follow. To register them as Claude Code subagents, copy them into `.claude/agents/`; you may need to adjust `name` to lowercase letters and hyphens.

## Our June result (to compare with yours, if you use the same data)
| KPI | June | May | Change |
|---|---|---|---|
| Revenue | 505,449.00 | 521,616.00 | -3.10% |
| Orders | 120 | 120 | 0.00% |
| AOV | 4,212.08 | 4,346.80 | -3.10% |

## Troubleshooting
| Problem | What to do |
|---|---|
| `Permission denied` when saving a CSV | Close the file if it is open in Excel, then say "continue" |
| YoY shows `Not available` | Add the same month's files from last year |
| Month not picked up | Use full month names: `sales_june_2026.csv` |
| Step 2 reports conflicting records | Check for repeated Order IDs across months |

## Good practices
- Check every output before saving a step as an agent.
- Tell Claude "never guess numbers".
- Keep raw input unchanged.
- Test agents on new data, then improve the agent file.
- Review reports yourself before sharing them.

## Practice exercises
1. Add a Quantity column and update steps 1–4 to calculate units.
2. Add Region and Channel columns and chart them.
3. Change the flag threshold in step 4 from 10% to 5%.
4. Add June 2025 data and check the YoY comparison.
