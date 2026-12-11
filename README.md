# Verifone Dashboard Builder

A single-file, client-side web app that generates HTML dashboards from CSV / JSON data. No server, no build step, no install — open `index.html` in a modern browser.

## Features
- Load a CSV or JSON file (drop, browse or paste); column types are detected automatically, and date columns also get a `(month)` roll-up column
- Widgets: KPI, column (stacked), bar list, line, donut and sortable table
- Calculations: sum, average, count, distinct count, min, max; series splits, top-N, number formats
- Global filter, light/dark theme, optional logo upload (use the official Verifone logo)
- **Export HTML** → one standalone, offline dashboard file
- **Save / Open project** → config and data as JSON
- **Print / PDF** for sharing

Data never leaves the browser; the working config is kept in `localStorage`.

## Ideas for next steps
Multiple datasets / joins, computed columns (e.g. approval rate), date-range filter, live data from a URL, saved team templates, per-widget colours, click-to-filter charts.
