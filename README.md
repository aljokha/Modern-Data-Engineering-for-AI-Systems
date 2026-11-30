# Masar Mini-Lakehouse

A cumulative data engineering project built during **Modern Data Engineering for AI Systems (SDA-DSC-214)**, a five-day course delivered through **SDAIA Academy** ([github.com/SDAIAAcademy](https://github.com/SDAIAAcademy)).

Masar is a fictional transport company with synthetic data for trips, drivers and GPS events. Each day adds a new layer to a Mini-Lakehouse, from raw files to AI-ready data products.

## Project idea

Raw data arrives repeated, late and inconsistent. The goal is to answer three business questions reliably:

- **Count:** how many trips happened in each city?
- **Trust:** which fare values are currently approved?
- **Trace:** can every reported number be traced back to a file, a batch and a rule?

## Progress

| Day | Focus | Status |
|-----|-------|--------|
| 1 | Architecture and Bronze layer (Delta tables with source metadata) | Done |
| 2 | ELT and trusted Silver layer with dbt | In progress |
| 3 | Delta corrections, MERGE and time travel | Planned |
| 4 | Streaming with Kafka and data quality gates | Planned |
| 5 | Gold data products for BI and AI, final delivery | Planned |

## Day 1: what was built

- Inspected three fixed raw feeds: 72 trips, 6 drivers, 216 GPS events.
- Chose `trip_id` as the business key for trips.
- Ingested raw data into **Bronze Delta tables** with provenance columns: `_source_file`, `_source_sha256`, `_batch_id`, `_ingested_at`.
- Delivered the trip file twice on purpose, giving **144 trip receipts for 72 unique trips**. Bronze keeps both deliveries so arrivals can be explained, and Silver will apply an explicit deduplication rule.
- Compared always-on and scheduled compute using a hypothetical cost model, and benchmarked CSV against Delta scans.

Written decisions and notes are in [`student/`](student/):
- `DECISIONS.md`: architecture choice and its alternative
- `BENCHMARKS.md`: cost assumptions and scan results
- `day01/`: lab notes and reflection

## Repository structure

```
day01/        Executed Day 1 notebook (STUDENT.ipynb)
day02/dbt/    dbt workspace for Day 2
student/      Decisions, benchmarks, lab notes, reflections
```

## How to run

1. Open `day01/STUDENT.ipynb` in Google Colab.
2. Use a **CPU runtime with Python 3.12** (Runtime > Change runtime type).
3. Set `PROJECT_REPOSITORY` in the first cell to the course repository or your fork of it. The notebook clones it to get the course code and data.
4. Run the cells in order. The setup installs PySpark, Delta Lake and Java 17.
5. Mount Google Drive when asked. Daily handoff archives are saved to `MyDrive/Masar_Project`.

## Tech stack

PySpark, Delta Lake, dbt, Kafka, Great Expectations, Google Colab.

## Credits

- Course: Modern Data Engineering for AI Systems (SDA-DSC-214), SDAIA Academy
- Instructor: Meead Al-Marri
- Course materials: [almiyead-rgb/masar-ai-data-engineering-ksu](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)
- Student: Khalid Aljohar

All data is synthetic and used for teaching only.
