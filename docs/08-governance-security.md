# 8. Governance & Security

## 8.1 Unity Catalog

A single catalog, `adb_caresync`, holds the `bronze`, `silver`, and `gold` schemas used throughout the project, plus a `landing` schema that wraps the ADLS landing zone as a Unity Catalog **volume**. Every notebook reads and writes through this one catalog — there's no separate metastore or catalog per layer.

```mermaid
flowchart TB
    subgraph UC["Unity Catalog — adb_caresync"]
        LND["landing (volume)"]
        BRZ["bronze"]
        SLV["silver"]
        GLD["gold"]
    end
    AC["Access Connector<br/>(Azure resource)"] -->|"Storage Blob Data Contributor"| ADLS[(ADLS Gen2)]
    AC -->|registered as| SC["Storage Credential"]
    SC -->|scoped to path| EL["External Location"]
    EL -->|mounted as| LND
```

## 8.2 Access Control & Managed Identity

No account keys or storage passwords appear anywhere in this project:

- ADF's **managed identity** and the Databricks workspace's **access connector** are each granted `Storage Blob Data Contributor` directly on the ADLS account.
- Unity Catalog's storage credential objects are what actually broker access at the notebook level.
- Postgres and the metadata SQL database are the only places a real password exists, and even those never appear in a linked service definition — they're pulled from Key Vault at runtime (see [03 — Cloud Environment](03-cloud-environment.md)).

## 8.3 Secrets Management via Key Vault

The three secrets in `caresync-keyvault` map directly onto the linked services that need them:

- `adb-token` authenticates every Databricks notebook call ADF makes.
- `metadata-db-password` and `postgres-password` back the two SQL-based linked services.

Centralizing them in one Key Vault means rotating a credential is a one-place change, not a hunt through pipeline JSON across five linked services and however many pipelines reference them.

## 8.4 Why This Matters Beyond "Best Practice"

In a healthcare context specifically, this isn't just hygiene:

- **No embedded credentials** means a leaked pipeline export (e.g. committed to a public repo) doesn't leak a working password — only a resource name and an encrypted-at-rest reference tied to that specific ADF instance's own key.
- **Role-based, resource-scoped access** (Storage Blob Data Contributor, scoped to one storage account) means a compromised identity can't reach unrelated resources.
- **Unity Catalog's volume abstraction** means notebooks never hardcode a storage account URL or SAS token — they reference a catalog path, and the underlying credential can rotate without touching a single line of PySpark.
