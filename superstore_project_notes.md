# Superstore Sales Analysis — Project Notes

**Tool used:** SQL (SQLite, via DB Browser for SQLite)
**Dataset:** `superstore.csv` / `superstore.db` — 7,292 order line items, 4,200 orders, 350 customers, 2022–2025

---

## Query 1 — Total Revenue

```sql
SELECT SUM(Sales) AS Total_Revenue
FROM orders;
```

**Result:** $12,116,788.93 total revenue across all orders.

---

## Query 2 — Revenue by Region

```sql
SELECT Region, SUM(Sales) AS Total_Revenue
FROM orders
GROUP BY Region
ORDER BY Total_Revenue DESC;
```

**Result:** **Central** region generates the most revenue.

---

## Query 3 — Revenue & Profit by Category

```sql
SELECT Category, SUM(Sales) AS Total_Revenue, SUM(Profit) AS Total_Profit
FROM orders
GROUP BY Category
ORDER BY Total_Profit DESC;
```

**Result:** Technology leads in both total revenue and total profit.

---

## Query 4 — Profit Margin by Category

```sql
SELECT
    Category,
    SUM(Sales) AS Total_Revenue,
    SUM(Profit) AS Total_Profit,
    ROUND(SUM(Profit) * 100.0 / SUM(Sales), 2) AS Profit_Margin_Pct
FROM orders
GROUP BY Category
ORDER BY Profit_Margin_Pct DESC;
```

**Result:**
| Category | Profit Margin % |
|---|---|
| Office Supplies | 14.57% |
| Technology | 10.83% |
| Furniture | 4.34% |

**Insight:** Technology earns the most money in raw dollars, but Office Supplies is the most *efficient* — it converts the highest share of revenue into profit. Furniture is by far the weakest category on margin.

---

## Query 5 — Average Discount by Category

```sql
SELECT
    Category,
    ROUND(AVG(Discount) * 100, 1) AS Avg_Discount_Pct,
    ROUND(SUM(Profit) * 100.0 / SUM(Sales), 2) AS Profit_Margin_Pct
FROM orders
GROUP BY Category
ORDER BY Avg_Discount_Pct DESC;
```

**Result:**
| Category | Avg Discount % | Profit Margin % |
|---|---|---|
| Office Supplies | 12.6% | 14.57% |
| Furniture | 12.5% | 4.34% |
| Technology | 12.4% | 10.83% |

**Insight:** Average discount is nearly identical across categories (~12.4–12.6%) — so the *average* discount rate does **not** explain Furniture's weak margin. Ruled out this hypothesis.

---

## Query 6 — Profit Margin by Discount Band

```sql
SELECT
    CASE
        WHEN Discount = 0 THEN '0% (no discount)'
        WHEN Discount <= 0.15 THEN '1-15%'
        WHEN Discount <= 0.30 THEN '16-30%'
        ELSE '31%+'
    END AS Discount_Band,
    COUNT(*) AS Num_Orders,
    ROUND(SUM(Profit) * 100.0 / SUM(Sales), 2) AS Profit_Margin_Pct
FROM orders
GROUP BY Discount_Band
ORDER BY Discount_Band;
```

**Result:**
| Discount Band | Num Orders | Profit Margin % |
|---|---|---|
| 0% (no discount) | 2,579 | 17.1% |
| 1–15% | 2,576 | 9.86% |
| 16–30% | 1,660 | 3.11% |
| 31%+ | 477 | **-10.01%** |

**Insight:** Profit margin collapses as discount increases, turning **negative** past 31% discount — the business loses money on those sales. This pattern holds across 477 orders, so it's a real, recurring issue, not a fluke.

---

## Query 7 — Category × Discount Band (deep-discount orders only, 31%+)

```sql
SELECT
    Category,
    CASE
        WHEN Discount = 0 THEN '0% (no discount)'
        WHEN Discount <= 0.15 THEN '1-15%'
        WHEN Discount <= 0.30 THEN '16-30%'
        ELSE '31%+'
    END AS Discount_Band,
    COUNT(*) AS Num_Orders,
    ROUND(SUM(Profit) * 100.0 / SUM(Sales), 2) AS Profit_Margin_Pct
FROM orders
GROUP BY Category, Discount_Band
ORDER BY Category, Discount_Band;
```

