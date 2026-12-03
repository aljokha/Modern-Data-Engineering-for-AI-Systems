# Day 4 — Lab 06 evidence notes

**Status: Evidence recorded from the executed quality-gate lab.**

## Identity

- Lab 06: Great Expectations quality gate and quarantine.
- Run date: 2026-12-03, based on the saved cumulative run artifacts.
- Dataset: MASAR_SMALL_V1; manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.
- Runtime: Python 3.12.13, Java 17. Exact upstream course-code commit was not captured.

## What ran

The Day 4 notebook validated the trusted Silver set, tested a deliberately mixed candidate, quarantined invalid records, then validated a clean replacement candidate.

## Evidence and interpretation

See student/results/day05/day04_metrics.json and student/results/day05/day01_bronze_7cfg6z1k/reports/day04_quality_latest.json. The metrics report 82 candidate rows, 7 quarantined rows and 75 approved rows. The mixed 82-row quality check failed; the rechecked 75-row and trusted checks passed. Data Docs were produced for the cases, and the failed candidate was not promoted.

Rows in quarantine retain reason codes and context for review. This exercise proves the validation/quarantine behavior for the fixture, not an organization-wide quality policy.

## Rerun and recovery

The failed candidate remained separate from approved Silver. A new clean 75-row candidate was validated before approval; the trusted source Silver table remained unchanged.

## Decision and next step

Do not silently drop invalid records or promote a mixed candidate. Keep reasons in quarantine, correct/rebuild the candidate, and require a passing gate before publishing.

## Daily question

The Day 4 answer and evidence are in REFLECTION.md.
