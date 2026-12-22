# 2. Data Sources

CareSync pulls from two structurally different systems — a relational database that is the hospital network's own system of record, and a pair of CSV feeds dropped by outside partners.

## 2.1 Neon Postgres — Internal Hospital System

A serverless Postgres instance (Neon) stands in for CareSync's internal system, holding three related tables, created by [`sql/00_create_source_tables_postgres.sql`](../sql/00_create_source_tables_postgres.sql):

| Table | Grain | Load strategy |
|---|---|---|
| `hospitals` | One row per hospital — name, city, state, type, bed count | `FULL` |
| `doctors` | One row per doctor, FK → `hospitals.hospital_id` | `FULL` |
| `patients` | One row per patient, FK → `hospitals` and (logically) → `insurance_providers` | `MERGE` |

All three carry `created_at` / `updated_at` columns. `patients.updated_at` is what the pipeline uses as the **watermark** for incremental loading — patient records get updated over time (new insurance, address changes), while hospitals and doctors are small, slow-changing reference tables that are simply reloaded in full every run.

## 2.2 ADLS CSV Feeds — External Partner Files

Two partner feeds arrive as CSV files dropped into the `source` container in ADLS Gen2, not as database tables:

| File | Grain | Load strategy |
|---|---|---|
| `lab_results.csv` | One row per lab test, referencing patient/hospital/doctor | `APPEND` |
| `insurance_providers.csv` | One row per insurance provider | `FULL` |

`lab_results` accumulates — new files arrive continuously and existing rows are never revised, so it's append-only incremental, watermarked on `reported_at`. `insurance_providers` changes rarely, so it's reloaded in full like the reference tables above.

## 2.3 Source Entity Relationships

```mermaid
erDiagram
    hospitals ||--o{ doctors : "hospital_id"
    hospitals ||--o{ patients : "registered_hospital_id"
    patients  ||--o{ lab_results : "patient_id"
    hospitals ||--o{ lab_results : "hospital_id"
    doctors   ||--o{ lab_results : "doctor_id"
    insurance_providers ||--o{ patients : "insurance_provider_id"

    hospitals {
        int hospital_id PK
        varchar hospital_name
        varchar city
        varchar state
        varchar hospital_type
        int bed_count
        timestamp created_at
        timestamp updated_at
    }
    doctors {
        int doctor_id PK
        varchar first_name
        varchar last_name
        varchar specialty
        int hospital_id FK
        varchar phone_number
    }
    patients {
        int patient_id PK
        varchar first_name
        varchar last_name
        date date_of_birth
        varchar gender
        int registered_hospital_id FK
        int insurance_provider_id FK
        timestamp updated_at "watermark column"
    }
    lab_results {
        int lab_result_id PK
        int patient_id FK
        int hospital_id FK
        int doctor_id FK
        varchar test_name
        varchar result_value
        varchar result_status
        date test_date
        timestamp reported_at "watermark column"
    }
    insurance_providers {
        int insurance_provider_id PK
        varchar provider_name
        varchar provider_type
        varchar contact_email
        varchar coverage_region
    }
```

`hospitals`, `doctors`, and `patients` live in Postgres; `lab_results` and `insurance_providers` live as CSV in ADLS — but they share the same business keys (`patient_id`, `hospital_id`, `doctor_id`, `insurance_provider_id`), which is what lets the gold layer join across both systems later (see [06 — Medallion Architecture](06-medallion-architecture.md)).

## 2.4 Why This Split Matters for the Pipeline Design

Because the two systems are structurally different (a queryable relational database vs. a dropped file), the ingestion pipeline can't treat every source identically at the copy-activity level — it needs to branch on `source_system`. That branch is exactly what `ctrl.table_config.source_system` and the `Switch` activity inside `PL_SOURCE_TO_SILVER_INNER` exist to drive (see [05 — Ingestion & Landing Zone](05-ingestion-landing-zone.md)). But *after* landing, both paths converge into the same bronze/silver/gold notebooks — the split only matters at the copy step, not beyond it.
