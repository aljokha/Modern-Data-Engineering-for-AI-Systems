# Day 5 — Lab 08 evidence notes

**Status: COMPLETED from the saved Day 5 run.**

## Identity

- Lab: 08 — AI and BI serving.
- Run date: 2026-12-03.
- Course dataset: MASAR_SMALL_V1; manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.
- Runtime recorded in the notebook preflight: Python 3.12.13 and Java 17. The Day 5 Spark lab ran in Colab.

## What ran

Cell 75 of day05/STUDENT.ipynb ran run_serving_lab(spark, SOURCE, WORK) and validated the lab08_serving stage.

## Evidence and interpretation

student/results/day05/day05_metrics.json records 75 rows in bi.fact_trips, three rows in ai.zone_hourly_features, three rows in ai.zone_hourly_labels, 217 GPS events, SAR 1,880.60 total fare, and three unobserved labels. Cell 75 reports all schema, key, foreign-key, aggregate reconciliation, feature availability and label-alignment checks as true. The saved detailed report is student/results/day05/day01_bronze_7cfg6z1k/reports/day05_serving_latest.json.

The BI fact grain is one trip. The AI feature grain is one zone/prediction-hour feature window. Thus the different row counts do not indicate lost trips. The future target values remain UNOBSERVED; no future demand or model accuracy is claimed.

## Rerun and recovery

The notebook also ran Lab 07's recovery exercise (cell 73), which confirmed a rebuilt release had a new identity with equal business content. This note does not claim a separate second serving run or compare run timestamps.

## Decision and next step

Keep BI trip facts and AI zone/hour features as separate products with their documented grains. Do not treat unobserved future labels as zero or train/evaluate a model against them. Link these reports and the daily reflection from the final project README.

## Daily question

The Day 5 row-grain answer is recorded in REFLECTION.md.
