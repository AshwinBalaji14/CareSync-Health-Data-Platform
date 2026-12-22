# 6. Medallion Architecture — Data Transformation

```mermaid
flowchart LR
    subgraph Landing["ADLS landing/"]
        LF["&lt;source_system&gt;/&lt;table&gt;/&lt;landing_timestamp&gt;/"]
    end
    subgraph Bronze["adb_caresync.bronze.*"]
        BT["append-only<br/>+ landing_timestamp<br/>+ insert_timestamp"]
    end
    subgraph Silver["adb_caresync.silver.*"]
        ST["FULL: overwrite<br/>APPEND: add rows<br/>MERGE: upsert on merge_keys"]
    end
    subgraph Gold["adb_caresync.gold.*"]
        GT["patient_360<br/>hospital_daily_summary<br/>lab_test_trends"]
    end

    LF -->|Landing_to_Bronze.ipynb| BT
    BT -->|Bronze_to_Silver.ipynb| ST
    ST -->|NB_patient_360 / NB_hospital_daily_summary / NB_lab_test_trends| GT
```

## 6.1 Bronze Layer — [`Landing_to_bronze.ipynb`](../databricks/Landing_to_bronze.ipynb)

Takes four widgets — `source_system`, `table_name`, `landing_timestamp`, `source_file_format` — and does exactly one job: copy whatever landed for this run into bronze, untouched.

**No new file, no failure.** Before reading anything, the notebook checks whether the `source/table/landing_timestamp` path actually exists:

```python
missing_path = next((path for path in [source_path, table_path, landing_path] if not path_exists(path)), None)
if missing_path:
    print(message)
    dbutils.notebook.exit(message)
```

This happens legitimately on an incremental run where nothing new arrived — exiting cleanly here (instead of raising) is what keeps a zero-new-rows incremental run a normal `SUCCESS` in the audit log rather than a false `FAILED`.

When there is data, it's read as CSV or Parquet depending on `source_file_format`, stamped with `landing_timestamp` and `insert_timestamp` columns, and **appended** into `adb_caresync.bronze.<table_name>`. Bronze is never overwritten — it's the complete raw history of every load that has ever landed, in exactly the shape it arrived.

## 6.2 Silver Layer — [`Bronze_to_Silver.ipynb`](../databricks/Bronze_to_Silver.ipynb)

Takes `landing_timestamp`, `table_name`, `merge_keys`, `load_type` as widgets. Reads **only the bronze rows matching the current `landing_timestamp`** (not bronze's full history), and writes to silver according to `load_type`:

| load_type | Behavior | Used for |
|---|---|---|
| `FULL` | Overwrite the entire silver table | `hospitals`, `doctors`, `insurance_providers` |
| `APPEND` | Add the new rows as-is | `lab_results` — new tests accumulate, never revised |
| `MERGE` | Generated `MERGE INTO`, keyed on `merge_keys` | `patients` — matched rows updated (except `insert_timestamp`), unmatched rows inserted |

The `MERGE` path is built dynamically from the dataframe's own columns — no hardcoded column list:

```python
merge_condition = " AND ".join([f"target.`{key}` = source.`{key}`" for key in merge_key_list])
update_assignments = ", ".join([f"target.`{c}` = source.`{c}`" for c in updated_df.columns if c != "insert_timestamp"])
```

Excluding `insert_timestamp` from the update list means a patient's original insert time survives every subsequent update — only `update_timestamp` moves. If the silver table doesn't exist yet, the first run for a `MERGE` table is just a plain overwrite. Every path finishes by returning the processed row count through `dbutils.notebook.exit(str(record_count))` — this is exactly what shows up as `records_written` in `ctrl.audit_log`.

## 6.3 Calendar Dimension — [`Prepare calendar table.ipynb`](../databricks/Prepare%20calendar%20table.ipynb)

A one-time notebook that builds `adb_caresync.silver.calendar` spanning **1940-01-01 to 2030-12-31** in pure SQL, using `sequence()` + `explode()` over a date range, with the standard set of derived columns: year, quarter, month name, week of year, day name, weekend flag, month/quarter/year start & end dates, and a leap-year flag. This is the table the gold layer joins against for its daily and monthly rollups below.

## 6.4 Gold Layer

Three notebooks, each built from the STTM (source-to-target mapping) workbook at [`databricks/Gold/sttm_silver_to_gold.xlsx`](../databricks/Gold/sttm_silver_to_gold.xlsx), all full rebuilds on every run:

### [`NB_patient_360.py`](../databricks/Gold/NB_patient_360.py)
One row per patient. Left-joins `hospitals` and `insurance_providers` for descriptive attributes, and aggregates `lab_results` per patient into total/abnormal/critical test counts plus the most recent test date.

### [`NB_hospital_daily_summary.py`](../databricks/Gold/NB_hospital_daily_summary.py)
One row per hospital per day. Aggregates `lab_results` by hospital and test date, enriches with the `calendar` table (day name, weekend flag), and computes **day-over-day test volume change** using a `LAG` window function partitioned by hospital:

```sql
LAG(total_tests) OVER (PARTITION BY hospital_id ORDER BY summary_date) AS prev_day_total_tests
```

### [`NB_lab_test_trends.py`](../databricks/Gold/NB_lab_test_trends.py)
One row per test per month. Aggregates `lab_results` by test name and month, enriched with `calendar`, and computes **month-over-month change in abnormal-result rate**, again via `LAG`, partitioned by test name.

All three finish the same way as the silver notebook — `spark.table(...).count()` returned via `dbutils.notebook.exit()`.
