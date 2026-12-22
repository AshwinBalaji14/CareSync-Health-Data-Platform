# CareSync Health Network — Metadata-Driven Data Platform

**An end-to-end Azure data engineering platform for a multi-hospital healthcare network** — ingests relational and file-based sources through a single reusable pipeline, transforms data through a **Bronze-Silver-Gold lakehouse**, and auto-audits every run with email alerts.

> Full written walkthrough (architecture, every pipeline, every tool, stage by stage): [`docs/CareSync-Project-Documentation.pdf`](docs/CareSync-Project-Documentation.pdf)

---

## Tools & Technologies

| Category | Technologies |
|----------|-------------|
| **Orchestration** | `Azure Data Factory` `ADF Pipelines` `Linked Services` `Datasets` |
| **Data Lake** | `Azure Data Lake Storage Gen2` `Delta Lake` |
| **Compute & Transform** | `Azure Databricks` `PySpark` `Spark SQL` |
| **Data Governance** | `Unity Catalog` `Storage Credentials` `External Locations` |
| **Metadata Store** | `Azure SQL Database` `Control Tables` |
| **Secret Management** | `Azure Key Vault` `Managed Identity` |
| **Notifications** | `Azure Logic Apps` `HTTP Webhook` `Gmail Integration` |
| **Source Systems** | `PostgreSQL (Neon)` `CSV Flat Files` |
| **CI/CD** | `GitHub` `ADF Git Integration` `Databricks Repos` |
| **Consumption** | `Databricks AI/BI Dashboard` `Genie Agent` `Genie ONE` |
| **Languages** | `Python` `PySpark` `Spark SQL` `T-SQL` |

---

## High-Level Architecture

The platform connects two distinct source systems through a single orchestration layer, transforms data across three medallion layers, and serves curated tables to dashboards and AI agents.

<p align="center">
  <img src="docs/images/01_architecture_overview.png" alt="CareSync High-Level Architecture" width="100%"/>
</p>

**How it flows:**
1. **Data Sources** — Neon Postgres (hospitals, doctors, patients) + ADLS CSV files (lab results, insurance)
2. **Orchestration** — ADF reads a SQL control table to decide what to ingest, how, and when
3. **Transformation** — Databricks notebooks move data through Bronze → Silver → Gold layers
4. **Governance** — Unity Catalog manages access; Key Vault stores secrets; Managed Identity removes credential passing
5. **Consumption** — Gold tables feed AI/BI Dashboards and a Genie natural-language query agent
6. **Alerting** — Every run triggers an email with per-table success/failure status via Logic Apps

---

## The Problem

CareSync Health Network keeps patient, doctor, and hospital records in its own internal Postgres database, while daily lab results and insurance details arrive from outside partners as flat files. Without a unified platform:

- Patient, lab, and insurance data live in **separate silos** that never align automatically
- Every new hospital, doctor, or partner file needs a **one-off integration job**
- **No tracking** of what ran and what didn't — reports go stale silently
- **No alerting** — failures are discovered only when someone checks manually

## The Solution

A **metadata-driven** pipeline framework where adding a new data source means adding a row to a SQL table, not building a new pipeline:

- **One pipeline handles all sources** — both full and incremental (watermark-based) loads run from the same framework
- **Bronze → Silver → Gold** applied identically regardless of source type
- **Every run is audited** at the table level with per-stage status tracking
- **Automatic email alerts** on every run — success or failure, with per-table breakdown
- **Credential-less storage access** via managed identity and Unity Catalog
- **Git-backed CI/CD** for both ADF and Databricks

---

## Data Flow — Medallion Architecture

Data moves through four zones, each with a clear purpose. No data skips a layer.

<p align="center">
  <img src="docs/images/06_medallion_flow.png" alt="Medallion Architecture: Landing → Bronze → Silver → Gold" width="100%"/>
</p>

| Layer | Purpose | Format | Load Strategy |
|-------|---------|--------|---------------|
| **Landing** | Raw files exactly as received | CSV / Parquet in ADLS folders | Partitioned by `YYYY/MM/DD` |
| **Bronze** | Append-only history with timestamps | Delta tables in Unity Catalog | Append with `landing_timestamp` + `insert_timestamp` |
| **Silver** | Clean, current-state records | Delta tables | **FULL** (overwrite) / **APPEND** / **MERGE** (upsert via dynamic `MERGE INTO`) |
| **Gold** | Curated reporting & analytics tables | Delta tables | `CREATE OR REPLACE TABLE` with joins, aggregations, window functions |

