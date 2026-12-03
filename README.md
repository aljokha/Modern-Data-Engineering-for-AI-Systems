# Masar Mini-Lakehouse

An end-to-end data engineering project that turns repeated, late and corrected transport deliveries into traceable, quality-checked products for BI and AI.

**Developer:** Khalid Aljohar · **Project type:** Individual course project · **Dataset:** MASAR_SMALL_V1 (synthetic)

[![Open the Day 5 notebook in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aljokha/Modern-Data-Engineering-for-AI-Systems/blob/main/day05/STUDENT.ipynb)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![PySpark 3.5.8](https://img.shields.io/badge/PySpark-3.5.8-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake 3.3.3](https://img.shields.io/badge/Delta_Lake-3.3.3-1B6AC9)
![Course project](https://img.shields.io/badge/Course_project-5_days-2EA44F)

**Explore:** [Full project report](student/PROJECT_README.md) · [Run metrics](student/results/day05/day05_metrics.json) · [Daily reflections](student/)

## Project preview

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
  I --> K[CSV release and recovery exercise]
  J --> K
  K --> L[GitHub evidence and Drive handoff]
```

*End-to-end path from the fixed teaching dataset to recoverable BI and AI releases.*

## Project overview

Masar is a fictional transport company. Repeated file deliveries can inflate trip counts, late arrivals can make reports incomplete, and fare revisions can make downstream totals disagree. The project preserves receipt history, resolves business records idempotently, validates candidate data before promotion, and serves distinct products for analysts and AI feature consumers.

## Key results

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

The BI fact grain is one trip. An AI feature row represents a zone and prediction-hour window. The three AI rows do not indicate missing trips, and the three future labels remain unobserved.

**Evidence:** [Day 5 metrics](student/results/day05/day05_metrics.json) · [serving checks](student/results/day05/day01_bronze_7cfg6z1k/reports/day05_serving_latest.json) · [recovery checks](student/results/day05/day01_bronze_7cfg6z1k/reports/day05_recovery.json).

## Technical workflow

1. Inspect the fixed source schema, row counts and relationships.
2. Preserve repeated deliveries in Bronze with source and batch metadata.
3. Build Silver and dbt outputs with an explicit trip business key.
4. Apply fare corrections by revision and verify replay, stale input and history behavior.
5. Publish GPS messages, restart from the same checkpoint, and reconcile receipts with unique event IDs.
6. Validate candidate data, quarantine invalid rows with reasons, then revalidate a clean replacement.
7. Build Gold, BI and AI products, export a release and exercise failure recovery.

## Repository structure

```text
Modern-Data-Engineering-for-AI-Systems/
├── day01/ ... day05/     Student notebooks
├── day02/dbt/            dbt project, models and tests
└── student/
    ├── dayNN/            Lab notes and daily reflections
    ├── results/          Exported reports and run metrics
    ├── BENCHMARKS.md     Local scan measurements and limits
    ├── DECISIONS.md      Architecture and cost decision
    ├── GOVERNANCE.md     Lineage, access and retention notes
    └── PROJECT_README.md Assessment evidence and full report
```

## Quick start

1. Open [Day 1 in Colab](https://colab.research.google.com/github/aljokha/Modern-Data-Engineering-for-AI-Systems/blob/main/day01/STUDENT.ipynb) and work through the five notebooks in order: [Day 1](day01/STUDENT.ipynb) · [Day 2](day02/STUDENT.ipynb) · [Day 3](day03/STUDENT.ipynb) · [Day 4](day04/STUDENT.ipynb) · [Day 5](day05/STUDENT.ipynb).
2. Select a Colab CPU runtime with Python 3.12 and Java 17. Run notebook cells in order for the current day.
3. Continue from the previous day's handoff. The cumulative notebook includes earlier sections; run only the current day's section once its required state is present. If the project workspace is missing, restore the previous handoff ZIP from MyDrive/Masar_Project.
4. Run the final save cell. Save the executed notebook to GitHub and upload the generated GitHub bundle for student notes and evidence.

To browse or clone the repository locally:

```bash
git clone https://github.com/aljokha/Modern-Data-Engineering-for-AI-Systems.git
cd Modern-Data-Engineering-for-AI-Systems
```

The course notebook setup fetches the course source code and fixed dataset separately. The exact upstream source commit was not recorded in the saved run.

## Data and technology

| Component | Used in this project |
|---|---|
| Dataset | MASAR_SMALL_V1 synthetic fixture: 72 base trips, 6 drivers, 216 base GPS events |
| Runtime | Colab CPU; Python 3.12.13; Java 17 |
| Lakehouse | PySpark 3.5.8 and Delta Spark 3.3.3 |
| Transformations | dbt Core 1.9.8 and dbt-spark 1.9.1 |
| Streaming | Kafka producer/consumer with checkpointed Spark Structured Streaming |
| Quality | Great Expectations 1.7.0 plus native schema, key and reconciliation checks |
| Dataset manifest | SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3 |

## Assessment evidence

- [Full project write-up](student/PROJECT_README.md)
- Daily reflections: [Day 1](student/day01/REFLECTION.md) · [Day 2](student/day02/REFLECTION.md) · [Day 3](student/day03/REFLECTION.md) · [Day 4](student/day04/REFLECTION.md) · [Day 5](student/day05/REFLECTION.md)
- [Benchmark evidence](student/BENCHMARKS.md) · [Architecture decisions](student/DECISIONS.md) · [Governance notes](student/GOVERNANCE.md)
- [Course assessment rubric](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu/blob/main/assessment/RUBRIC.md)

## Interpretation and limitations

The benchmark uses only 72 synthetic rows on local CPU/storage. It cannot establish cloud cost, production scale or guaranteed speed-up. The cost comparison uses hypothetical teaching units, not a provider quote.

The recovery exercise ran in the same Spark session, not an independent fresh environment. Future AI labels remain UNOBSERVED; the project does not claim future demand, model training or model accuracy. Production access controls and retention/erasure policies are documented as design recommendations, not deployed controls. The project has not been independently graded.

## Training-program attribution

Developed for **Modern Data Engineering for AI Systems (SDA-DSC-214)** using course materials by **Meaad Al-Marri** and [SDAIA Academy](https://github.com/SDAIAAcademy). Course source: [Masar AI Data Engineering](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu). All project data is synthetic and used for teaching only.
