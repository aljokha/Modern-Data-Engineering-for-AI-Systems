# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## Answer added during review

Reject the whole 82-row candidate, quarantine the seven invalid rows with their reasons, then create and validate a new 75-row candidate. Approve that new candidate only after its quality checks pass.

## Evidence from repository run

Repository evidence: student/results/day04/day04_metrics.json records 82 candidate rows, 7 quarantined rows, and 75 approved rows. student/results/day04/day01_bronze_g8tnjx4w/reports/day04_quality_latest.json shows the mixed 82-row GX check failed and the rechecked 75-row check succeeded.

## What I corrected after discussion

No earlier answer was recorded, so there is no first answer to correct.
