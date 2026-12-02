# 05 — Calculated Fields

## Concept Summary

Calculated fields create new fields from existing ones using formulas — ratios, flags, buckets, cleaned text. They can be row-level (computed per row, e.g. profit ratio) or aggregate (computed after aggregation). Getting this distinction right is the key skill: `SUM(Profit)/SUM(Sales)` (aggregate) is usually the correct margin; `Profit/Sales` per row, then averaged, gives a different, often wrong, answer.

## Step-by-Step

1. In a sheet, click the dropdown on the Data pane → **Create Calculated Field** (or right-click a field → Create → Calculated Field).
2. Name it, write the formula, click **Check** — Tableau validates it.
3. The new field appears in the Data pane; drag it into the view like any other field.

## Worked Examples (Superstore fields)

**Profit margin (aggregate — correct for ratios):**
```
SUM([Profit]) / SUM([Sales])
```

**Order size bucket (row-level, with IF):**
```
IF [Quantity] >= 10 THEN "Bulk"
ELSEIF [Quantity] >= 5 THEN "Medium"
ELSE "Small"
END
```

**Shipping speed flag (date maths):**
```
DATEDIFF('day', [Order Date], [Ship Date])
```

**Discount impact label (CASE):**
```
CASE [Category]
WHEN "Furniture" THEN "Review discounting"
ELSE "Standard"
END
```

## Key Tips

- Format new measures (right-click → Default Properties → Number Format) so percentages show as %.
- Comment formulas with `//` lines — future you will thank present you.
- Table calculations (running total, % of total) are a separate layer: use **Quick Table Calculation** on a measure pill to try them.

## Mini Practice

Create `Profit Margin` as an aggregate calculation, add it to the Sub-Category bar chart from the Charts note as color, and create a `High Value Order` boolean: `[Sales] > 500`. Which sub-categories have high sales but negative margin?
