# Benchmark evidence

## Measurement contract

The query aggregated fares from the same 72-trip population in CSV and Delta version 0. The benchmark used PySpark 3.5.8 on local Colab CPU/storage, one warm-up and four measured repetitions per format, alternating execution order, with no explicit Spark cache. OS, JVM and metadata caches were not controlled. Timings include query construction/planning, Spark action and collection, but exclude session startup and ingestion. Results were checked against an expected aggregate and the two sources had equal payload hashes. Dataset manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.

## Observed values

student/results/day05/day01_bronze_7cfg6z1k/reports/benchmark.json records four samples per format. CSV median was 0.134958 seconds (min 0.125602, max 0.142372); Delta version 0 median was 1.027657 seconds (min 0.964739, max 1.068652). The equal aggregate was 72 rows, 72 non-null fares and SAR 1,794.60. In this tiny run, CSV was faster; this is an observation, not a general format ranking.

The separate cost model in student/results/day05/day01_bronze_7cfg6z1k/reports/cost_model_result.json assumes 4 cores, 100 GiB, 30 days, 0.50 teaching units per core-hour and two work hours plus 0.25 startup hours daily. It estimates 1,460 TU always-on versus 185 TU scheduled. TU is a hypothetical unit, not currency.

## Limits

A 72-row synthetic scan on local resources cannot establish cloud pricing, production scalability, SLA behavior or guaranteed speed-up. Cache state and platform effects were not controlled. Validate with representative data and provider prices before making a production decision.
