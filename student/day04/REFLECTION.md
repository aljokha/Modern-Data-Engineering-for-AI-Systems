# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## Answer completed during review

No earlier answer was saved in the repository before review.

Reject the whole 82-row candidate, quarantine the seven invalid rows with their reasons, then create and validate a new 75-row candidate. Approve that new candidate only after its quality checks pass.

## Evidence from my run

Repository evidence: student/results/day05/day04_metrics.json records 82 candidate rows, 7 quarantined rows, and 75 approved rows. student/results/day05/day01_bronze_7cfg6z1k/reports/day04_quality_latest.json shows the mixed 82-row GX check failed and the rechecked 75-row check succeeded.

## What I corrected after discussion

No correction was needed; the first answer matches the observed run evidence.