**Gold tables built in this project:**

| Gold Table | What It Produces |
|------------|-----------------|
| `patient_360` | Complete patient view — demographics, hospital, doctor, latest labs, insurance — all joined from silver |
| `hospital_daily_summary` | Daily per-hospital metrics — patient count, doctor count, lab volume, insurance coverage |
| `lab_test_trends` | Day-over-day and month-over-month lab result trends using `LAG()` window functions |

---

## Pipeline Orchestration — How ADF Runs Everything

A single master pipeline coordinates the entire flow. It doesn't hardcode table names — it reads them from a control table at runtime.

<p align="center">
  <img src="docs/images/07_orchestration_hierarchy.png" alt="ADF Pipeline Hierarchy" width="100%"/>
</p>

### Pipeline Breakdown

| Pipeline | Role | Key Mechanism |
|----------|------|--------------|
| **`PL_MASTER`** | Top-level orchestrator | Runs two `SOURCE_TO_SILVER` in parallel (one per source system), then `SILVER_TO_GOLD`, then `SEND_EMAIL` |
| **`PL_SOURCE_TO_SILVER_MAIN`** | Per-source-system coordinator | Lookups active tables from `ctrl.table_config`, loops through each with `ForEach` |
| **`PL_SOURCE_TO_SILVER_INNER`** | Per-table worker | Reads table config → copies data to landing → calls Databricks notebooks for Bronze + Silver |
| **`PL_SILVER_TO_GOLD`** | Gold layer builder | Loops through gold table configs, calls a dedicated Databricks notebook per gold table |
| **`PL_SEND_EMAIL`** | Status reporter | Queries `audit_log`, builds JSON payload, POSTs to Logic Apps HTTP endpoint |

---

## Metadata-Driven Control Framework

This is the **core design pattern** of the project. Instead of hardcoding table names and load logic into pipelines, everything is driven by three SQL control tables:

<p align="center">
  <img src="docs/images/04_control_framework_er.png" alt="Control Framework ER — table_config, watermark, audit_log" width="100%"/>
</p>

| Table | Purpose |
|-------|---------|
| **`ctrl.table_config`** | Defines every table to process — source system, stage, load type (FULL/APPEND/MERGE), merge keys, watermark column, active flag |
| **`ctrl.watermark`** | Tracks the last-processed timestamp for incremental tables — read before each run, updated after success |
| **`ctrl.audit_log`** | One row per table per run — records `adf_run_id`, stage, status (IN_PROGRESS → SUCCESS/FAILED), and `records_written` |

**To onboard a new table:** insert one row into `table_config` (and optionally `watermark`). No pipeline changes needed.

---

## Failure Handling & Audit Trail

Every pipeline stage follows the same pattern — log before execution, branch on outcome:

<p align="center">
  <img src="docs/images/07b_failure_handling.png" alt="Failure Handling Pattern" width="100%"/>
</p>

- **Before execution:** Insert `audit_log` row with `status = IN_PROGRESS`
- **On success:** Update to `SUCCESS` with `records_written` count returned from the Databricks notebook
- **On failure:** Update to `FAILED`, then trigger a `Fail` activity so ADF marks the run red — but other tables in the same `ForEach` continue processing

This means a single table's failure **does not block** the rest of the batch.

---

## Automated Email Notifications

After every run (success or failure), the pipeline sends a formatted status email:

<p align="center">
  <img src="docs/images/10_email_flow.png" alt="Status Email Flow — ADF → Logic Apps → Gmail" width="100%"/>
</p>

**How it works:**
1. `PL_SEND_EMAIL` runs two parallel Lookups against `ctrl.audit_log` — one for successes, one for failures
2. Builds a dynamic subject line: `<environment> | SUCCESS/FAILED | <run_id>`
3. POSTs a JSON envelope to an **Azure Logic Apps** HTTP trigger
4. Logic Apps converts the JSON to an **HTML table**, composes the email body, and sends via Gmail

---

## Repository Layout

