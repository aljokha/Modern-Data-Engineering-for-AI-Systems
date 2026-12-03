# Masar Mini-Lakehouse

A five-day data engineering project for **Modern Data Engineering for AI Systems (SDA-DSC-214)**. Masar is a fictional transport company; the project uses a fixed synthetic dataset only.

## Project summary

The project preserves repeated source receipts, handles late trips and fare revisions, validates data before promotion, and delivers distinct BI and AI products. The complete assessment evidence, architecture, run instructions and limitations are in the [student project write-up](student/PROJECT_README.md).

## Progress

| Day | Focus | Status |
|---|---|---|
| 1 | Source inspection, Bronze, architecture and benchmark | Run evidence saved |
| 2 | ELT, late arrivals, Silver and dbt | Run evidence saved |
| 3 | Delta corrections, replay, history and recovery | Run evidence saved |
| 4 | Kafka streaming and Great Expectations quality gate | Run evidence saved |
| 5 | Gold, BI/AI serving and release recovery | Run evidence saved |

## Key observed results

- Bronze preserved 144 receipts from two identical deliveries while retaining 72 trip business keys.
- Silver/dbt contained 75 trips after three late arrivals; replay kept the count at 75.
- Streaming recorded 219 message receipts and 217 distinct event IDs.
- Quality validation quarantined 7 of 82 candidate rows and approved a revalidated 75-row candidate.
- Serving produced 75 trip-level BI facts and 3 zone/hour AI feature rows. The three future labels remain UNOBSERVED.

Detailed evidence and limitations: [student/PROJECT_README.md](student/PROJECT_README.md).

## Notebooks and evidence

Five cumulative notebooks are in day01/STUDENT.ipynb through day05/STUDENT.ipynb. Run them in order in the documented Colab environment, restoring the preceding handoff when required. Executed synthetic evidence and reports are under student/results/day05/.

All data is synthetic and used for teaching only. The work has not been independently graded.
