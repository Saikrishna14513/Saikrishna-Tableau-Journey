# 04 — Dashboards & Stories

## Concept Summary

A **dashboard** combines several views on one screen so users can explore a topic interactively. **Actions** (filter, highlight, URL) make sheets respond to each other — click a region on the map and every chart filters to it. A **story** is a sequence of dashboard/view snapshots arranged as a narrative, each with a caption making one point.

## Step-by-Step: Build a Dashboard

1. Build 3 views first (e.g. Sales by Region map, monthly Sales trend, Profit by Sub-Category).
2. Click **New Dashboard** (tab at the bottom).
3. Set **Size** → *Automatic* or a fixed size (e.g. 1200 × 800) — fixed sizes keep layout predictable.
4. Drag sheets from the left pane onto the canvas; use **floating** objects sparingly, prefer tiled layout.
5. Add filter controls: select a sheet → dropdown arrow → **Filters** → choose a field.
6. Add interactivity: **Dashboard → Actions → Add Action → Filter** — source: map sheet, target: all other sheets, run on *Select*.
7. Add a clear title and a short subtitle explaining what the dashboard answers.

## Stories

1. **New Story** tab → drag a dashboard onto the first story point.
2. Add a caption ("West region drives 30% of profit"), adjust filters to the state you want to show, and **Update** the point.
3. Add more points to walk through findings in order: overview → problem → detail → recommendation.

## Key Tips

- One dashboard = one question. If it answers five questions, split it.
- Keep filter actions on *Select* (click) rather than hover for dashboards others will present.
- Check the **Device Designer** (phone layout) if the dashboard will be viewed on mobile.

## Mini Practice

Using the views from the Charts note, build a "Superstore Overview" dashboard with a map as a filter action for the other sheets, then turn it into a 3-point story: overall trend, weakest category, regional insight.