```
CareSync-Health-Data-Platform/
├── adf/
│   ├── pipeline/              # ADF pipeline JSON definitions
│   │   ├── PL_MASTER.json
│   │   ├── PL_SOURCE_TO_SILVER_MAIN.json
│   │   ├── PL_SOURCE_TO_SILVER_INNER.json
│   │   ├── PL_SILVER_TO_GOLD.json
│   │   └── PL_SEND_EMAIL.json
│   ├── dataset/               # ADF dataset definitions (Postgres, CSV, SQL, ADLS)
│   └── linkedService/         # Connection configs (Databricks, ADLS, Key Vault, SQL, Postgres)
├── databricks/
│   ├── Landing_to_bronze.ipynb     # Lands raw files into Bronze Delta tables
│   ├── Bronze_to_Silver.ipynb      # FULL / APPEND / MERGE logic into Silver
│   ├── Prepare calendar table.ipynb # Date dimension (1940–2030)
│   └── Gold/
│       ├── NB_patient_360.py              # 360-degree patient view
│       ├── NB_hospital_daily_summary.py   # Daily hospital metrics
│       └── NB_lab_test_trends.py          # Lab trends with LAG() windows
├── sql/
│   ├── 00_create_source_tables_postgres.sql  # Source DDL + seed data
│   ├── 01_create_control_tables.sql          # ctrl schema setup + seed
│   └── 02_drop_control_tables.sql            # Teardown script
├── docs/
│   ├── 01 through 12 — *.md        # Detailed per-topic documentation
│   ├── images/                      # Architecture & flow diagrams (PNG)
│   └── CareSync-Project-Documentation.pdf  # Complete PDF walkthrough
└── README.md
```

---

## Key Design Decisions

| Decision | Why |
|----------|-----|
| **Metadata-driven pipelines** | One generic pipeline handles all tables — no per-table pipeline sprawl |
| **Watermark-based incremental loads** | Only new/changed rows are processed, reducing cost and runtime |
| **Delta Lake `MERGE INTO`** | Dynamically generated upserts handle schema changes without code edits |
| **`ForEach` with continue-on-failure** | One table's failure doesn't block the rest of the batch |
| **Unity Catalog + Managed Identity** | No credentials in code — storage access is granted via IAM roles |
| **Logic Apps for email** | Decouples notification logic from ADF — email format changes don't require a pipeline redeploy |
| **Git-backed CI/CD** | ADF publishes from `main` only; Databricks runs from a shared repo path, not personal folders |

---

## Documentation

For detailed walkthroughs with diagrams and code explanations for every component:

| # | Topic | What It Covers |
|---|-------|---------------|
| 1 | [Architecture Overview](docs/01-architecture-overview.md) | End-to-end system map, component roles |
| 2 | [Data Sources](docs/02-data-sources.md) | Postgres schema, CSV file formats, ER diagram |
| 3 | [Cloud Environment](docs/03-cloud-environment.md) | Azure resource group, service setup |
| 4 | [Control Framework](docs/04-metadata-control-framework.md) | `table_config`, `watermark`, `audit_log` DDL and logic |
| 5 | [Ingestion & Landing](docs/05-ingestion-landing-zone.md) | ADLS folder structure, copy activities |
| 6 | [Medallion Architecture](docs/06-medallion-architecture.md) | Bronze/Silver/Gold transformation logic |
| 7 | [Orchestration Pipelines](docs/07-orchestration-pipelines.md) | Full ADF pipeline walkthrough with activity-level detail |
| 8 | [Governance & Security](docs/08-governance-security.md) | Key Vault, Unity Catalog, managed identity chain |
| 9 | [CI/CD Process](docs/09-cicd-process.md) | ADF Git mode, Databricks Repos, branch strategy |
| 10 | [Email Notifications](docs/10-email-notifications.md) | Logic Apps integration, dynamic email construction |
| 11 | [Consumption Layer](docs/11-consumption-layer.md) | AI/BI Dashboard, Genie Agent, Genie ONE |
| 12 | [Interview Prep Q&A](docs/12-interview-prep-qa.md) | Design rationale, tradeoffs, failure scenarios |

---

## Resume Summary

> Designed and built an end-to-end, metadata-driven data engineering platform for a multi-hospital healthcare network, ingesting relational data from an internal hospital system alongside recurring file-based feeds from external partners, then transforming it through a Bronze-Silver-Gold medallion architecture on Databricks. A single reusable Azure Data Factory pipeline, driven entirely by a SQL control table, handles both full and incremental (watermark-based) loads across every source without per-table pipeline logic, with every run automatically audited and reported by email. Implemented with Unity Catalog governance, credential-less storage access, and a GitHub-based CI/CD workflow for both Azure Data Factory and Databricks.
