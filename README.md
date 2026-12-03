# Masar Mini-Lakehouse

A five-day, end-to-end data engineering project for **Modern Data Engineering for AI Systems (SDA-DSC-214)**. It turns repeated, late and corrected transport deliveries into traceable, quality-checked data products for BI and AI.

**Project:** Individual learning project · **Dataset:** MASAR_SMALL_V1 (synthetic) · **Runtime:** Google Colab CPU

[![Open the Day 5 notebook in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aljokha/Modern-Data-Engineering-for-AI-Systems/blob/main/day05/STUDENT.ipynb)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![PySpark 3.5.8](https://img.shields.io/badge/PySpark-3.5.8-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake 3.3.3](https://img.shields.io/badge/Delta_Lake-3.3.3-1B6AC9)
![Course project](https://img.shields.io/badge/Course_project-5_days-2EA44F)

## Project overview

Masar is a fictional transport company. Repeated file deliveries can inflate trip counts, late arrivals can make reports incomplete, and fare revisions can make downstream totals disagree. This project preserves receipt history, resolves business records idempotently, validates candidate data before promotion, and serves distinct products for analysts and AI feature consumers.

The submitted notebook and evidence cover the course labs from raw source inspection through a recoverable final release. The full assessment write-up is in [student/PROJECT_README.md](student/PROJECT_README.md).

## Results at a glance

| Stage | Observed result |
|---|---|
| Bronze | 72 trips delivered twice = 144 receipts, with 72 distinct trip IDs; 6 drivers and 216 GPS events |
| Silver and dbt | Late arrivals take Silver from 72 to 75 trips; replay stays at 75 |
| Delta corrections | Corrected fare is SAR 23.00; total approved fare is SAR 1,880.60 |
| Streaming | 219 transport receipts reconcile to 217 distinct event IDs |
| Quality gate | 7 invalid rows quarantined from an 82-row candidate; the revalidated 75-row candidate is approved |
| BI and AI serving | 75 trip-level BI facts; 3 zone/hour AI feature rows; 3 future labels marked UNOBSERVED |
| Recovery | Injected release failure preserves the prior release; rebuilt output has a new identity and equal business content |

### BI totals reconcile

| Zone | Trips | Fare total |
|---|---:|---:|
| Dammam | 25 | SAR 670.40 |
| Jeddah | 25 | SAR 625.20 |
| Riyadh | 25 | SAR 585.00 |
| **Total** | **75** | **SAR 1,880.60** |

The 75 BI rows and 3 AI feature rows have different grains. A BI fact represents one trip; an AI feature represents a zone and prediction-hour window. The three future labels are unobserved, not zero or missing trips.

Run evidence: [Day 5 metrics](student/results/day05/day05_metrics.json) · [serving checks](student/results/day05/day01_bronze_7cfg6z1k/reports/day05_serving_latest.json) · [recovery checks](student/results/day05/day01_bronze_7cfg6z1k/reports/day05_recovery.json).

## Data architecture

```mermaid
flowchart LR
  A[Fixed synthetic trip, driver and GPS files] --> B[Bronze Delta receipts with provenance]
  B --> C[Spark and Delta typed, deduplicated, revision-aware Silver]
  C --> D[dbt staging, tests and marts]
  C --> E[Kafka GPS producer and checkpointed Spark consumer]
  E --> F[Event Delta table keyed by event_id]
  C --> G[Great Expectations candidate gate and quarantine]
  D --> H[Gold aggregates]
  F --> H
  H --> I[BI dimensions and trip facts]
  H --> J[AI zone/hour features and future labels]
  I --> K[CSV release]
  J --> K
  K --> L[GitHub evidence and Drive handoff]
```

| Layer | Role |
|---|---|
| Bronze | Immutable delivery receipts and source lineage |
| Silver | Typed, deduplicated trip and event records with revision-aware updates |
| Gold | Aggregates with explicit reporting grains |
| BI | Trip facts and date, driver and zone dimensions |
| AI | Time-aware zone/hour features and labels, preserving unknown future targets |

Spark and Delta implement the lakehouse transformations. dbt supplies repeatable SQL models and tests. Kafka carries GPS events into checkpointed Spark Structured Streaming. Great Expectations and native checks prevent a failing candidate from being promoted. Drive stores daily handoff ZIPs; GitHub stores notebooks, notes and exported synthetic results.

## Technical workflow

1. Inspect the fixed source schema, row counts and relationships.
2. Preserve repeated deliveries in Bronze with source and batch metadata.
3. Build Silver and dbt outputs with an explicit trip business key.
4. Apply fare corrections by revision and verify replay, stale input and history behavior.
5. Publish GPS messages, restart from the same checkpoint, and reconcile receipts with unique event IDs.
6. Validate candidate data, quarantine invalid rows with reasons, then revalidate a clean replacement.
7. Build Gold, BI and AI products, export a release and exercise failure recovery.

## Run the notebooks

Open the five notebooks in order: [Day 1](day01/STUDENT.ipynb) · [Day 2](day02/STUDENT.ipynb) · [Day 3](day03/STUDENT.ipynb) · [Day 4](day04/STUDENT.ipynb) · [Day 5](day05/STUDENT.ipynb).

- Use the documented Colab CPU runtime with Python 3.12 and Java 17. The saved preflight observed Python 3.12.13, PySpark 3.5.8, Delta Spark 3.3.3, dbt Core 1.9.8, dbt-spark 1.9.1 and Great Expectations 1.7.0.
- Continue each day from the preceding handoff. The cumulative notebook includes earlier-day material; run only the current day's section once the previous state is present.
- Keep handoff archives in MyDrive/Masar_Project. If the local workspace is absent, restore the previous day's handoff with the notebook helper before continuing.
- Run the final save cell after the lab. Use the notebook's Colab/GitHub save flow for the executed notebook and upload the generated GitHub bundle for student notes and evidence.

## Repository contents

```text
Modern-Data-Engineering-for-AI-Systems/
├── day01/ ... day05/     Executed student notebooks
├── day02/dbt/            dbt project, models and tests
└── student/
    ├── dayNN/            Lab notes and daily reflections
    ├── results/          Exported reports and run metrics
    ├── BENCHMARKS.md     Local scan measurements and limits
    ├── DECISIONS.md      Architecture and cost decision
    ├── GOVERNANCE.md     Lineage, access and retention notes
    └── PROJECT_README.md Assessment evidence and full project report
```

## Assessment and evidence

- [Full project write-up](student/PROJECT_README.md)
- [Daily reflections](student/day01/REFLECTION.md) · [Day 2](student/day02/REFLECTION.md) · [Day 3](student/day03/REFLECTION.md) · [Day 4](student/day04/REFLECTION.md) · [Day 5](student/day05/REFLECTION.md)
- [Benchmark evidence](student/BENCHMARKS.md) · [Architecture decisions](student/DECISIONS.md) · [Governance notes](student/GOVERNANCE.md)
- [Course assessment rubric](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu/blob/main/assessment/RUBRIC.md)

## Cost and limitations

For the assumed two-hour daily batch schedule, the teaching cost model estimates 1,460 hypothetical TU/month for always-on compute and 185 TU/month for scheduled compute. TU is not currency or a cloud quote. The benchmark uses only 72 synthetic rows on local CPU/storage; it cannot establish cloud cost, production scale or a guaranteed speed-up.

The recovery exercise ran in the same Spark session, not an independent fresh environment. The future AI labels remain UNOBSERVED; this project does not claim future demand, model training or model accuracy. Production access controls and retention/erasure policies are documented as design recommendations, not deployed controls.

## Credits

Developed for **Modern Data Engineering for AI Systems (SDA-DSC-214)** using course materials by **Meaad Al-Marri** and [SDAIA Academy](https://github.com/SDAIAAcademy). Course source: [Masar AI Data Engineering](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu). All project data is synthetic and used for teaching only.
