<p align="center">
  <img src="./icon.png" width="104" alt="FlowLens for Dataform Logo" />
</p>

<h1 align="center">FlowLens for Dataform</h1>

Understand any **Google Cloud Dataform** project and complex **BigQuery SQL** in seconds — **100% offline, zero setup, zero cloud credentials required.**

![FlowLens for Dataform — Side-by-Side SQLX & Model Graph](https://raw.githubusercontent.com/flowlens-studio/flowlens-for-dataform/main/assets/hero-model-split.png)

---

## 1. Project Graph — Layered Architecture at a Glance
Explore your entire Dataform repository organized automatically into clean business layers (`staging` → `intermediate` → `marts`). Spotlight upstream and downstream impact, filter by tag, and inspect assertion & unit test coverage on every table card.

![Global Project Graph with Layer Swimlanes](https://raw.githubusercontent.com/flowlens-studio/flowlens-for-dataform/main/assets/project-graph.png)

---

## 2. Model Graph — Joins, Grain & Static BigQuery Types
Unpack nested CTEs and subqueries into an untangled flow diagram. Inspect exact `JOIN ON` clauses, verify table grain (`GROUP BY`, deduplication, `PK`), and preview expanded output columns with inferred BigQuery data types (`DATE`, `STRING`, `INT64`, `FLOAT64`).

![Static BigQuery Data Types & Grain Analysis](https://raw.githubusercontent.com/flowlens-studio/flowlens-for-dataform/main/assets/columns-types.png)

---

## 3. Compiled SQL & Instant Navigation
Preview read-only compiled BigQuery SQL (Incremental & Full Refresh), test custom target/variable overrides live, and `Cmd/Ctrl + Click` any `ref()` or constant to jump to its source—without touching your right-hand AI chat panel.

---

## Quick Start

1. Open a folder containing a Dataform v3 project (`workflow_settings.yaml`) or any `.sql` file.
2. Click the **FlowLens** icon on the left Activity Bar, or click **`Project Graph` · `Model Graph` · `Compiled SQL`** at the top of any `.sqlx` file.

---

## 100% Local & Private

FlowLens runs entirely on your machine. No SQL queries, schema metadata, or telemetry ever leave your IDE.

---

*Google Cloud, BigQuery, and Dataform are trademarks of Google LLC. FlowLens Studio is an independent publisher and is not affiliated with or endorsed by Google LLC.*
