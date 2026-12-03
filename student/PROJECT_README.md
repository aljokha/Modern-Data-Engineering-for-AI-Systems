# My Masar Mini-Lakehouse project

**Status: Run evidence and submission documentation completed; not independently graded.**

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

## Business problem

Repeated file deliveries can double-count trips; late arrivals can make earlier reports incomplete; and fare corrections can make reports disagree if stale or repeated revisions are applied. This project preserves receipt history, resolves trips by business key and source revision, validates changes, and publishes traceable products for BI and AI consumers.

## Architecture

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

Spark and Delta implement transformations in the Colab CPU runtime. dbt provides repeatable SQL staging, marts and tests. Kafka carries GPS messages in the local course broker; Spark uses a checkpoint to resume consumption. Great Expectations and native checks prevent a failing candidate from being promoted. Drive holds handoff ZIPs used to continue in a new Colab session; GitHub holds notebooks, notes and exported synthetic run evidence.

For the assumed two-hour daily batch schedule, the cost model compared continuous compute with scheduled compute: 1,460 TU versus 185 TU per 30-day month. This is a hypothetical teaching-unit calculation using four cores and 100 GiB storage, not provider pricing. A direct raw-CSV script would be simpler, but would make replay lineage, correction history, checkpointing and quality gates harder to manage.

## How to run

Open the five cumulative notebooks in order: [Day 1](../day01/STUDENT.ipynb), [Day 2](../day02/STUDENT.ipynb), [Day 3](../day03/STUDENT.ipynb), [Day 4](../day04/STUDENT.ipynb), and [Day 5](../day05/STUDENT.ipynb). Use the documented Colab CPU runtime with Python 3.12 and Java 17. The saved preflight observed Python 3.12.13, Java 17, PySpark 3.5.8, Delta Spark 3.3.3, dbt Core 1.9.8, dbt-spark 1.9.1 and Great Expectations 1.7.0. The notebooks load the course repository main branch; the exact upstream source commit was not captured in the run artifacts.

Keep the daily handoff archives in MyDrive/Masar_Project. Before continuing, restore dayNN_handoff.zip for the preceding day with the notebook's restore_handoff helper if the project workspace is absent. Keep the complete existing workspace when it already contains the previous day's success marker. Run only the current day's section in the cumulative notebook after its preceding state is present, then use the final save cell and upload the executed notebook and student bundle.

## My observed results

| Stage | Observed result | Evidence |
|---|---|---|
| Bronze | 72 trips, 6 drivers and 216 GPS source events. Two identical trip deliveries produced 144 receipts and 72 distinct trip IDs. | student/results/day05/day01_bronze_7cfg6z1k/reports/bronze.json |
| Silver and dbt | 72 base trips; replay remained 72; three late arrivals increased Silver to 75; replay stayed 75. | student/results/day05/day01_metrics.json and student/results/day05/dbt_validation_77vu0ybm/reports/dbt_late_replay_business_rows.json |
| Delta correction | 75 Silver trips; corrected fare SAR 23.00; total fare SAR 1,880.60. Replay/stale deliveries preserved values and invalid/conflicting batches were rejected. | student/results/day05/day03_metrics.json and student/results/day05/day01_bronze_7cfg6z1k/reports/day03_transactions.json |
| Streaming and quality | 219 transport receipts reconciled to 217 unique events. Of 82 quality-candidate rows, 7 were quarantined and 75 approved after revalidation. | student/results/day05/day04_metrics.json; student/results/day05/day01_bronze_7cfg6z1k/reports/day04_stream_latest.json; student/results/day05/day01_bronze_7cfg6z1k/reports/day04_quality_latest.json |
| AI/BI and final release | 75 BI trip facts, three AI zone/hour feature rows, three labels marked UNOBSERVED, 217 GPS events and SAR 1,880.60 fare total. Zone BI totals reconcile: Dammam 25 / SAR 670.40, Jeddah 25 / SAR 625.20, Riyadh 25 / SAR 585.00. Recovery preserved the previous release after injected failure and rebuilt equal content under a new identity. | student/results/day05/day05_metrics.json; student/results/day05/day01_bronze_7cfg6z1k/reports/day05_serving_latest.json; student/results/day05/day01_bronze_7cfg6z1k/reports/day05_recovery.json |

## Five daily reflections

- [Day 1](day01/REFLECTION.md)
- [Day 2](day02/REFLECTION.md)
- [Day 3](day03/REFLECTION.md)
- [Day 4](day04/REFLECTION.md)
- [Day 5](day05/REFLECTION.md)

## Governance and limitations

The dataset is synthetic and used only for this training project. Provenance, quality and lineage checks ran in the notebooks. Proposed raw/quarantine restrictions, consumer-specific access and a production retention/erasure process are design decisions; no production identity or access management was deployed. See [governance notes](GOVERNANCE.md).

The benchmark and cost comparison use a tiny fixture, local Colab compute and hypothetical teaching units. The recovery exercise ran in the same Spark session and is not an independent fresh-environment validation. The AI future labels are unobserved; no future target is fabricated and no model training or accuracy is claimed. The project has not been independently graded.

## Final version

Repository: https://github.com/aljokha/Modern-Data-Engineering-for-AI-Systems

Branch: main.

The completion commit can be identified from the GitHub history entry that includes this write-up.
