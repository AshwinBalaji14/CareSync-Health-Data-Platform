# 4. Metadata-Driven Control Framework

This is the core design decision of the whole project: **every source table and every gold table is a row of configuration, not a pipeline.** Three tables in Azure SQL Database (the `ctrl` schema — DDL in [`sql/01_create_control_tables.sql`](../sql/01_create_control_tables.sql)) drive everything.

## 4.1 Why Metadata-Driven

Without this framework, onboarding a new source table would mean cloning a pipeline, rewiring its Copy activity, and redeploying — one pipeline per table, drifting out of sync over time. Instead:

- The **`stage`** column on each row decides which of the two main pipeline paths (`SOURCE_TO_SILVER` or `SILVER_TO_GOLD`) picks it up.
- The **`is_active`** flag turns a table on or off without touching any pipeline logic at all.
- Onboarding a new table = **one `INSERT` statement**, not a new pipeline.

## 4.2 Table Relationships

```mermaid
erDiagram
    table_config ||--o| watermark : "table_id (1:1, incremental only)"
    table_config ||--o{ audit_log : "table_id (1:N, one row per run)"

    table_config {
        int table_id PK
        varchar source_system
        varchar source_schema_name
        varchar source_table_name
        varchar source_file_format
        varchar source_path
        varchar bronze_table_name
        varchar silver_table_name
        varchar gold_table_name
        varchar load_type "FULL / APPEND / MERGE"
        varchar watermark_column
        varchar merge_keys
        varchar stage "SOURCE_TO_SILVER / SILVER_TO_GOLD"
        bit is_active
    }
    watermark {
        int table_id PK_FK
        varchar watermark_value
        datetime2 last_updated_timestamp
    }
    audit_log {
        int audit_id PK
        varchar adf_run_id
        int table_id FK
        varchar stage
        varchar status "IN_PROGRESS / SUCCESS / FAILED"
        int records_written
        datetime2 start_time
        datetime2 end_time
    }
```

## 4.3 `ctrl.table_config` — The Seed Data

All eight configured rows — five `SOURCE_TO_SILVER`, three `SILVER_TO_GOLD`:

| id | source_system | table / gold table | load_type | watermark_column | merge_keys | stage |
|---|---|---|---|---|---|---|
| 1 | neon_postgres | hospitals | FULL | – | – | SOURCE_TO_SILVER |
| 2 | neon_postgres | doctors | FULL | – | – | SOURCE_TO_SILVER |
| 3 | neon_postgres | patients | MERGE | updated_at | patient_id | SOURCE_TO_SILVER |
| 4 | adls_csv | lab_results | APPEND | reported_at | – | SOURCE_TO_SILVER |
| 5 | adls_csv | insurance_providers | FULL | – | – | SOURCE_TO_SILVER |
| 6 | silver | patient_360 | FULL | – | – | SILVER_TO_GOLD |
| 7 | silver | hospital_daily_summary | FULL | – | – | SILVER_TO_GOLD |
| 8 | silver | lab_test_trends | FULL | – | – | SILVER_TO_GOLD |

The gold-stage rows leave `source_table_name`, `bronze_table_name`, and `silver_table_name` as `NULL` — a gold table is built by joining multiple silver tables inside its notebook, not copied one-for-one from a single source.

## 4.4 `ctrl.watermark`

One row per incremental `table_id` — only `patients` and `lab_results` have rows here, since those are the only `APPEND`/`MERGE` tables. Both are seeded at `1900-01-01` so the very first run pulls full history; every run after that advances the stored value forward.

## 4.5 `ctrl.audit_log`

One row per table, per run, per stage — the complete record of everything that has ever executed:

- `status` is one of `IN_PROGRESS`, `SUCCESS`, `FAILED`.
- `records_written` comes straight back from whichever Databricks notebook processed that table, via `dbutils.notebook.exit()`.
- This is the table both the pipeline's own failure handling and the status email (see [10 — Email Notifications](10-email-notifications.md)) query against.
- Every row from one end-to-end run shares the same `adf_run_id` (`@pipeline().RunId`), which is what lets the email pipeline summarize an entire run in one query.

## 4.6 What "Metadata-Driven" Buys You

| Without the framework | With `ctrl.table_config` |
|---|---|
| New table → new pipeline, new deployment | New table → one `INSERT` |
| Full vs. incremental logic duplicated per pipeline | One `IfCondition` on `load_type != 'FULL'`, reused everywhere |
| No consistent audit trail | Every stage of every run logged the same way |
| Turning a table off means disabling/removing a pipeline | `UPDATE ctrl.table_config SET is_active = 0` |
