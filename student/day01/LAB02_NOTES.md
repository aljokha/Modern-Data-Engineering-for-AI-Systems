# Day 1 — Lab 02 evidence notes

**Status: Observed benchmark and cost assumptions recorded.**

## Measurement contract

The local Spark benchmark scanned the same 72-row trip population from CSV and Delta version 0, ran one warm-up and four measured repetitions per format, alternated the execution order, and compared results with an aggregate oracle. No explicit Spark cache was used; OS, JVM and metadata caches were not controlled. The timing includes planning and Spark actions but excludes session startup and ingestion. Runtime: PySpark 3.5.8 on the Colab CPU environment. Dataset manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.

## Observed values

student/results/day05/day01_bronze_7cfg6z1k/reports/benchmark.json records matching 72-row populations and equal result/payload hashes. Median local read time was 0.135 seconds for CSV and 1.028 seconds for Delta in this run. The observed ordering does not establish a guaranteed format speed ranking.

The separate teaching cost model assumed four cores, 100 GiB storage, 30 days, 0.50 hypothetical teaching units per core-hour, and two work hours per day plus 0.25 startup hours. It estimated 1,460 TU monthly for always-on and 185 TU for scheduled compute. These are assumptions and arithmetic, not provider prices or a bill. See student/results/day05/day01_bronze_7cfg6z1k/reports/cost_model_result.json.

## Limits

The fixture has only 72 trips and the benchmark used local CPU/storage. It cannot establish cloud cost, production scale, a speed-up guarantee, or a representative workload result.

## Decision and next step

For the assumed two-hour daily batch workload, scheduled compute is cheaper in the illustrative model. Revisit the choice if a latency SLA, workload duration, startup overhead, or real cloud pricing changes.

## Daily question

The Day 1 answer is in REFLECTION.md.
