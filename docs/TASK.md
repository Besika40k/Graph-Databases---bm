# Task: Interactive Graph Dashboard in NeoDash

Course: Graph Databases (Neo4j & Cypher). Passing threshold: **21 / 40 pts**.

**Goal:** design a meaningful Neo4j property graph from a real-world dataset (minimum 200 rows) and build an interactive, multi-page NeoDash dashboard that uncovers clear insights through Cypher queries and visualizations.

AI use is permitted, but the author must be able to explain the work.

## 1. Minimum requirements (21 pts)

### Dataset and graph model

- [ ] Clean CSV (or JSON) with at least 5 columns and 200+ rows of interesting, real-world data
- [ ] Numeric and date fields parsed on import (`toInteger()`, `toFloat()`, `date()`)
- [ ] At least 3 distinct node labels, each with at least 2 meaningful properties
- [ ] Uniqueness constraints/indexes on IDs
- [ ] At least 2 distinct relationship types
- [ ] At least 1 relationship type with its own property (weight, rating, quantity, timestamp...)

### Dashboard

- [ ] At least 2 themed pages with 4-5 reports each (at least 8 distinct reports in total), grouped by topic
- [ ] At least 1 graph visualization with connected nodes and relationships
- [ ] At least 2 charts (bar, line, pie, area...)
- [ ] At least 2 tables
- [ ] At least 1 parameter selector linked to one or more reports
- [ ] CSV download or visual export enabled on at least 1 report
- [ ] Clear, descriptive title on every page and report, readable labels, clean formatting

> **No duplicate or trivial reports.** Reusing essentially the same query with another property name, or showing the same data as a different chart type, does not count as a separate report. Each report must answer a distinct analytical question.

## 2. For higher grades

- [ ] 2 or more parameter selectors (category, date range, threshold, node picker) driving multiple charts, tables and calculations
- [ ] Advanced Cypher: multi-hop traversals, variable-length paths, `shortestPath()`, multi-step `WITH` aggregations, ratios/percentages, centrality/community insights
- [ ] Richer outputs: single value/KPI cards, maps, combo/stacked bars, heatmaps, Markdown cards with context and takeaways
- [ ] Visual polish and storytelling: consistent palette, readable legends, flow from overview KPIs down to detailed tables

## 3. Deliverables

- [ ] Dashboard export (`.json`), plus the `.cypher` import script or dataset link if applicable
- [ ] Documentation (`.pdf`, at least 1 A4 page), uploaded to Microsoft Teams with the dashboard, covering:
  - [ ] **Dataset overview:** what it is, its source (URL/origin), why it fits a graph database
  - [ ] **Graph model:** labels, relationship types, key properties (schema diagram recommended)
  - [ ] **Data preparation and import:** how data was cleaned, converted and loaded
  - [ ] **Dashboard guide:** what each page, filter and report shows
- [ ] In-person live demo in class

**Deadline:** 10 days before the presentation. Exact dates are announced in Teams.

## Links from the course

- [NeoDash 2.4 reports](https://neo4j-contrib.github.io/neodash/neodash/2.4/user-guide/reports/) (each report type is in the left menu)
- [NeoDash 2.4 publishing](https://neo4j-contrib.github.io/neodash/neodash/2.4/user-guide/publishing/)
- [NeoDash commercial: publishing](https://neo4j.com/docs/neodash-commercial/current/user-guide/dashboards/publishing/)
- [NeoDash 2.1 dashboards](https://neo4j.com/labs/neodash/2.1/user-guide/dashboards/)
- [Enterprise Studio dashboards](https://neo4j.com/docs/enterprise-studio/current/tools/dashboards/)
- [Video: building a visual rail planner with NeoDash](https://neo4j.com/videos/103-building-a-visual-rail-planner-with-neodash-nodes2022-niels-de-jong/)
- [Video: YouTube](https://www.youtube.com/watch?v=LGKew-i5KgI)
