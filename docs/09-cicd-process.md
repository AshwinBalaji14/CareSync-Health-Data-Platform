# 9. CI/CD Process

Both ADF and Databricks changes go through the same shape of workflow: feature branch → pull request → merge → publish/pull into the copy that actually runs.

## 9.1 Azure Data Factory

```mermaid
flowchart LR
    A["Create feature branch off main"] --> B["Edit in ADF Studio<br/>(saves to feature branch)"]
    B --> C["Open PR into main on GitHub"]
    C --> D["Review + Merge"]
    D --> E["Switch ADF Studio to main"]
    E --> F["Click Publish"]
    F --> G["adf_publish branch<br/>(compiled ARM templates, auto-managed)"]
```

Publish is only ever available from `main`, never from a feature branch — that's the mechanism that forces every change through review before it can run. `adf_publish` is managed entirely by ADF itself; nobody edits it directly.

## 9.2 Databricks

The workflow mirrors ADF's, with one extra step because of how Databricks Git folders work:

```mermaid
flowchart LR
    A["Clone caresync-adb-repo<br/>into own user folder"] --> B["Create feature branch"]
    B --> C["Edit notebooks, commit, push"]
    C --> D["Open PR on GitHub"]
    D --> E["Review + Merge"]
    E --> F["Shared Git folder under Workspace<br/>pulls main"]
    F --> G["PL_SOURCE_TO_SILVER_INNER /<br/>PL_SILVER_TO_GOLD now call the merged code"]
```

**Same repository, two checkouts**: one in a developer's own user folder for individual development, and one in the shared `Workspace` Git folder that production pipelines actually point at (`/Workspace/Repos/caresync-adb-repo/...` — see the `notebookPath` expressions in [`adf/pipeline/PL_SOURCE_TO_SILVER_INNER.json`](../adf/pipeline/PL_SOURCE_TO_SILVER_INNER.json)). A merge to `main` on GitHub doesn't automatically update what the pipelines run — someone still has to pull `main` into the shared folder, which is the deliberate gate between "merged" and "live."

## 9.3 Why Two Checkouts Instead of One

Databricks Git folders are tied to whichever branch is checked out in that folder at that path. If pipelines pointed directly at a developer's personal feature-branch folder, every commit — reviewed or not — would be live immediately. Keeping a separate, shared folder pinned to `main` means "live" only ever means "merged and explicitly pulled," matching exactly how ADF's publish-from-`main`-only rule works.
