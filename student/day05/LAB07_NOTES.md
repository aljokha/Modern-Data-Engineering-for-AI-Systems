# Day 5 — Lab 07 evidence notes

**Status: COMPLETED from the saved Day 5 run.**

## Identity

- Lab: 07 — Gold release recovery.
- Run date: 2026-12-03.
- Course dataset: MASAR_SMALL_V1; manifest SHA-256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.
- Runtime recorded in the notebook preflight: Python 3.12.13 and Java 17. The Day 5 Spark lab ran in Colab.

## What ran

Cell 73 of day05/STUDENT.ipynb ran run_recovery_exercise(spark, SOURCE, WORK) and validated the lab07_gold_recovery stage.

## Evidence and interpretation

The observed checks in cell 73 were all true: injected_failure_observed, previous_release_preserved, rebuild_has_new_identity, and content_equal. The corresponding saved report is student/results/day05/day01_bronze_7cfg6z1k/reports/day05_recovery.json.

This shows the failed release attempt did not replace the prior good release, and a rebuilt release received a new identity while keeping equivalent business content. It does not claim a production deployment or a live external consumer was tested.

## Rerun and recovery

The exercise performed the injected failure and recovery scenario. The checks confirm preservation and content equality; release identities are expected to differ after rebuilding.

## Decision and next step

Keep the last validated release available until a replacement passes validation. Continue with the Day 5 serving tables and retain the recovery report with the project evidence.

## Daily question

The Day 5 row-grain answer is recorded in REFLECTION.md.
