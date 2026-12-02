# 06 — Parameters

## Concept Summary

A parameter is a workbook-level input — a single value the user can change (a number, date, or a pick from a list) that feeds calculations, filters, and reference lines. Unlike a filter, a parameter holds one value and does nothing until you wire it into a calculated field or a view element. Classic uses: "Top N" pickers, measure switchers (show Sales *or* Profit), and what-if inputs (e.g. a target growth %).

## Step-by-Step: Top-N Parameter

1. Data pane dropdown → **Create Parameter** → name `Top N`, data type **Integer**, current value `5`, allowable values: Range 1–20.
2. Right-click the parameter → **Show Parameter** (control appears).
3. Create a calculated field `Rank by Sales`:
   ```
   RANK(SUM([Sales]))
   ```
   …or simpler: put `Sub-Category` in a view, add a filter on `Sub-Category` → **Top** tab → *By field* → Top → enter the parameter instead of a fixed number.
4. Change the parameter value — the view updates.

## Step-by-Step: Measure Switcher

1. Create a parameter `Measure Picker`, data type **String**, allowable values: List → `Sales`, `Profit`, `Quantity`.
2. Create a calculated field `Chosen Measure`:
   ```
   CASE [Measure Picker]
   WHEN "Sales" THEN [Sales]
   WHEN "Profit" THEN [Profit]
   WHEN "Quantity" THEN [Quantity]
   END
   ```
3. Use `SUM(Chosen Measure)` in views; show the parameter control so users can switch.

## Key Tips

- Parameters are single-value and workbook-wide — every sheet sees the same value.
- A parameter alone changes nothing; it must be referenced by a calculation, filter, or reference line.
- For dates, a parameter + calculated field makes a clean "as of" date picker.

## Mini Practice

Build the measure switcher above and use it in a monthly trend line. Then add a `Target Growth %` float parameter and a reference line on the trend at last year's value × (1 + target) using a calculated field.
