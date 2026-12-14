Kavali Yashwanth Royal
Entry-Level Data Engineer | Python | SQL | PySpark | Apache Spark | AWS | Kafka | dbt

Computer Science graduate focused on Data Engineering, with internship exposure and hands-on projects in batch ELT, streaming data processing, data quality, and analytics engineering. I build reproducible pipelines that turn raw data into trusted, analytics-ready datasets.

Core: Python, SQL, PySpark, Apache Spark, ETL/ELT, dimensional modelling, data validation
AWS: Amazon S3, AWS Glue, Glue Data Catalog, Athena, Redshift, IAM
Streaming & analytics: Kafka, Spark Structured Streaming, dbt, DuckDB, Parquet
Engineering: Terraform, GitHub Actions, Docker, pytest, Git, Linux, Bash
Featured Data Engineering Projects
1. AWS Retail Data Platform — Batch ELT
Repository · Architecture · CI workflow

Built a reproducible batch ELT workflow with raw/bronze, silver and gold layers using Python, PySpark, S3, AWS Glue and SQL.
Modelled analytics-ready facts, dimensions and marts; documented a six-table Gold layer.
Added 12 configurable data-quality gates and 23 pytest tests, with GitHub Actions checks.
Provisioned the AWS infrastructure with Terraform. The local demo uses synthetic sample data; AWS deployment requires an AWS account and may incur charges.
2. Streaming Orders Pipeline
Repository · Architecture · CI workflow

Implemented an order-event processing example with Kafka and Spark Structured Streaming.
Demonstrated event-time windows, watermarking, duplicate handling, validation and a dead-letter queue.
Documented a deterministic local run over 41,236 synthetic events and 20 tests. The local test engine is distinct from the Spark job; the Spark job is not executed in CI.
3. SaaS Revenue Analytics with dbt
Repository · Model reference · CI workflow

Built dbt staging, intermediate and mart models for subscription revenue and retention analytics.
Implemented incremental fact modelling, an SCD Type 2 snapshot and 27 data tests.
Runs locally with DuckDB and generated sample data; it is not a deployed Snowflake/BigQuery warehouse.
4. Healthcare Claims Platform — PHI-safe batch ELT
Repository · Athena queries · CI workflow

Built a claims pipeline that pseudonymises member and provider keys, reduces date of birth to an age band and drops direct identifiers before any row reaches the silver layer.
Modelled an SCD Type 2 member dimension so each claim joins to the plan in force on its service date, with tests enforcing non-overlapping versions and exactly one current row per member.
Implemented 10 data-quality gates and 11 pytest tests. On a 20,600-row synthetic run, 19,224 claims passed and 1,376 were quarantined with a named reason each.
Runs locally in under a second; the AWS Glue path requires an AWS account and is not executed in CI. Hashing and age-banding reduce risk but are not a HIPAA Safe Harbor certification.
5. Finance Ledger Reconciliation
Repository · Athena queries · CI workflow

Matched payments to invoices to the paisa, handling blank references, rounding differences under one rupee, part payments, overpayments, duplicate payment ids, suspected double payments and currency mismatches.
Enforced a control total that fails the run unless allocated plus variance equals total paid, backed by 10 data-quality gates and 11 pytest tests.
Reconciled 8,052 payments against 12,000 invoices in about 9 seconds locally, raising 1,136 exceptions across 7 types with a named reason for each.
Runs locally with synthetic data; the AWS Glue path requires an AWS account and is not executed in CI. Multi-currency payments are flagged rather than converted, since there is no FX table.
Education
M.Tech, Computer Science and Engineering
Sri Sai Institute of Technology and Science, Rayachoty - 2025-2027 - CGPA: 8.51/10

B.Tech, Computer Science and Engineering (AI & ML)
Sri Venkateswara College of Engineering and Technology, Chittoor · 2022–2025 · CGPA: 8.31/10

Links
Portfolio: https://yashu24-coder.github.io/
LinkedIn: https://www.linkedin.com/in/kavali-yashwanth-royal-226378259/
GitHub: https://github.com/Yashu24-coder
Email: yashwanthroyal9133@gmail.com
I am interested in entry-level Data Engineer and Associate Data Engineer opportunities in Bengaluru, Hyderabad and remote roles.
