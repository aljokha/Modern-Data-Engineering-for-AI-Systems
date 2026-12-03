# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

There are 72 business trips. The 144 Bronze rows are two deliveries of the same 72 trips. I would retain both receipts, including their source and arrival metadata, so the pipeline can trace what arrived and when, detect replays, and apply an explicit trip_id deduplication rule in Silver.

## Evidence from my run

Repository evidence: student/results/day04/day01_bronze_g8tnjx4w/reports/bronze.json records counts.trips = 144 and business_trip_count = 72; its checks confirm two deliveries and preserved payload/source hashes.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
