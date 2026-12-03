# Day 4 — Lab 05 evidence notes

**Status: Evidence recorded from the executed streaming lab.**

## Identity

- Lab 05: Kafka-backed GPS event ingestion.
- Run date: 2026-12-03, based on the saved cumulative run artifacts.
- Dataset: MASAR_SMALL_V1; manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.
- Runtime: Python 3.12.13, Java 17, PySpark 3.5.8. Exact upstream course-code commit was not captured.

## What ran

The Day 4 notebook started/reused the local Kafka broker, published the base GPS file and later/replay deliveries, consumed through the same Spark checkpoint and read the event Delta table back.

## Evidence and interpretation

See student/results/day05/day04_metrics.json and student/results/day05/day01_bronze_7cfg6z1k/reports/day04_stream_latest.json. The notebook reports transport receipt counts by phase as 216, 216, 218 and 219, while unique event IDs are 216, 216, 216 and 217. Streaming checks for restart identity, checkpoint reuse/files, offsets, source text, event content, event uniqueness and trip linkage passed.

Receipts describe broker deliveries; event_id identifies the business event. The final 219 receipts therefore represent 217 distinct GPS events, not 219 different events. Late events were retained. This was a small local teaching run, not a production Kafka service.

## Rerun and recovery

The restart reused the same checkpoint and query identity while a new execution ran. Replayed transport messages did not create additional event IDs in the Delta event table.

## Decision and next step

Retain transport metadata for replay diagnosis and deduplicate stored business events by event_id. Continue to the quality gate before publishing validated Silver outputs.

## Daily question

The Day 4 answer is in REFLECTION.md.
