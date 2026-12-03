# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## Answer completed during review

No earlier answer was saved in the repository before review.

No. The tables have different grains. Each row in bi.fact_trips represents one trip, so its 75 rows represent 75 trips. Each row in ai.zone_hourly_features represents a zone and prediction-hour feature window, so three feature rows summarize three zone/hour keys; they are not trip rows. The three future labels are UNOBSERVED, not missing trips.

## Evidence from my run

student/results/day05/day05_metrics.json records trip_count = 75, ai.zone_hourly_features = 3, ai.zone_hourly_labels = 3, and unobserved_labels = 3. Cell 75 of day05/STUDENT.ipynb ran run_serving_lab; all serving contract checks passed.

## What I corrected after discussion

No correction was needed. The row counts describe different table grains.
