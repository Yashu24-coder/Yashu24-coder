# Kavali Yashwanth Royal

**Entry-Level Data Engineer | Python | SQL | PySpark | Apache Spark | AWS | Kafka | dbt**

Computer Science graduate focused on Data Engineering, with internship exposure and hands-on projects in batch ELT, streaming data processing, data quality, and analytics engineering. I build reproducible pipelines that turn raw data into trusted, analytics-ready datasets.

- **Core:** Python, SQL, PySpark, Apache Spark, ETL/ELT, dimensional modelling, data validation
- **AWS:** Amazon S3, AWS Glue, Glue Data Catalog, Athena, Redshift, IAM
- **Streaming & analytics:** Kafka, Spark Structured Streaming, dbt, DuckDB, Parquet
- **Engineering:** Terraform, GitHub Actions, Docker, pytest, Git, Linux, Bash

## Featured Data Engineering Projects

### 1. AWS Retail Data Platform — Batch ELT
[Repository](https://github.com/Yashu24-coder/aws-retail-data-platform) · [Architecture](https://github.com/Yashu24-coder/aws-retail-data-platform/blob/main/docs/architecture.md) · [CI workflow](https://github.com/Yashu24-coder/aws-retail-data-platform/actions/workflows/ci.yml)

- Built a reproducible batch ELT workflow with raw/bronze, silver and gold layers using Python, PySpark, S3, AWS Glue and SQL.
- Modelled analytics-ready facts, dimensions and marts; documented a six-table Gold layer.
- Added 12 configurable data-quality gates and 23 pytest tests, with GitHub Actions checks.
- Provisioned the AWS infrastructure with Terraform. The local demo uses synthetic sample data; AWS deployment requires an AWS account and may incur charges.

### 2. Streaming Orders Pipeline
[Repository](https://github.com/Yashu24-coder/streaming-orders-pipeline) · [Architecture](https://github.com/Yashu24-coder/streaming-orders-pipeline/blob/main/docs/architecture.md) · [CI workflow](https://github.com/Yashu24-coder/streaming-orders-pipeline/actions/workflows/ci.yml)

- Implemented an order-event processing example with Kafka and Spark Structured Streaming.
- Demonstrated event-time windows, watermarking, duplicate handling, validation and a dead-letter queue.
- Documented a deterministic local run over 41,236 synthetic events and 20 tests. The local test engine is distinct from the Spark job; the Spark job is not executed in CI.

### 3. SaaS Revenue Analytics with dbt
[Repository](https://github.com/Yashu24-coder/dbt-saas-analytics) · [Model reference](https://github.com/Yashu24-coder/dbt-saas-analytics/blob/main/docs/model_reference.md) · [CI workflow](https://github.com/Yashu24-coder/dbt-saas-analytics/actions/workflows/ci.yml)

- Built dbt staging, intermediate and mart models for subscription revenue and retention analytics.
- Implemented incremental fact modelling, an SCD Type 2 snapshot and 27 data tests.
- Runs locally with DuckDB and generated sample data; it is not a deployed Snowflake/BigQuery warehouse.

## Education

**B.Tech, Computer Science and Engineering (AI & ML)**  
Sri Venkateswara College of Engineering and Technology, Chittoor · 2022–2025 · CGPA: 8.31/10

## Links

- **Portfolio:** https://yashu24-coder.github.io/
- **LinkedIn:** https://www.linkedin.com/in/kavali-yashwanth-royal-226378259/
- **GitHub:** https://github.com/Yashu24-coder
- **Email:** yashwanthroyal9133@gmail.com

I am interested in entry-level Data Engineer and Associate Data Engineer opportunities in Bengaluru, Hyderabad and remote roles.

*Project metrics are from documented local runs and sample/synthetic datasets unless explicitly stated otherwise. Repository READMEs describe setup, limitations, and cloud-account requirements.*
