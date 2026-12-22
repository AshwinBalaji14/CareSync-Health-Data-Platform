# 12. Interview Prep — Q&A

A cheat sheet of the questions this project is most likely to draw, with answers tied to the actual implementation. Practice saying these out loud, not just reading them.

## Design & Architecture

**Q: Walk me through the architecture in two minutes.**
> Two sources — Postgres for internal hospital records, ADLS CSV for partner lab results and insurance data — feed one metadata-driven ADF pipeline. It lands everything in a common landing zone, then Databricks processes it through bronze (raw), silver (clean, current-state), and gold (curated reporting) using the same two notebooks for every table. A SQL control table drives which tables run and how; every run is fully audited and triggers a status email regardless of outcome. Governance is credential-less via Unity Catalog and managed identity. Three gold tables feed a dashboard and a natural-language Genie Agent.

**Q: Why metadata-driven instead of one pipeline per table?**
> Per-table pipelines don't scale — onboarding the 50th table means writing and deploying the 50th pipeline, and any shared logic (audit logging, watermarking) has to be kept in sync by hand across all of them. With `ctrl.table_config`, onboarding is one `INSERT`, and a bug fix in the audit-logging pattern is one pipeline change, not fifty.

**Q: What's the tradeoff? When would you *not* do this?**
> It adds indirection — you can't just open one pipeline and see exactly what it does for a specific table; you have to cross-reference the config row. It also assumes the *shape* of processing is genuinely the same across tables (full/append/merge, bronze/silver/gold). If tables needed meaningfully different transformation logic per table (not just different load types), a generic framework like this would fight you instead of helping.

**Q: Why three load types (FULL/APPEND/MERGE) instead of just always using MERGE?**
> MERGE has a cost — it requires merge keys, a target-exists check, and a full join per run. `hospitals` and `doctors` are small, slow-changing reference tables with no natural need for incremental tracking, so a full overwrite is simpler and just as correct. `lab_results` is genuinely append-only — rows are never revised — so an upsert would be unnecessary overhead. MERGE is reserved for `patients`, the one table that's actually mutated over time.

## Ingestion & Watermarking

**Q: How does incremental loading actually work end-to-end?**
> `ctrl.watermark` stores the last processed value per table. Before copying, the inner pipeline reads that value via a `Lookup`, then builds the source query (or, for CSV, the file-modified-time filter) using it. After a successful Bronze-to-Silver run, the watermark is advanced to `SYSUTCDATETIME()`. Both watermarked tables start seeded at `1900-01-01` so the first run always pulls full history.

**Q: What happens if a run fails halfway through — does the watermark get corrupted?**
> No — the watermark update is the *last* step in the inner pipeline, gated behind the Bronze-to-Silver notebook succeeding. If anything upstream fails, the pipeline fails before reaching that step, so the watermark stays at its last successfully-processed value and the next run will safely re-pull the same window.

**Q: Why Parquet for Postgres but raw CSV for the partner files?**
> The Postgres copy activity is a query-driven `Copy`, so ADF writes its own sink format — Parquet is the natural columnar choice there. The CSV feed is a binary copy of a file ADF didn't create and doesn't need to transform at the landing stage, so preserving the original format avoids an unnecessary conversion step; bronze's reader handles both formats based on `source_file_format`.

## Transformation

**Q: Why does Bronze_to_Silver filter on `landing_timestamp` instead of reading all of bronze?**
> Bronze is append-only and keeps every historical load. If silver read the whole bronze table every run, a FULL table would just reprocess identical history repeatedly, and an APPEND table would re-append already-processed rows. Filtering to the current run's `landing_timestamp` makes each run process exactly the batch that just landed — nothing more.

