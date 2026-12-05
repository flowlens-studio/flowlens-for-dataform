<p align="center">
  <img src="./icon.png" width="108" alt="FlowLens for Dataform Logo" />
</p>

<h1 align="center">FlowLens for Dataform</h1>

<p align="center">
  <strong>100% Offline Architecture Graph, CTE &amp; <code>JOIN ON</code> Visualizer, and Static <code>Grain</code> Analyzer for Google Cloud Dataform v3 &amp; BigQuery SQL.</strong>
</p>

Built for Analytics Engineers, Data Architects, and Google Cloud Consultants working in **VS Code, Cursor, Antigravity, and Windsurf**.

---

## Why FlowLens?

Most SQL and Dataform extensions require cloud credentials, local CLI/Node setup inside every repo, or render unreadable spaghetti graphs on large repositories. **FlowLens** works out of the box in 1 second with **zero workspace pollution** and **zero cloud telemetry**:

1. **Zero-Config, 100% Offline Compilation**
   - Ships with a self-contained `@dataform/core` runtime and compiles inside an isolated system temp directory (`/tmp/flowlens-stage`).
   - Never writes `node_modules` or temporary files into your Git repository, and works behind strict corporate firewalls with no GCP credentials required.
   - Live **`Config` Override** popover lets you preview custom `defaultProject`, `defaultDataset`, `tablePrefix`, `schemaSuffix`, and `workflow_settings.yaml` `vars` on the fly.

2. **Global `Project Graph` with Dataflow-Ordered Layer Swimlanes**
   - Automatically extracts business layers (e.g., `00_stg` → `01_int` → `03_dwh` → `04_dm`) ordered strictly by net SQL dependency flow rather than alphabetical folder names.
   - Smart auto-collapse for repositories with `> 20` models, **1-Hop direct flow highlighting** with arched skip-layer routing, full-name search across collapsed layers with spotlight zoom, and pre-populated `Tag` filtering.
   - Summarizes assertions and tests cleanly on each model card (`Embed | Assert | Test`) instead of cluttering your canvas with ratusan test nodes.

3. **File-Centric `Model Graph` with Verbatim `JOIN ON`, `Grain` & Static `Data Type`**
   - Wraps internal `.sqlx` / `.sql` logic inside a clean **Core Model Envelope** (`SOURCE` → `CTE / SUB-SQL` → `OUTPUT` → `DEPENDENT`) using multi-port orthogonal routing that eliminates tangled lines.
   - **Verbatim `JOIN ON / USING` Inspection**: Hover or select edges to inspect full multi-line join conditions directly on the graph.
   - **Zero-Guesswork `Grain` Detection**: Highlights syntactically provable grain transformations (`GROUP BY`, strict `QUALIFY ROW_NUMBER() = 1` `DEDUP`, `PK` from `uniqueKey`, `DISTINCT`, `AGG (1 row)`, and `CROSS / UNNEST` expansion) with click-to-inspect SQL clauses.
   - **Cross-Model `SELECT *` & Static BigQuery `Data Type` Propagation**: Expands `*`, `* EXCEPT(...)`, and `* REPLACE(...)` across upstream models and CTEs, displaying provable BigQuery types (`INT64`, `FLOAT64`, `STRING`, `BOOL`, `DATE`, `TIMESTAMP`, or honest `UNKNOWN` when undeclared).
   - **Pinned 3-Slot QA Footer**: Displays `Embedded Assertions | External Assertions | Unit Tests` with one-click jump to source lines.

4. **AI-Assistant Friendly 3-Column Layout & Native Compiled SQL**
   - **Left Column**: `.sqlx` source and native read-only `[Compiled] *.sql` editors (supporting full Incremental vs. Full Refresh SQL inspection, native search, and copy).
   - **Middle Column**: Persistent `Project` master tab + side-by-side `Model` tabs.
   - **Right Column Protected**: Never hijacks or resizes your right-hand AI coding pane (Claude Code, Cursor Chat, Copilot, etc.).

5. **SQLX Language Intelligence**
   - Rich hover cards for `${ref(...)}` (including dynamic `constants.*` expressions), `Cmd/Ctrl + Click` Go-to-Definition across `.sqlx`, `includes/*.js`, and CTEs, plus inline resolved target hints.

---

## Quick Start

1. Open any folder containing a Dataform v3 project (`workflow_settings.yaml`) or standalone BigQuery `.sql` file.
2. Trigger FlowLens from any of three entry points:
   - **Activity Bar**: Click the **FlowLens** icon on the left sidebar to access `Project Graph`, `Model Graph`, `Compiled SQL`, and discovered **Workspace Repositories**.
   - **Top-of-File CodeLens**: Click `FlowLens: [ Project Graph ] [ Model Graph ] [ Compiled SQL ]` at line 1 of any `.sqlx` file.
   - **Editor / Explorer Context Menu**: Right-click inside any `.sqlx` / `.sql` editor or folder.

---

## Extension Settings

| Setting | Default | Description |
| :--- | :--- | :--- |
| `flowLens.codeLens.enabled` | `true` | Show the pure-text FlowLens action bar at the top of `.sqlx` and `.sql` files. |
| `flowLens.inlayHints.enabled` | `true` | Show inline resolved hints for `constants.*` and dynamic `ref()` expressions. |
| `flowLens.compileOnSave` | `true` | Automatically recompile the Dataform project when saving `.sqlx`, `.js`, or `workflow_settings.yaml`. |
| `flowLens.cliPath` | `"dataform"` | Optional custom path to Dataform CLI (bundled offline `@dataform/core` is used automatically). |

---

## Privacy & Security

FlowLens runs **100% locally and offline** inside your IDE. Zero SQL code, schema metadata, or telemetry ever leaves your machine.

---

*Google Cloud, BigQuery, and Dataform are trademarks of Google LLC. FlowLens Studio is an independent publisher and is not affiliated with or endorsed by Google LLC.*