**Result (31%+ discount band only):**
| Category | Num Orders (31%+) | Profit Margin % |
|---|---|---|
| Furniture | 113 | **-14.02%** |
| Office Supplies | 252 | -4.6% |
| Technology | 112 | -8.92% |

**Insight:** Furniture isn't discounted most *often* at deep levels (Office Supplies has more such orders), but it is hit **hardest** when it is — a -14.02% margin, worse than any other category. Furniture's margin is structurally more fragile under heavy discounting.

**Recommendation:** Cap Furniture discounts at ~20–25% to avoid the margin collapse observed past the 31% threshold.

---

## Query 8 — Top 10 Customers by Revenue

```sql
SELECT
    Customer_Name,
    Segment,
    Region,
    ROUND(SUM(Sales), 2) AS Total_Revenue,
    ROUND(SUM(Profit), 2) AS Total_Profit
FROM orders
GROUP BY Customer_Name, Segment, Region
ORDER BY Total_Revenue DESC
LIMIT 10;
```

**Result:** Top customer is **Karen Jones**, $134,495.10 in total revenue — significantly ahead of the typical customer.

---

## Query 9 — Month-over-Month Sales Growth

```sql
SELECT
    strftime('%Y-%m', Order_Date) AS Month,
    ROUND(SUM(Sales), 2) AS Monthly_Revenue,
    ROUND(SUM(Sales) - LAG(SUM(Sales)) OVER (ORDER BY strftime('%Y-%m', Order_Date)), 2) AS Change_vs_Prev_Month
FROM orders
GROUP BY Month
ORDER BY Month;
```

**Result:** Monthly revenue fluctuates between roughly $161K–$344K per month, with no strong seasonal pattern (no clear holiday spike). Growth is variable rather than trend-driven.

---

## Query 10 — Running Total of Revenue

```sql
SELECT
    strftime('%Y-%m', Order_Date) AS Month,
    ROUND(SUM(Sales), 2) AS Monthly_Revenue,
    ROUND(SUM(SUM(Sales)) OVER (ORDER BY strftime('%Y-%m', Order_Date)), 2) AS Running_Total_Revenue
FROM orders
GROUP BY Month
ORDER BY Month;
```

**Result:** Cumulative revenue climbs steadily to ~$12.1M by the final month, matching the Query 1 total — confirms the data is internally consistent.

---

## Query 11 — Segment Performance

```sql
SELECT
    Segment,
    COUNT(DISTINCT Customer_ID) AS Num_Customers,
    ROUND(SUM(Sales), 2) AS Total_Revenue,
    ROUND(SUM(Profit), 2) AS Total_Profit,
    ROUND(SUM(Profit) * 100.0 / SUM(Sales), 2) AS Profit_Margin_Pct
FROM orders
GROUP BY Segment
ORDER BY Total_Revenue DESC;
```

**Result:**
| Segment | Num Customers | Total Revenue | Total Profit | Profit Margin % |
|---|---|---|---|---|
| Consumer | 179 | $6,274,901.09 | $615,767.81 | 9.81% |
| Corporate | 96 | $3,256,915.97 | $316,627.83 | 9.72% |
| Home Office | 75 | $2,584,971.87 | $250,281.40 | 9.68% |

**Insight:** Consumer segment has the most customers and highest revenue, and is marginally the most profitable — but the profit margin gap between all three segments is tiny (9.68%–9.81%). Segment is **not** a meaningful driver of profitability; category and discount level matter far more.

---

## Key Findings Summary (for the final write-up)

1. **Central region** drives the most revenue.
2. **Technology** earns the most in raw dollars, but **Office Supplies** is the most profit-efficient category.
3. **Furniture has the weakest margin (4.34%)** — not because of its average discount level, but because it collapses hardest specifically at deep discounts (31%+), hitting -14.02% margin.
4. Any order discounted **31% or more** likely loses money (-10.01% average margin), across all categories.
5. **Karen Jones** is the single most valuable customer ($134,495.10).
6. Monthly revenue is variable, without a strong seasonal pattern.
7. **Customer segment (Consumer/Corporate/Home Office) has almost no effect on profitability** — the real levers are category and discount depth.

## Next Steps
- [ ] Build Power BI dashboard (3 pages: Executive Summary, Product Drill-down, Segment Analysis)
- [ ] Write final 1-page insights & recommendations document
- [ ] Package into GitHub repo with README

