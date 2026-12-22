# 5. Ingestion & Landing Zone

## 5.1 Landing Folder Structure

Every ingested file lands in the same shape, regardless of source:

```
landing/<source_system>/<table_name>/<landing_timestamp>/<file>
```

```mermaid
flowchart LR
    L[landing/] --> NP[neon_postgres/]
    L --> AC[adls_csv/]
    NP --> H[hospitals/]
    NP --> D[doctors/]
    NP --> P[patients/]
    P --> P1["2026-09-10_11:24:18/<br/>Data_&lt;id&gt;.parquet"]
    AC --> LR[lab_results/]
    AC --> IP[insurance_providers/]
    LR --> LR1["2026-09-14_14:40:00/<br/>lab_results_2026_09_14.csv"]
```

Postgres tables land as a single **Parquet** file per run; the CSV feed keeps its **original CSV** file, copied as-is into its own timestamped folder.

Giving every run its own folder — instead of overwriting a fixed path — is what lets bronze stay append-only while still knowing exactly which load a given batch of rows came from: the folder name **is** the `landing_timestamp` value the bronze notebook stamps onto every row it writes (see [06 — Medallion Architecture](06-medallion-architecture.md)).

## 5.2 Per-Table Ingestion Flow (`PL_SOURCE_TO_SILVER_INNER`)

This is where a single table's full journey happens, start to finish:

```mermaid
sequenceDiagram
    participant Main as PL_SOURCE_TO_SILVER_MAIN
    participant Inner as PL_SOURCE_TO_SILVER_INNER
    participant SQL as Azure SQL (ctrl)
    participant Src as Postgres / ADLS CSV
    participant Land as ADLS landing/
    participant DBX as Databricks

    Main->>SQL: INSERT audit_log (IN_PROGRESS)
    Main->>Inner: ExecutePipeline(table_id, adf_run_id)
    Inner->>SQL: Lookup table_config WHERE table_id = ...
    Inner->>Inner: Set start_time
    alt load_type != FULL
        Inner->>SQL: Lookup watermark WHERE table_id = ...
        Inner->>Inner: Store watermark_value variable
    end
    alt source_system = neon_postgres
        Inner->>Src: SELECT * [WHERE watermark_column > watermark_value]
        Src-->>Land: write Parquet
    else source_system = adls_csv
        Inner->>Src: Binary copy (source container)
        Src-->>Land: write CSV, filtered by modifiedDatetimeStart
    end
    Inner->>DBX: Notebook — Landing_to_Bronze
    DBX-->>Inner: bronze row count
    Inner->>DBX: Notebook — Bronze_to_Silver
    DBX-->>Inner: silver row count (runOutput)
    Inner->>SQL: UPDATE audit_log SET status=SUCCESS, records_written=...
    alt load_type != FULL
        Inner->>SQL: UPDATE watermark SET watermark_value = SYSUTCDATETIME()
    end
    Inner-->>Main: pipeline success
    Main->>SQL: (on failure) UPDATE audit_log FAILED + Fail activity
```

## 5.3 Postgres → Landing

Inside the `Switch` on `source_system`, the `neon_postgres` branch builds its source query dynamically rather than always running a plain `SELECT *`:

**Full load** (`hospitals`, `doctors`):
```sql
SELECT * FROM PUBLIC.<table>
```

**Incremental load** (`patients` only, `load_type = MERGE`):
```sql
SELECT * FROM PUBLIC.<table> WHERE <watermark_column> > '<watermark_value>'
```

The watermark value comes from a prior `Lookup` into `ctrl.watermark`, held in a pipeline variable. The result is copied out as **Parquet** into the landing zone.

## 5.4 ADLS CSV → Landing

The `adls_csv` branch runs a plain **binary copy** instead — there's no query to build, since the partner drops a whole file. The copy activity's `modifiedDatetimeStart` is set from the same watermark variable, so an incremental source (`lab_results`) only picks up files dropped since the last run. The file is copied as-is from the `source` container into the same timestamped landing path, keeping its CSV format all the way through to bronze.

## 5.5 Reference

- Pipeline: [`adf/pipeline/PL_SOURCE_TO_SILVER_INNER.json`](../adf/pipeline/PL_SOURCE_TO_SILVER_INNER.json)
- Datasets: [`adf/dataset/DS_PostgreSqlTable1.json`](../adf/dataset/DS_PostgreSqlTable1.json), [`adf/dataset/DS_ADLS_Parquet1.json`](../adf/dataset/DS_ADLS_Parquet1.json), [`adf/dataset/Binary1.json`](../adf/dataset/Binary1.json)
