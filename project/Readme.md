# STEDI Data Lake (Udacity ND027)

This repo builds a simple lakehouse on AWS for STEDI sensor data.

Layers:
- **Raw (S3)** → JSON uploaded manually.
- **Bronze (S3)** → Parquet + ingestion metadata.
- **Silver (S3)** → typed, deduplicated tables.
- **Gold (S3)** → ML-ready table joining step trainer with the nearest accelerometer reading per user.

## Buckets
- Raw: `s3://stedi-raw-chadbrown32`
- Curated: `s3://stedi-curated-chadbrown32`
- Analytics (Athena results): `s3://stedi-analytics-chadbrown32`

## Glue IAM role
Create role **AWSGlueServiceRole-Stedi** (trusted entity = Glue). Attach:
- `service-role/AWSGlueServiceRole`
- `CloudWatchLogsFullAccess`
- S3 access (either `AmazonS3FullAccess` temporarily, or an inline policy scoped to the three buckets).

## Glue jobs

### A) Raw → Bronze (`stedi-raw-to-bronze`)
- Glue version: 4.0 (or 5.0), Workers: G.1X × 2
- Script: `etl_scripts/raw_to_bronze_s3.py`
- **Job parameters**
  - `--raw` = `s3://stedi-raw-chadbrown32`
  - `--curated` = `s3://stedi-curated-chadbrown32`
- Output: `s3://stedi-curated-chadbrown32/bronze/<dataset>/ingest_date=YYYY-MM-DD/`

### B) Bronze → Silver (`stedi-bronze-to-silver`)
- Script: `etl_scripts/bronze_to_silver_s3.py`
- **Job parameters**
  - `--curated` = `s3://stedi-curated-chadbrown32`
- Output: `s3://stedi-curated-chadbrown32/silver/{customers,accelerometer,step_trainer}/`

### C) Silver → Gold (`stedi-silver-to-gold`)
- Script: `etl_scripts/silver_to_gold_s3.py`
- **Job parameters**
  - `--curated` = `s3://stedi-curated-chadbrown32`
  - *(optional)* `--window_secs` = `120` (tolerance for time match; widen to 300+ if needed)
- Output: `s3://stedi-curated-chadbrown32/gold/step_trainer_ml/`

## Athena
Set **Query result location** to `s3://stedi-analytics-chadbrown32/athena-results/`, then:

```sql
CREATE DATABASE IF NOT EXISTS stedi_db;

CREATE EXTERNAL TABLE IF NOT EXISTS stedi_db.step_trainer_ml (
  serialNumber string,
  sensorReadingTime timestamp,
  distance double,
  email string,
  customerName string,
  user string,
  acc_time timestamp,
  x double, y double, z double
)
STORED AS PARQUET
LOCATION 's3://stedi-curated-chadbrown32/gold/step_trainer_ml/';

SELECT COUNT(*) FROM stedi_db.step_trainer_ml;
SELECT * FROM stedi_db.step_trainer_ml LIMIT 10;
