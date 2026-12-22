# 3. Cloud Environment & Core Services

Before any pipeline runs, a set of Azure and Databricks services has to be provisioned and wired together. This section is the final configuration — not a click-by-click setup guide.

## 3.1 Service Inventory

```mermaid
flowchart TB
    subgraph Azure["Azure Subscription"]
        ADF["Azure Data Factory<br/>(Git-integrated)"]
        ADLS["ADLS Gen2<br/>containers: source, landing, + Unity Catalog storage"]
        KV["Azure Key Vault<br/>caresync-keyvault"]
        SQLDB["Azure SQL Database<br/>ctrl schema"]
    end

    subgraph Databricks["Azure Databricks Workspace"]
        CLUSTER["All-purpose cluster"]
        UC["Unity Catalog<br/>catalog: adb_caresync<br/>schemas: landing, bronze, silver, gold"]
        AC["Access Connector<br/>(Azure resource)"]
    end

    EXT["Neon Postgres<br/>(external, internet-hosted)"]

    ADF -->|Linked Services| ADLS
    ADF -->|Linked Services| SQLDB
    ADF -->|Linked Services| EXT
    ADF -->|triggers notebooks| Databricks
    ADF -.resolves secrets.-> KV
    AC -->|Storage Blob Data Contributor| ADLS
    UC -->|storage credential → external location → volume| ADLS
```

## 3.2 Azure Data Factory & Git Integration

Every pipeline, dataset, and linked service lives in one ADF instance, connected to GitHub from the start so changes are version-controlled rather than edited live in the portal.

| Setting | Value |
|---|---|
| Repository type | GitHub |
| Collaboration branch | `main` |
| Publish branch | `adf_publish` (auto-managed by ADF — nobody edits it directly) |
| Root folder | `/` |

Developers work in feature branches off `main`; ADF Studio saves directly to whichever branch is checked out. **Publish is only available from `main`**, never from a feature branch — that's the mechanism that forces every change through review before it can run (see [09 — CI/CD](09-cicd-process.md)).

## 3.3 Azure Data Lake Storage Gen2

Two containers matter operationally:

- **`source`** — where partner CSV files are dropped.
- **`landing`** — the common landing zone both the Postgres and CSV ingestion paths write into (structure covered in [05 — Ingestion & Landing Zone](05-ingestion-landing-zone.md)).

A separate container backs Unity Catalog's default storage location. Access is **credential-less** end-to-end: both ADF's managed identity and the Databricks access connector are granted **Storage Blob Data Contributor** directly on the storage account — neither service holds an account key.

## 3.4 Azure Key Vault

`caresync-keyvault` holds every password the project needs, so nothing is typed directly into a linked service definition:

| Secret | Backs |
|---|---|
| `adb-token` | Databricks personal access token — authenticates ADF's Databricks linked service when it triggers notebook runs |
| `metadata-db-password` | Azure SQL Database linked service (the `ctrl` schema) |
| `postgres-password` | Neon Postgres linked service |

ADF resolves all three from Key Vault at runtime. Centralizing them here means rotating a credential is a one-place change instead of a hunt through pipeline JSON.

## 3.5 Databricks Workspace & Unity Catalog Foundations

The workspace runs everything off a single all-purpose cluster. Unity Catalog's default catalog, `adb_caresync`, holds the `bronze`, `silver`, and `gold` schemas used throughout the project, plus a `landing` schema that wraps the ADLS landing zone as a volume.

**Storage credential → external location → volume** is the three-object chain that gives Unity Catalog access to ADLS:

1. An **access connector** (Azure resource tied to the workspace) is granted `Storage Blob Data Contributor` on the storage account.
2. It's registered in Unity Catalog as a **storage credential**.
3. An **external location** is created against that credential, pointing at a specific container/path.
4. A **volume** is created against the external location — this is what a notebook actually reads and writes through.

The same chain repeats once for the landing container and once for the catalog's own default storage.

## 3.6 ADF Linked Services

| Linked Service | Type | Used for |
|---|---|---|
| `PostgreSql1` | PostgreSQL | Neon Postgres source (hospitals, doctors, patients) |
| `AzureDataLakeStorage1` | Azure Data Lake Storage Gen2 | CSV source files, landing zone |
| `AzureDatabricks1` | Azure Databricks | Triggering every notebook activity (bronze, silver, gold) |
| `LS_AzureSqlDatabase1` | Azure SQL Database | The `ctrl` metadata/audit schema |
| `AzureKeyVault1` | Azure Key Vault | Backing the credentials for the four linked services above |

See [`adf/linkedService/`](../adf/linkedService/) for the actual definitions.

## 3.7 ADF Global Parameters

| Parameter | Type | Purpose |
|---|---|---|
| `email_receipent` | String | Status email recipient address |
| `env` | String | `DEV` / `PROD` flag, surfaced in the email subject line |
| `logic_apps_url` | String | The Logic App's HTTP trigger endpoint |

Consumed mainly by `PL_SEND_EMAIL` (see [10 — Email Notifications](10-email-notifications.md)).
