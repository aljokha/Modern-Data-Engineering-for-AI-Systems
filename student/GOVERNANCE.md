# Governance evidence

## Dataset and ownership

The project uses the fixed synthetic MASAR_SMALL_V1 teaching dataset from the course repository. It represents fictional trips, drivers and GPS events and is for course exercises only. The course materials maintain the source fixture; for this student copy, the repository owner is responsible for the submitted derived artifacts. No real personal contact details or live customer data were used. The observed dataset manifest SHA-256 is 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.

## Lineage and intended access

Inputs flow from the course files into Bronze Delta receipt tables, with source file, source hash, batch and ingestion metadata. Spark/Delta transformations and dbt models produce deduplicated and corrected Silver trip/event data. Great Expectations validates a candidate and stores invalid rows with reasons in quarantine. Gold aggregates and BI dimensions/facts serve reporting. AI feature and label tables are separate outputs keyed by zone and prediction hour.

In a production design, raw receipts and quarantine would be restricted to data engineers and authorized reviewers; BI consumers would receive only approved business facts and aggregates; model developers would receive only approved, time-available feature data. These are access recommendations, not deployed access controls in the Colab exercise. The submitted fixture and results are synthetic; verify the repository's visibility and sharing settings before placing any non-synthetic data there.

## Quality, retention and deletion

Executed controls include source/payload hashes, key and relationship checks, revision/replay protections, streaming event identity checks, Great Expectations validation, quarantine and revalidation, and a non-destructive vacuum dry run. Evidence: student/results/day05/day01_bronze_7cfg6z1k/reports/bronze.json, day03_transactions.json, day04_quality_latest.json, and day04_stream_latest.json.

The teaching exercise retains handoff archives in the user's Drive and run evidence in the repository. No production retention period or automated erasure workflow was implemented. Because this fixture is synthetic, no real-person erasure was required. For real data, deletion would require source-to-derived lineage, removal or correction in governed layers and backups, review of Delta history/retention constraints, and an approved retention policy before destructive cleanup. This section records design considerations, not a compliance certificate or legal advice.
