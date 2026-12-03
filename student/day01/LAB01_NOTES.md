# Day 1 — Lab 01 evidence notes

**Status: Evidence recorded from the executed Day 1 run.**

## Identity

- Lab 01: source inspection and Bronze ingestion.
- Run date: 2026-12-03, based on the saved course run artifacts.
- Dataset: MASAR_SMALL_V1; manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.
- Runtime: Python 3.12.13, Java 17, PySpark 3.5.8.
- The executed notebook loaded the course repository main branch; its exact source commit was not stored in the run export.

## What ran

The Day 1 notebook inspected the fixed trip, driver and GPS feeds, wrote Delta Bronze tables, and replayed the base trip delivery.

## Evidence and interpretation

The saved report is student/results/day05/day01_bronze_7cfg6z1k/reports/bronze.json. It records 72 trips in each of two deliveries, 144 trip receipt rows and 72 unique business trips; the driver and GPS inputs contain 6 and 216 rows. Checks for two deliveries, preserved payload/source hashes, the retained initial snapshot and real Delta files passed.

Bronze rows represent source receipts. Duplicate trip_id values are expected across the two deliveries; they do not represent additional trips. The report proves this small fixture was ingested and replayed; it does not establish production throughput.

## Rerun and recovery

The replay had the same payload digest as the base delivery. The separate receipts and metadata were retained while the business-trip count stayed 72.

## Decision and next step

Keep immutable receipt history in Bronze, then deduplicate by trip_id in the trusted trip layer. The fixture is synthetic and intentionally small.

## Daily question

The Day 1 business-trip answer and evidence are in REFLECTION.md.