**Q: Walk me through the generated MERGE statement.**
> It's built from the dataframe's own columns at runtime, not hardcoded: the merge condition joins on `merge_keys`, the update clause sets every column *except* `insert_timestamp` (so a patient's original insert time survives repeated updates), and unmatched rows get inserted fresh with every column. If the silver table doesn't exist yet, the first run just overwrites — the merge logic only kicks in once there's something to merge against.

**Q: Why does `records_written` come from `dbutils.notebook.exit()` instead of ADF just counting rows itself?**
> ADF doesn't have visibility into what Spark actually wrote — it only sees whether the Databricks activity succeeded or failed. The notebook is the only thing that knows the true post-write row count, so it returns that count as its exit value, and ADF reads it back via `activity('...').output.runOutput` to store in the audit log.

## Orchestration & Failure Handling

**Q: If one table's ingestion fails, does the whole run stop?**
> No — `ForEach` runs tables in parallel and independently, so one table failing doesn't block the others in the same batch. But the failure *does* propagate: the inner pipeline's failure triggers an `Update Failed Status` script and then an explicit `Fail` activity, so the outer `PL_SOURCE_TO_SILVER_MAIN` pipeline itself reports failure — not just a quiet row in the audit log.

**Q: Why does `PL_MASTER` wait for "Completed" instead of "Succeeded" before running Silver-to-Gold?**
> Because gold should always rebuild from whatever is currently valid in silver, even if one source partially failed. If gold only ran after a full, unconditional success, a single failed table anywhere upstream would mean the reporting layer never refreshes at all — which is worse than serving slightly stale-but-partial data while the failure gets investigated. The email step uses the same "on Completed" logic so a notification always fires, success or failure.

**Q: What's the purpose of the shared `adf_run_id`?**
> It's `@pipeline().RunId`, passed down through every `ExecutePipeline` call from `PL_MASTER`. Every `audit_log` row from one end-to-end run — across every stage, every table — carries that same id, which is what lets `PL_SEND_EMAIL` summarize an entire run's outcome with a single `WHERE adf_run_id = ...` query instead of stitching together separate pipeline run histories.

## Governance & Security

**Q: How is access to storage secured — any account keys?**
> None. ADF's managed identity and the Databricks access connector both get `Storage Blob Data Contributor` directly on the ADLS account. Unity Catalog chains that into a storage credential → external location → volume, so a notebook reads/writes through a catalog path, never a storage account key or SAS token. The only real passwords in the whole system (Postgres, the metadata SQL database) live in Key Vault and are resolved at runtime.

**Q: Why Unity Catalog instead of just mounting ADLS paths directly?**
> Direct mounts tie credentials to whoever configured the mount and don't give fine-grained, auditable access control. Unity Catalog's volume abstraction centralizes that — one storage credential object can back multiple external locations/volumes, access can be revoked or rotated in one place, and every table lives under a governed catalog.schema.table namespace instead of a bare file path.

## CI/CD

**Q: How do changes actually reach production in this setup?**
> Both ADF and Databricks follow the same shape: feature branch → PR into `main` → review → merge. For ADF, `Publish` is only ever available from `main`, which compiles and deploys ARM templates to the auto-managed `adf_publish` branch. For Databricks, it's one step longer — because Git folders are branch-pinned by path, the *shared* Git folder (which production pipelines actually point at) has to explicitly pull `main` after a merge; a developer's personal feature-branch folder is never what pipelines call.

**Q: What would you change about this project if you had more time?**
> A few honest answers, depending on what's true for you:
> - Add integration tests for the generated MERGE SQL (e.g. assert no duplicate rows after two consecutive incremental runs).
> - Parameterize the cluster so dev/test/prod don't share one all-purpose cluster.
> - Add schema drift detection at bronze (a new CSV column currently just flows through silently).
> - Move the Logic App's HTTP endpoint and other secrets fully behind Key Vault references instead of an ADF global parameter.

## If Asked Directly About How You Built It

Be straightforward: you built this hands-on, end to end — provisioned every Azure/Databricks resource, wrote the control-table framework, the pipelines, and the notebooks yourself, following a structured architecture pattern while learning the Azure data engineering stack. That's a legitimate and common way to build a strong portfolio project. What matters in the interview is that you can explain *why* each piece exists, what breaks if you remove it, and what you'd do differently — which this document is built to make sure you can do cold.
