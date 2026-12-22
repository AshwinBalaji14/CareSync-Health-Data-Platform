# CareSync Health Network — Metadata-Driven Data Platform

An end-to-end data engineering platform for a multi-hospital healthcare network, built on **Azure Data Factory** and **Azure Databricks**. It unifies two very different data sources — a relational hospital system of record and recurring partner file drops — into a governed, auditable **Bronze → Silver → Gold** lakehouse, using a single metadata-driven pipeline instead of one pipeline per table.

> 📄 Full written walkthrough (architecture, every pipeline, every tool, stage by stage): [`docs/CareSync-Project-Documentation.pdf`](docs/CareSync-Project-Documentation.pdf)

---

## The Problem

CareSync Health Network keeps patient, doctor, and hospital records in its own internal system, while daily lab results and insurance details arrive from outside partners as flat files. Reconciling the two manually meant:

- Patient, lab, and insurance data living in silos that never lined up automatically.
- Every new hospital, doctor, or partner file being a one-off integration job.
- No tracking of what ran and what didn't — reports went stale silently.

## The Solution

A single reusable ingestion pipeline, driven entirely by rows in a SQL control table, feeding a standard medallion architecture in Databricks:

- **Onboard a new table by adding a row**, not writing a new pipeline — both full and incremental (watermark-based) loads run off the same framework.
- **Bronze → Silver → Gold**, applied identically regardless of source: bronze is raw append-only history, silver is clean current state, gold is curated reporting tables.
- **Every run is audited** — per table, per stage, per run — and a status email goes out automatically whether the run succeeds or fails.
- **Credential-less storage access** via managed identity and Unity Catalog, secrets centralized in Key Vault.
- **Git-backed CI/CD** for both ADF and Databricks, via feature branches and pull requests.

## Architecture

```mermaid
flowchart LR
    subgraph Sources
        PG[(Neon Postgres<br/>hospitals · doctors · patients)]
        CSV[(ADLS CSV<br/>lab_results · insurance_providers)]
    end

    subgraph Orchestration["Orchestration — Azure Data Factory"]
        ADF[ADF Pipelines]
        CTRL[(Azure SQL<br/>ctrl: table_config · watermark · audit_log)]
    end

    subgraph Transform["Data Transformation — Databricks"]
        BR[(Bronze)]
        SV[(Silver)]
        GD[(Gold)]
        BR --> SV --> GD
    end

    subgraph Gov["Governance & Security"]
        UC[Unity Catalog]
        KV[Key Vault]
        LA[Logic Apps<br/>email alert]
    end

    subgraph Consume["Consumption"]
        DASH[AI/BI Dashboard]
        GENIE[Genie Agent]
    end

    PG --> ADF
    CSV --> ADF
    ADF -->|landing zone| BR
    ADF <-.->|metadata + audit| CTRL
    GD --> DASH
    GD --> GENIE
    ADF -.-> LA
    UC -.-> Transform
    KV -.-> ADF
```

See [`docs/01-architecture-overview.md`](docs/01-architecture-overview.md) for the annotated version of this diagram and how every block maps to a section of the docs below.

## Repository Layout

```
├── docs/                 Full documentation, one file per concern
├── sql/                  Control-framework DDL + seed data, source table DDL
├── adf/                  Azure Data Factory pipelines, datasets, linked services (JSON)
└── databricks/           PySpark/SQL notebooks — bronze, silver, gold, calendar dimension
```

## Documentation Index

| # | Topic |
|---|---|
| 1 | [Architecture Overview](docs/01-architecture-overview.md) |
| 2 | [Data Sources](docs/02-data-sources.md) |
| 3 | [Cloud Environment & Core Services](docs/03-cloud-environment.md) |
| 4 | [Metadata-Driven Control Framework](docs/04-metadata-control-framework.md) |
| 5 | [Ingestion & Landing Zone](docs/05-ingestion-landing-zone.md) |
| 6 | [Medallion Architecture — Transformation](docs/06-medallion-architecture.md) |
| 7 | [Orchestration — ADF Pipelines](docs/07-orchestration-pipelines.md) |
| 8 | [Governance & Security](docs/08-governance-security.md) |
| 9 | [CI/CD Process](docs/09-cicd-process.md) |
| 10 | [Automated Email Notifications](docs/10-email-notifications.md) |
| 11 | [Consumption Layer](docs/11-consumption-layer.md) |
| 12 | [Interview Prep — Q&A](docs/12-interview-prep-qa.md) |

## Tech Stack

**Orchestration:** Azure Data Factory (metadata-driven pipelines, full & incremental loads)
**Data Platform:** Databricks, Delta Lake, Unity Catalog, ADLS Gen2
**Sources:** PostgreSQL (Neon), Azure SQL Database, CSV partner feeds
**Transformation:** PySpark, Spark SQL, Delta `MERGE INTO`, window functions
**Governance:** Azure Key Vault, managed identity, Unity Catalog storage credentials
**Automation:** Azure Logic Apps, metadata-driven audit logging
**CI/CD:** GitHub (ADF Git integration + Databricks Repos), feature-branch/PR workflow
**Consumption:** Databricks AI/BI Dashboards, Genie Agent, Genie ONE

## Resume Summary

> Designed and built an end-to-end, metadata-driven data engineering platform for a multi-hospital healthcare network, ingesting relational data from an internal hospital system alongside recurring file-based feeds from external partners, then transforming it through a Bronze–Silver–Gold medallion architecture on Databricks. A single reusable Azure Data Factory pipeline, driven entirely by a SQL control table, handles both full and incremental (watermark-based) loads across every source without per-table pipeline logic, with every run automatically audited and reported by email. Implemented with Unity Catalog governance, credential-less storage access, and a GitHub-based CI/CD workflow for both Azure Data Factory and Databricks.
