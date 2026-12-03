# Architecture decision log

## Decision

Use a layered, batch-first Mini-Lakehouse for the fictional transport workload: preserve source receipts in Bronze, use Spark and Delta for typed and revision-aware Silver data, dbt for repeatable transformations and tests, and Gold/BI/AI products for consumer-specific grains. Use Kafka in the streaming exercise for GPS event delivery, with checkpointed Spark consumption. Prefer scheduled compute for the assumed daily batch pattern.

## Context and alternative

Repeated files, late trips and fare revisions can make direct CSV reports disagree. An alternative would be to query raw CSV files directly and build reports in one script, or to run compute continuously. Direct raw reporting makes replay, provenance, correction and quality behavior harder to govern. Always-on compute costs more under the specific low-hours teaching assumption.

## Reason and evidence

The Bronze report records 144 receipts across two deliveries but 72 distinct trip IDs, with equal source payload hashes. Silver/dbt phase counts are 72, 72, 75 and 75, showing late arrivals and idempotent replay. The Day 3 transaction evidence shows a corrected fare of SAR 23.00 without duplicate application. Day 4 recorded 219 transport receipts and 217 unique event IDs. Day 5 validated separate BI trip and AI zone/hour grains. Evidence is under student/results/day05/ and summarized in PROJECT_README.md.

The illustrative cost model estimates 1,460 TU for always-on compute and 185 TU for scheduled compute at two work hours per day. These are teaching assumptions, not cloud prices. The benchmark used only 72 synthetic rows and is not used to claim a general speed advantage.

## Consequences and change conditions

The layered design adds storage, orchestration and recovery complexity, but keeps lineage, replay behavior, corrections and consumer grains explicit. Scheduled jobs have startup delay; Kafka and checkpoints add operational needs. Synthetic data limits privacy risk in this exercise, while production access controls and retention enforcement remain design decisions. Revisit the design if real volume, latency SLOs, provider pricing, regulatory requirements or operational staffing change.
