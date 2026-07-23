# Superstore Sales Analysis

A data analytics portfolio project analyzing four years of retail sales data using SQL and Power BI — built to identify key drivers of revenue and profit, and to produce actionable business recommendations.

## Overview

This project explores 7,292 order line items (4,200 orders, 350 customers, 2022–2025) from a retail dataset. The analysis was done in two layers:

1. **SQL (SQLite)** — 11 queries covering revenue, profit margins, discount impact, top customers, monthly trends, and customer segments
2. **Power BI** — an interactive dashboard with KPI cards, bar charts, a donut chart, and a sortable customer table

## Key Findings

- **Central** region drives the most revenue of the four regions
- **Technology** earns the most profit in raw dollars, but **Office Supplies** is the most efficient category (14.57% margin vs. Technology's 10.83%)
- **Furniture** has the weakest margin (4.34%) — not due to average discount level, but because it collapses hardest at deep discounts (31%+), hitting -14.02% margin
- Any order discounted **31% or more** loses the company money on average (-10.01% margin)
- **Customer segment** (Consumer/Corporate/Home Office) has almost no effect on profitability — the real levers are category and discount depth
- Top customer: **Karen Jones**, $134,495 in lifetime revenue

Full findings and recommendations: [`superstore_insights_writeup.docx`](./superstore_insights_writeup.docx)
All 11 SQL queries and results: [`superstore_project_notes.md`](./superstore_project_notes.md)

## Dashboard

*![Dashboard](./Screenshot%202026-07-16%20130200.png)*

## Files in this repo

| File | Description |
|---|---|
| `superstore.csv` | Raw dataset |
| `superstore_project_notes.md` | All SQL queries, results, and step-by-step findings |
| `superstore_insights_writeup.docx` | Final insights and business recommendations |
| `project1.pbix` | Power BI dashboard file |

## Tools & Skills

- **SQL:** aggregation, `GROUP BY`, window functions (`LAG`, running totals), `CASE WHEN` bucketing
- **Power BI:** KPI cards, calculated columns (DAX), bar/donut charts, dashboard design
- **Analysis:** hypothesis testing, root-cause analysis, business recommendation writing
