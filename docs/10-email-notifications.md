# 10. Automated Email Notifications

A status email goes out automatically at the end of **every** run — success or failure — so a broken load is visible within minutes instead of surfacing as a stale report days later.

## 10.1 Flow

```mermaid
sequenceDiagram
    participant Master as PL_MASTER
    participant Email as PL_SEND_EMAIL
    participant SQL as Azure SQL (ctrl.audit_log)
    participant Logic as Logic App (HTTP trigger)
    participant Gmail as Send email (V2)

    Master->>Email: ExecutePipeline(adf_run_id) — on Completed, always
    par parallel lookups
        Email->>SQL: SELECT * FROM audit_log WHERE adf_run_id = ...
        Email->>SQL: SELECT COUNT(*) WHERE adf_run_id = ... AND status != 'SUCCESS'
    end
    Email->>Email: Prepare Email Subject<br/>"&lt;env&gt; | SUCCESS/FAILED | CARESYNC MASTER RUN"
    Email->>Email: Assemble JSON body<br/>(subject, header, footer, status_table)
    Email->>Logic: POST logic_apps_url
    Logic->>Logic: Create HTML table from status_table
    Logic->>Logic: Compose — inject border="1"
    Logic->>Gmail: Send email (V2)
```

## 10.2 PL_SEND_EMAIL — [`adf/pipeline/PL_SEND_EMAIL.json`](../adf/pipeline/PL_SEND_EMAIL.json)

**Parameter:** `adf_run_id`.

Two `Lookup` activities run in parallel against `ctrl.audit_log`:

- **`Read All tables status`** — every audit row for this `adf_run_id`, used as the raw `status_table` array.
- **`Check overall failed count`** — count of rows for this run where `status != 'SUCCESS'`.

The subject line is built directly from that count:

```
@{pipeline().globalParameters.env} | @{if(greater(count, 0), 'FAILED', 'SUCCESS')} | CARESYNC MASTER RUN
```

So whoever receives the email knows whether anything needs attention **before they even open it** — the whole point of an alert that fires on every run rather than only on failure.

A small JSON envelope is assembled — `subject`, `email_receipients`, `body_header`, `body_footer`, `status_table` — and POSTed via a `Web` activity to the Logic App's HTTP trigger URL (`logic_apps_url` global parameter).

## 10.3 Logic App — HTML Table Formatting

Turning the raw `status_table` array into a readable email is left entirely to the Logic App, not to ADF:

1. **When an HTTP request is received** — the trigger.
2. **Create HTML table** — turns the JSON array into a bare `<table>` element.
3. **Compose** — runs a `replace()` expression swapping the bare `<table>` tag for one with `border="1"`, so the table renders with visible gridlines in an email client instead of an unstyled block of text.
4. **Send email (V2)** — sends the finished HTML through a connected Gmail account.

## 10.4 Why Split the Work This Way

ADF is good at orchestration and SQL aggregation (the two `Lookup`s, the subject logic) but awkward at building HTML markup inline. The Logic App is the reverse — poor at SQL, but it has first-class HTML table and email connectors. The pipeline hands over a plain JSON envelope; the Logic App owns everything about how that envelope becomes a formatted email. Neither side needs to know the other's implementation details, which is also what makes the Logic App's endpoint reusable if another pipeline ever needs the same alerting pattern.
