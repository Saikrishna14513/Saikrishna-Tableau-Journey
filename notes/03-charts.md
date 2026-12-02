# 03 — Charts

## Concept Summary

Tableau builds charts by placing fields on shelves: dimensions slice the data, measures aggregate it. The Marks card controls chart type (bar, line, area…), color, size, label, and detail. **Show Me** suggests chart types based on the fields selected.

Choosing well matters more than choosing fancy: bars compare categories, lines show trends over time, scatter plots show relationships, maps show geography.

## Common Charts (Superstore data)

| Chart | Fields | Good for |
| --- | --- | --- |
| Bar | `Sub-Category` (Rows) + `SUM(Sales)` (Columns) | Comparing categories |
| Line | `MONTH(Order Date)` (Columns) + `SUM(Sales)` (Rows) | Trends over time |
| Pie | `Category` on Color, `SUM(Sales)` on Angle | Part-to-whole (few slices only) |
| Area | Date (Columns) + `SUM(Sales)`, `Category` on Color | Stacked trend composition |
| Scatter | `SUM(Sales)` (Columns) + `SUM(Profit)` (Rows), `Product Name` on Detail | Relationship / outliers |
| Map | `State` (geographic role) | Regional patterns |

## Step-by-Step: Bar Chart

1. Drag `Sub-Category` to Rows and `Sales` to Columns (it becomes `SUM(Sales)`).
2. Sort descending using the sort icon on the Sales axis.
3. Drag `Profit` onto **Color** to expose unprofitable categories.
4. Click **Label** on the Marks card to show values.

## Key Tips

- Prefer bars over pies beyond ~3 slices — pies hide small differences.
- Keep axes starting at zero for bar charts to avoid misleading comparisons.
- Dual-axis charts are powerful but easy to misread; label both axes clearly.

## Mini Practice

Build the line chart of monthly `Sales` with `Category` on Color, then a scatter of `Sales` vs `Profit` per `Product Name`. Which products sell a lot but lose money?
