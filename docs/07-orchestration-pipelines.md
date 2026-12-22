# 7. Orchestration — ADF Pipelines

Five pipelines make up the orchestration layer, each doing one job and calling the next one down.

## 7.1 Pipeline Hierarchy

```mermaid
flowchart TB
    MASTER["PL_MASTER<br/>(entry point, adf_run_id = @pipeline().RunId)"]
    S2S_PG["PL_SOURCE_TO_SILVER_MAIN<br/>source_system = neon_postgres"]
    S2S_CSV["PL_SOURCE_TO_SILVER_MAIN<br/>source_system = adls_csv"]
    INNER["PL_SOURCE_TO_SILVER_INNER<br/>(per table_id)"]
    S2G["PL_SILVER_TO_GOLD<br/>(per gold table_id)"]
    EMAIL["PL_SEND_EMAIL"]

    MASTER -->|parallel| S2S_PG
    MASTER -->|parallel| S2S_CSV
    S2S_PG -->|ForEach active table| INNER
    S2S_CSV -->|ForEach active table| INNER
    MASTER -->|on Completed, both branches| S2G
    S2G -->|ForEach active gold table| GOLDNB["Databricks: Gold/NB_&lt;gold_table_name&gt;"]
    MASTER -->|on Completed, always| EMAIL
```

One shared `adf_run_id` (`@pipeline().RunId`) threads through every level — it's what ties every `ctrl.audit_log` row from one end-to-end run together, no matter which stage or which table it belongs to.

## 7.2 PL_MASTER — [`adf/pipeline/PL_MASTER.json`](../adf/pipeline/PL_MASTER.json)

The entry point for an end-to-end run:

1. Calls `PL_SOURCE_TO_SILVER_MAIN` **twice in parallel** — once with `source_system = neon_postgres`, once with `adls_csv`.
2. Waits for **both to complete**, regardless of success/failure (`dependencyConditions: ["Completed"]`, not `["Succeeded"]`).
3. Calls `PL_SILVER_TO_GOLD` **on completion**, so gold always rebuilds from whatever is currently in silver — even if one source partially failed.
4. Calls `PL_SEND_EMAIL` **on completion**, so a notification always goes out whether the run succeeded or not.

## 7.3 PL_SOURCE_TO_SILVER_MAIN — [`adf/pipeline/PL_SOURCE_TO_SILVER_MAIN.json`](../adf/pipeline/PL_SOURCE_TO_SILVER_MAIN.json)

**Parameters:** `source_system`, `adf_run_id`.

Reads every active `table_config` row for the given `source_system` via `Lookup`, then runs a `ForEach` (non-sequential — tables ingest in parallel) over them. For each table:

1. `insert in progress status` — marks the row `IN_PROGRESS` in `audit_log`.
2. `ingest source to silver` — `ExecutePipeline` hands off to `PL_SOURCE_TO_SILVER_INNER` for the actual work.
3. On failure: `update failed status` writes `FAILED` to `audit_log`, then a **`Fail` activity** runs.

That `Fail` activity matters: without it, an inner-pipeline failure only shows up inside the audit log — the outer pipeline itself would still report `Success` to anything watching ADF's own run history.

## 7.4 PL_SOURCE_TO_SILVER_INNER

Covered in detail in [05 — Ingestion & Landing Zone](05-ingestion-landing-zone.md) — this is the per-table workhorse: read config → (conditionally) read watermark → copy to landing → Landing-to-Bronze → Bronze-to-Silver → update audit status → (conditionally) update watermark.

## 7.5 PL_SILVER_TO_GOLD — [`adf/pipeline/PL_SILVER_TO_GOLD.json`](../adf/pipeline/PL_SILVER_TO_GOLD.json)

**Parameter:** `adf_run_id`.

Structurally identical to `PL_SOURCE_TO_SILVER_MAIN` — `Lookup` + `ForEach` + in-progress/success/failed audit logging — but reading `table_config` rows where `stage = SILVER_TO_GOLD`. Instead of a fixed notebook path, the Databricks notebook activity builds its path **dynamically** from each row's `gold_table_name`:

```
@concat('/Workspace/Repos/caresync-adb-repo/Gold/NB_', item().gold_table_name)
```

One generic activity calls whichever of the three gold notebooks matches the current row, rather than three hardcoded activities.

## 7.6 PL_SEND_EMAIL

Covered in [10 — Email Notifications](10-email-notifications.md).

## 7.7 Failure Handling Pattern

Every `ForEach`-based pipeline in this project follows the same three-part pattern for each item:

```mermaid
flowchart LR
    A["Insert audit_log<br/>status = IN_PROGRESS"] --> B["Execute inner pipeline<br/>/ notebook"]
    B -->|Succeeded| C["Update audit_log<br/>status = SUCCESS, records_written = ..."]
    B -->|Failed| D["Update audit_log<br/>status = FAILED"]
    D --> E["Fail activity<br/>(propagates failure up)"]
```

This is deliberate and repeated identically in `PL_SOURCE_TO_SILVER_MAIN` and `PL_SILVER_TO_GOLD` — a table failing doesn't stop the rest of the `ForEach` (parallel, independent items), but it does get recorded accurately and does get surfaced as a real pipeline failure, not silently swallowed.
