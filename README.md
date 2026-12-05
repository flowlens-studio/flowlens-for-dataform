<p align="center">
  <img src="./icon.png" width="104" alt="FlowLens for Dataform Logo" />
</p>

<h1 align="center">FlowLens for Dataform</h1>

Understand any **Google Cloud Dataform** project and complex **BigQuery SQL** in seconds — **100% offline, zero setup, zero cloud credentials required.**

---

## What You Can Do

### 1. Project Graph — See Layered Architecture at a Glance
Explore your entire Dataform repository organized into clean business layers (`staging` → `intermediate` → `marts`). Collapse layers, spotlight upstream/downstream impact, filter by tag, and check assertion & test counts on every table card.

### 2. Model Graph — Unpack Complex SQLX, Joins & Table Grain
Turn hundreds of lines of nested CTEs and subqueries into a clear, untangled flow diagram:
- **Inspect Join Conditions**: Hover any join line to read the exact `ON` / `USING` logic.
- **Verify Table Grain**: Spot `GROUP BY`, deduplication, primary keys, and row-expanding joins instantly.
- **Check Columns & Types**: Preview output columns (`SELECT *` expanded automatically) with inferred BigQuery data types.

### 3. Side-by-Side Compiled SQL & Instant Navigation
Preview read-only compiled BigQuery SQL (both Incremental and Full Refresh), override target dataset or project variables live, and `Cmd/Ctrl + Click` any `ref()` or constant to jump straight to its source—without touching your right-hand AI chat panel.

---

## Quick Start

1. Open a folder containing a Dataform v3 project (`workflow_settings.yaml`) or any `.sql` file.
2. Click the **FlowLens** icon on the left Activity Bar, or use **`Project Graph` · `Model Graph` · `Compiled SQL`** at the top of any `.sqlx` file.

---

## 100% Local & Private

FlowLens runs entirely on your machine. No SQL queries, schema metadata, or telemetry ever leave your IDE.

---

*Google Cloud, BigQuery, and Dataform are trademarks of Google LLC. FlowLens Studio is an independent publisher and is not affiliated with or endorsed by Google LLC.*
