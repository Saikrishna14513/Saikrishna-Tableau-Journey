# 02 — Filters & Sorting

## Concept Summary

Filters restrict which data a view shows; sorting controls the order. Tableau applies filters in a fixed order of operations (extract → data source → context → dimension → measure), which is why a filter sometimes seems to "ignore" another one. Sorting can be alphabetical, numerical, manual (custom order), or by another field's value.

Practice dataset: Superstore-style sales data (`Order Date`, `Region`, `Category`, `Sales`, `Profit`).

## Step-by-Step (Tableau Desktop)

**Add a filter**
1. Build a bar chart: `Region` on Rows, `SUM(Sales)` on Columns.
2. Drag `Category` onto the **Filters** shelf → tick the categories to keep → OK.
3. Right-click the filter pill → **Show Filter** to expose an interactive control.
4. To make other filters respect it first, right-click the pill → **Add to Context** (turns grey).

**Sort**
1. Hover a header → use the sort icons in the axis/toolbar (ascending/descending by the measure).
2. For a custom order: right-click the dimension → **Default Properties → Sort** → Manual, and drag values into order.
3. Sort one field by another: right-click the pill → **Sort** → *By Field* (e.g. sort `Product Name` by `SUM(Profit)`).

## Key Tips

- A **context filter** is the fix when a Top-N filter and another filter fight each other.
- Use a date filter with the relative-date option ("Last 12 months") so dashboards stay current.
- Keep filter controls visible on dashboards so users know the view is filtered.

## Mini Practice

Create a bar chart of `Sales` by `Sub-Category`, filter to the last full year of `Order Date`, sort descending, then add `Region` as a context filter and show both filter controls.
