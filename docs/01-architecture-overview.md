# 1. Architecture Overview

## 1.1 Business Problem

CareSync Health Network runs its own internal system of record for hospitals, doctors, and patients, and separately receives daily **lab results** and **insurance provider** data from external partners as flat files. Three problems fall out of that split:

1. Patient records, lab results, and insurance data live in separate systems and don't reconcile automatically.
2. Onboarding a new hospital, doctor, or partner file has no repeatable path into the reporting pipeline — every new source is a one-off integration.
3. Nothing tracks what ran and what didn't, so a broken load surfaces as a stale report days later, not as an alert within minutes.

## 1.2 Solution Shape

The platform is built around three decisions:

- **One pipeline, metadata-driven.** A single ADF pipeline ingests every source — relational tables and CSV files alike — based on rows in a SQL control table (`ctrl.table_config`). Onboarding a new table means inserting a row, not writing new pipeline logic.
- **A standard medallion path.** Every source lands, then moves through the same Bronze → Silver → Gold stages in Databricks, regardless of where it came from.
- **Auditing and alerting as first-class citizens, not an afterthought.** Every stage of every run writes to `ctrl.audit_log`, and a status email fires automatically at the end of every run — success or failure.

## 1.3 High-Level Architecture

```mermaid
flowchart TB
    subgraph SRC["Data Sources"]
        direction LR
        PG[(Neon Postgres<br/>hospitals, doctors, patients)]
        CSV[(ADLS Gen2 — source container<br/>lab_results.csv, insurance_providers.csv)]
    end

    subgraph ADFLAYER["Orchestration — Azure Data Factory"]
        direction TB
        MASTER[PL_MASTER]
        S2S[PL_SOURCE_TO_SILVER_MAIN / INNER]
        S2G[PL_SILVER_TO_GOLD]
        EMAIL[PL_SEND_EMAIL]
        MASTER --> S2S --> S2G --> EMAIL
    end

    subgraph META["Azure SQL — ctrl schema"]
        TC[(table_config)]
        WM[(watermark)]
        AL[(audit_log)]
    end

    subgraph DBX["Databricks — Medallion Transformation"]
        direction LR
        BR[(Bronze<br/>raw, append-only)] --> SV[(Silver<br/>clean, current-state)] --> GD[(Gold<br/>curated reporting)]
    end

    subgraph GOV["Governance & Security"]
        UC[Unity Catalog]
        KV[Azure Key Vault]
        MI[Managed Identity /<br/>Access Connector]
    end

    subgraph OUT["Consumption"]
        DASH[AI/BI Dashboard]
        GENIE[Genie Agent]
        ONE[Genie ONE]
    end

    PG --> S2S
    CSV --> S2S
    S2S -->|lands in ADLS| BR
    S2S -.reads/writes.-> TC
    S2S -.reads/writes.-> WM
    S2S -.writes.-> AL
    S2G -.reads/writes.-> TC
    S2G -.writes.-> AL
    S2G --> SV
    S2G --> GD
    EMAIL -.reads.-> AL
    EMAIL --> LOGICAPP[Logic App → Email]

    GD --> DASH
    GD --> GENIE
    GENIE --> ONE

    KV -.secrets.-> ADFLAYER
    MI -.credential-less access.-> BR
    UC -.governs.-> DBX
```

## 1.4 How the Pieces Map to This Repo

| Block | Where it lives | Covered in |
|---|---|---|
| Source tables (Postgres + CSV) | `sql/00_create_source_tables_postgres.sql` | [02 — Data Sources](02-data-sources.md) |
| Azure services (ADF, ADLS, Key Vault, Databricks) | — (provisioned in Azure) | [03 — Cloud Environment](03-cloud-environment.md) |
| Control framework | `sql/01_create_control_tables.sql` | [04 — Metadata Control Framework](04-metadata-control-framework.md) |
| Landing zone | `adf/pipeline/PL_SOURCE_TO_SILVER_INNER.json` | [05 — Ingestion & Landing Zone](05-ingestion-landing-zone.md) |
| Bronze / Silver / Gold notebooks | `databricks/*.ipynb`, `databricks/Gold/*.py` | [06 — Medallion Architecture](06-medallion-architecture.md) |
| ADF pipeline hierarchy | `adf/pipeline/PL_*.json` | [07 — Orchestration](07-orchestration-pipelines.md) |
| Unity Catalog, Key Vault, managed identity | — (provisioned in Azure) | [08 — Governance & Security](08-governance-security.md) |
| Git integration for ADF + Databricks | — (repo-level setup) | [09 — CI/CD Process](09-cicd-process.md) |
| Status email pipeline | `adf/pipeline/PL_SEND_EMAIL.json` | [10 — Email Notifications](10-email-notifications.md) |
| Dashboard / Genie | — (Databricks workspace) | [11 — Consumption Layer](11-consumption-layer.md) |

## 1.5 Summary

Two structurally different sources — a relational system of record and a stream of partner files — are ingested through one metadata-driven ADF pipeline that supports both full and incremental loads from the same codebase. Databricks turns landed files into a standard bronze–silver–gold structure, with full, append, and merge write strategies handled by two generic notebooks rather than one notebook per table. Every stage of every run is logged, a status email goes out automatically, storage access is credential-less through Unity Catalog and managed identities, and both ADF and Databricks changes flow through the same feature-branch-and-pull-request process. On top of the resulting gold tables sit a dashboard and a natural-language Genie Agent.
