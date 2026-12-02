# 01 — Connecting to Data

## Concept Summary

Every Tableau workbook starts with a data connection. Tableau connects to files (CSV, Excel), databases (SQL Server, MySQL, PostgreSQL), and cloud sources. On the Data Source page you choose tables, set joins/relationships, and check that each field's data type (text, number, date, geographic) is correct — wrong types are the #1 cause of confusing results later.

Practice dataset: **Sample – Superstore** (Tableau's built-in sample) or any Superstore-style sales CSV with Orders fields like `Order Date`, `Region`, `Category`, `Product Name`, `Sales`, `Profit`, `Quantity`.

## Step-by-Step (Tableau Desktop)

1. Open Tableau → **Connect** pane → *To a File* → **Text file** (CSV) or **Microsoft Excel**.
2. Pick the Superstore file → the Data Source page opens.
3. Drag the `Orders` table to the canvas. If there are multiple sheets/tables, drag related ones and set the relationship/join keys (e.g. `Order ID`).
4. Scan the column icons: `Abc` = text, `#` = number, calendar = date. Fix any wrong type by clicking the icon (e.g. a postal code read as a number should be text/geographic).
5. Rename fields or create hierarchies if needed (right-click a field → **Hierarchy** → e.g. Region → State → City).
6. Click a sheet tab at the bottom to start building views.

## Key Tips

- Use a **live connection** for changing data, an **extract (.hyper)** for speed with big or slow sources.
- Check for stray spaces / mixed types in key columns before joining — mismatches silently drop rows.
- Rename fields to business-friendly names early; every view inherits them.

## Mini Practice

Connect to the Superstore sample, verify the data types of `Order Date`, `Sales`, and `Postal Code`, build a Region → State → City hierarchy, then switch the connection to an extract and save the workbook.
