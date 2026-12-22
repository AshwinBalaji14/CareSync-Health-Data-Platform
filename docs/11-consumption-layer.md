# 11. Consumption Layer

Everything upstream exists to feed three gold tables — `patient_360`, `hospital_daily_summary`, `lab_test_trends` — which are then surfaced three different ways.

```mermaid
flowchart LR
    GD1[(gold.patient_360)]
    GD2[(gold.hospital_daily_summary)]
    GD3[(gold.lab_test_trends)]

    DASH["AI/BI Dashboard<br/>Executive Overview · Patient Demographics ·<br/>Hospital Performance · Lab Trends"]
    GENIE["Genie Agent<br/>(scoped to the 3 gold tables)"]
    ONE["Genie ONE<br/>(workspace-wide NL interface)"]

    GD1 --> DASH
    GD2 --> DASH
    GD3 --> DASH
    GD1 --> GENIE
    GD2 --> GENIE
    GD3 --> GENIE
    GENIE --> ONE
```

## 11.1 AI/BI Dashboard

A multi-tab dashboard built directly against the three gold tables:

- **Executive Overview** — patient/hospital/provider counts, average patient age, total/abnormal/critical test counts, a key-findings callout, top-states-by-patient-count and test-volume-by-test-type charts.
- **Patient Demographics and Coverage**
- **Hospital Performance**
- **Lab Trends and Quality Signals**

No additional modeling happens at the dashboard layer — every number traces back to one of the three gold tables, which is the entire point of curating them in the first place.

## 11.2 Genie Agent

A Genie Agent scoped specifically to `patient_360`, `hospital_daily_summary`, and `lab_test_trends`. A question typed in plain English — *"which state has the highest number of patients?"* — is turned into SQL, run against the gold layer, and answered with both text and a chart, with no query written by hand.

## 11.3 Genie ONE

A workspace-wide natural-language interface for business users who shouldn't need to know which dashboard or which Genie Agent has the answer. It uses Databricks' Genie ontology to work out where the relevant data lives across the workspace — including handing a question off to the scoped Genie Agent above when that's the best match — and answers directly.

## 11.4 Why Three Interfaces Instead of One

Each serves a different kind of user:

| Interface | Best for |
|---|---|
| Dashboard | Recurring, known questions (leadership check-ins, standing reports) |
| Genie Agent | Ad-hoc analytical questions, scoped to a known domain (test trends, hospital performance) |
| Genie ONE | A business user who doesn't know which tool — or which table — has the answer at all |

All three sit entirely on top of gold; none of them bypass the medallion pipeline to query bronze or silver directly, which keeps "what the business sees" consistent with "what the pipeline actually validated and curated."
