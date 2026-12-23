# Data 2035 · Who approves the next order?

An e-commerce simulation about where automation should stop and a person should decide. Built with HTML, CSS and JavaScript using synthetic data and rule-based recommendations.

**[Launch the interactive demo](https://ruthvikyadavm.github.io/data-2035/)** · [Read the source](index.html) · [Explore my taxi data pipeline](https://github.com/Ruthvikyadavm/gcp-data-pipeline-project)

## Try a one-minute outage drill

Start with **Reset demonstration**. Watch how the dashboard can show 60 units even when customers have already ordered half of them.

| Action | What to check |
| --- | --- |
| Click **Demand surge +30** twice | Inventory falls from 120 to 60. |
| Click **Simulate failure**, then **Demand surge +30** once | The dashboard still shows 60 units. The pipeline shows 30 queued events. |
| Click **Run recovery routine** | Inventory drops to 30. The system proposes 80 units for $3,200 and waits for approval. |
| Click **Approve purchase** | Simulated inventory rises to 110. Look for the approval in the audit trail. |

Try again and reject the purchase. The stock stays at 30 until you reopen and approve the request or reset the demo.

## Key Features

| Feature | Description |
|---|---|
| Real-Time Analytics | Simulated order, revenue and inventory updates |
| Pipeline Automation | Simulated ingestion failure and recovery |
| Human Oversight | Approval-based inventory purchasing |
| Privacy Controls | Optional tracking and consent management |
| Bias Monitoring | Comparison of synthetic group selection rates |
| Ethical Personalization | Consent-aware product recommendations |
| Audit Trail | Session-based activity and decision logging |

## Proposed architecture

```mermaid
flowchart TD
 A[Order events] --> B[Quality and privacy checks] --> C[Lakehouse]
 C --> D[Analysis and risk review] --> E{Human approval needed?}
 E -->|Yes| F[Operator review]
 E -->|No| G[Automated action]
 F --> H[Audit log]
 G --> H
```

The browser demo simulates this design. The storage and AI components are conceptual.

## Academic Achievement

- **University** — Judson University
- **Program** — Doctoral coursework in Computer Science
- **Course** — DCS725 - Data Warehouse Mining
- **Instructor** — Dr. Quiana Bradshaw
- **Semester** — Fall 2026
- **Assignment** — Data Futures Showcase
- **Grade** — 100% (50/50)

## Limitations

This is an educational, browser-based simulation
using synthetic data and rule-based logic.

It does not connect to a production data warehouse,
execute real financial transactions, or use a
trained machine learning model.

The architecture represents a conceptual vision
for future data platforms.

## AI Assistance

ChatGPT assisted with project planning, prototype
code generation, documentation, and presentation
development.

The project priorities were selected by the author,
who also performed browser-based prototype testing.

## Author

Ruthvik Kumar Yadav Maram

Interests: Data Engineering, Data Architecture,
Real-Time Analytics, Data Governance and Responsible AI.

