# Day 3 — Lab 04 evidence notes

**Status: Evidence recorded from the executed transaction lab.**

## Identity

- Lab 04: Delta transactions and revision-aware correction.
- Run date: 2026-12-03, based on the saved cumulative run artifacts.
- Dataset: MASAR_SMALL_V1; manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.
- Runtime: Python 3.12.13, Java 17, PySpark 3.5.8. Exact upstream course-code commit was not captured.

## What ran

The Day 3 notebook ran the Delta transaction lab, including a revision-aware fare correction, replay/stale delivery checks, a conflicting same-revision case and an invalid mixed batch case.

## Evidence and interpretation

See student/results/day05/day01_bronze_7cfg6z1k/reports/day03_transactions.json and student/results/day05/day03_metrics.json. The transaction report confirms the native correction matched the source expectation, business rows stayed at 75, replay and stale delivery preserved values, a same-revision conflict was rejected, a prior Delta version was read, and a mixed valid/invalid batch was rejected atomically. The corrected fare is SAR 23.00 and total fare is SAR 1,880.60.

This demonstrates the behavior on the synthetic project table. It does not represent a live operational fare system.

## Rerun and recovery

Replaying the approved revision did not apply the SAR 5 correction twice. Stale deliveries did not replace the newer value. Day 3 maintenance checks also verified recovery on a working copy and left trusted Silver unchanged.

## Decision and next step

Use trip_id plus source revision to make corrections idempotent, preserve Delta history for audit/recovery, and reject conflicting or invalid batches instead of partially applying them.

## Daily question

The Day 3 correction answer and evidence are in REFLECTION.md.
