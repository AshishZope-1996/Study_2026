

<div align="center">

# 25 Real-World Data Engineering Scenarios

### Complete Interview Preparation Guide | Beginner to Advanced

![Status](https://img.shields.io/badge/Status-Active-16A34A?style=for-the-badge&logo=github&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-2563EB?style=for-the-badge&logo=bookstack&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Data%20Engineering-0891B2?style=for-the-badge&logo=databricks&logoColor=white)

</div>

> **How to use this guide:** Explain the scenario, compare implementation options, then describe how you would validate and operate the solution in production.

<!-- --- -->
<!-- 
## Table of Contents

| # | Scenario | # | Scenario |
|---:|---|---:|---|
| 1 | [Remove duplicates](#1-remove-duplicate-records-from-a-dataset) | 14 | [Manage pipeline retries](#14-manage-failed-pipeline-retries) |
| 2 | [Handle NULL values](#2-handle-null-values-in-pyspark) | 15 | [Partitioning and bucketing](#15-implement-partitioning-and-bucketing) |
| 3 | [Incremental loading](#3-incremental-data-loading) | 16 | [Join large and small data](#16-join-large-and-small-datasets-efficiently) |
| 4 | [SCD Type 1 and 2](#4-implement-scd-type-1-and-type-2) | 17 | [Watermarking](#17-implement-watermarking) |
| 5 | [Find missing records](#5-identify-missing-records-between-two-tables) | 18 | [Handle corrupted files](#18-handle-corrupted-files) |
| 6 | [Optimize Spark jobs](#6-optimize-slow-spark-jobs) | 19 | [Metadata-driven pipelines](#19-design-a-metadata-driven-pipeline) |
| 7 | [Handle data skew](#7-handle-data-skew-in-spark) | 20 | [Audit logging](#20-implement-audit-logging) |
| 8 | [Late-arriving data](#8-process-late-arriving-data) | 21 | [Duplicate files](#21-handle-duplicate-files-in-ingestion) |
| 9 | [ETL error handling](#9-build-an-etl-pipeline-with-error-handling) | 22 | [Medallion architecture](#22-design-a-medallion-architecture) |
| 10 | [Data quality checks](#10-implement-data-quality-checks) | 23 | [Historical reprocessing](#23-reprocess-historical-data) |
| 11 | [Second-highest salary](#11-find-the-second-highest-salary-using-sql) | 24 | [Parallel processing](#24-implement-parallel-processing) |
| 12 | [CDC pipelines](#12-implement-cdc-pipelines) | 25 | [End-to-end pipeline](#25-build-an-end-to-end-data-pipeline) |
| 13 | [Schema evolution](#13-handle-schema-evolution) | | | -->

---

## 1. Remove duplicate records from a dataset

**Approach:**

- Define a business key and a deterministic rule for choosing the winning record.
- Remove exact duplicates or resolve duplicates by updated timestamp or source priority.
- Perform de-duplication before overwriting a target or creating aggregations.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window = Window.partitionBy("customer_id").orderBy(
    F.col("updated_at").desc(),
    F.col("source_priority").desc()
)

deduplicated_df = (
    df.withColumn("row_number", F.row_number().over(window))
      .filter(F.col("row_number") == 1)
      .drop("row_number")
)
```

**Common mistake:** Using `dropDuplicates()` without a business key and updating rule.

---

## 2. Handle NULL values in PySpark

**Approach:**

- Replace nullable values only when the replacement is meaningful.
- Reject or quarantine records if required fields are mandatory.
- Preserve `NULL` when no safe default exists.

```python
from pyspark.sql import functions as F

cleaned_df = (
    df.fillna({"phone": "UNKNOWN", "quantity": 0})
      .withColumn("email", F.lower(F.trim(F.col("email"))))
)

invalid_df = cleaned_df.filter(
    F.col("customer_id").isNull() |
    F.col("order_id").isNull()
)

valid_df = cleaned_df.dropna(subset=["customer_id", "order_id"])
```

**Important:** `F.isnan()` applies to numeric floating-point values; use `isNull()` for SQL `NULL` values.

---

## 3. Incremental data loading

**Approach:**

- Track a high-water mark such as `updated_at`, a sequence number, or a change token.
- Persist the checkpoint separately and update it only after the load succeeds.
- Add overlap to handle late updates and use a merge key for idempotency.

```python
last_timestamp = "2026-12-18 10:00:00"

incremental_df = (
    spark.read.table("source.orders")
         .filter(F.col("updated_at") > F.lit(last_timestamp))
)

# Then MERGE incremental_df into the target using order_id.
```

**Production note:** Store checkpoints atomically with the pipeline run and use overlapping time windows for unreliable timestamps.

---

## 4. Implement SCD Type 1 and Type 2

**SCD Type 1:** Replace old values. Historical values are not retained.

```sql
MERGE INTO dim_customer AS target
USING stg_customer AS source
ON target.customer_id = source.customer_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

**SCD Type 2:** Close the current row and insert a new version.

```sql
-- Close changed records
UPDATE dim_customer
SET is_current = false,
    end_date = current_date()
WHERE customer_id IN (SELECT customer_id FROM stg_customer)
  AND is_current = true;

-- Insert one current row for each source record
INSERT INTO dim_customer (
    customer_id, customer_name, city, start_date, end_date, is_current
)
SELECT customer_id, customer_name, city,
       current_date(), NULL, true
FROM stg_customer;
```

**Interview follow-up:** A production merge should also compare business attributes, preserve effective-dating consistency, and handle duplicate source keys.

---

## 5. Identify missing records between two tables

```sql
-- Records present in source but missing from target
SELECT s.*
FROM source_table s
LEFT ANTI JOIN target_table t
ON s.id = t.id;
```

```python
missing_df = source_df.join(
    target_df.select("id"),
    on="id",
    how="left_anti"
)
```

For exact reconciliation, compare counts, totals, checksums, or grouped record hashes rather than only primary-key presence.

---

## 6. Optimize slow Spark jobs

**Start with the Spark UI:**

1. Check the SQL and DAG visualizations.
2. Inspect skewed stages and long-running tasks.
3. Review shuffle, spill, GC, and scan metrics.
4. Apply the smallest optimization that fixes the bottleneck.

**Typical improvements:**

- Select required columns and filter early.
- Broadcast a genuinely small table.
- Repartition before a large join or write.
- Coalesce to reduce small output files.
- Use Parquet or ORC and partition pruning.
- Use Adaptive Query Execution.
- Avoid unnecessary `count`, `distinct`, and repeated full scans.
- Cache only reused DataFrames and unpersist them.

```python
spark.conf.set("spark.sql.adaptive.enabled", "true")

result = (
    source_df.select("customer_id", "amount", "order_date")
             .where(F.col("order_date") >= "2026-12-01")
             .join(F.broadcast(dim_customer), "customer_id")
)
```

**Avoid:** Tuning executors randomly without evidence from the Spark UI.

---

## 7. Handle data skew in Spark

**Approach:** Identify skewed keys, isolate hot keys, and distribute each hot partition across additional partitions.

```python
skewed_key = "UNKNOWN"

normal_df = transactions.filter(F.col("customer_id") != skewed_key)
hot_df = transactions.filter(F.col("customer_id") == skewed_key)

hot_df = hot_df.withColumn(
    "skew_bucket",
    F.pmod(F.xxhash64(F.col("order_id")), F.lit(16))
)

customer_dim = F.broadcast(
    customers.withColumn("customer_id", F.col("customer_id"))
)

result = normal_df.join(customer_dim, "customer_id", "left").unionByName(
    hot_df.join(customer_dim, "customer_id", "left"),
    allowMissingColumns=True
)
```

Alternative options include salting keys, broadcasting small dimensions, reducing key cardinality, and filtering bad or default values.

---

## 8. Process late-arriving data

**Approach:**

- Define event time, allowed lateness, and a business rule for late records.
- Use event-time windows and a watermark.
- Use a merge or update operation for the final late event.
- Store the late events separately if the downstream system cannot update results.

```python
stream = (
    spark.readStream.format("kafka")
         .option("subscribe", "orders")
         .load()
         .selectExpr("CAST(value AS STRING) AS value")
)
```

```python
from pyspark.sql import functions as F

watermarked = stream.withColumn(
    "event_time",
    F.from_json("value", "order_id STRING, event_time TIMESTAMP").event_time
)

# Allowed lateness and state expiry must also be configured explicitly.
```

**Trade-off:** Longer watermarks retain more state but reduce the risk of dropping late data.

---

## 9. Build an ETL pipeline with error handling

**Recommended pipeline structure:**

1. Extract and validate input.
2. Write raw data unchanged to a landing area.
3. Transform into a quarantine and accepted dataset.
4. Perform an atomic target merge.
5. Record metrics, lineage, and run status.
6. Raise an alert and retry only when the failure is transient.

```python
try:
    source_df = spark.read.parquet("s3://landing/orders/")
    accepted_df = source_df.dropna(subset=["order_id", "order_date"])

    accepted_df.write.format("delta").mode("append").save("/data/silver/orders")

except Exception as exc:
    log_error(exc)
    send_alert("orders_pipeline_failed")
    raise
```

Never silently skip rejected records. Keep them in a quarantine with reason codes and source metadata.

---

## 10. Implement data quality checks

**Required checks:**

- Schema and type validation
- Completeness
- Uniqueness
- Referential integrity
- Freshness
- Accepted-value and range checks
- Reconciliation against source totals

```python
checks = {
    "not_null_order_id": df.filter(F.col("order_id").isNull()).count() == 0,
    "unique_order_id": df.count() == df.select("order_id").distinct().count(),
    "valid_amount": df.filter(F.col("amount") < 0).count() == 0
}

failed_checks = [name for name, passed in checks.items() if not passed]
if failed_checks:
    raise ValueError(f"Data quality checks failed: {failed_checks}")
```

**Production note:** Use thresholds for each rule, quarantine failures, and fail the pipeline when a critical contract is violated.

---

## 11. Find the second-highest salary using SQL

**Using `DENSE_RANK()` when duplicate salary values should not change the rank:**

```sql
WITH ranked AS (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM employee
)
SELECT DISTINCT salary
FROM ranked
WHERE salary_rank = 2;
```

**Using `ROW_NUMBER()` for a row position:**

```sql
WITH ranked AS (
    SELECT salary,
           ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_number
    FROM employee
)
SELECT salary
FROM ranked
WHERE row_number = 2;
```

**Clarify:** If one row per employee is required, use `ROW_NUMBER()` partitioned by employee.

---

## 12. Implement CDC pipelines

**Approach:**

- Ingest insert, update, and delete events.
- Preserve event order and source sequence or log position.
- Use an idempotent merge or state rebuild.
- Handle deletes explicitly, preferably with soft-delete metadata.
- Use event time and processing time separately.

```sql
MERGE INTO target_table AS target
USING cdc_batch AS source
ON target.id = source.id
WHEN MATCHED AND source.operation = 'D'
    THEN DELETE
WHEN MATCHED
    THEN UPDATE SET *
WHEN NOT MATCHED AND source.operation != 'D'
    THEN INSERT *;
```

**Best practice:** Keep the raw CDC log before transforming it so the pipeline can be replayed.

---

## 13. Handle schema evolution

**Approach:**

- Store a copy of the raw source schema and payload.
- Add backward-compatible fields instead of renaming or changing types.
- Use explicit mappings and target contracts.
- Quarantine incompatible records or use a controlled compatibility mode.

```python
(
    incoming_df.write
    .format("delta")
    .option("mergeSchema", "true")
    .mode("append")
    .save("/data/silver/orders")
)
```

**Production note:** Automatic schema merging is useful for discovery but should be restricted in critical production tables. Record schema changes through a data contract.

---

## 14. Manage failed pipeline retries

**Retry only transient failures:** timeouts, throttling, and temporary service outages.

**Do not retry:** invalid credentials, permanent schema incompatibility, or malformed input unless the underlying issue is corrected.

**Implementation pattern:**

- Use bounded retries with exponential backoff and jitter.
- Isolate retries for each task.
- Make writes idempotent.
- Store run, attempt, and error metadata.
- Stop with an alert after the retry limit is reached.

**Key metric:** Overall pipeline success, retry count, mean time to recovery, and unresolved failed runs.

---

## 15. Implement partitioning and bucketing

**Partitioning:**

- Use a low- to medium-cardinality filter column.
- Partition by date when historical ranges are commonly queried.
- Avoid partition columns with one value per row.

```python
(
    df.write
      .partitionBy("order_date")
      .mode("overwrite")
      .parquet("s3://warehouse/orders/")
)
```

**Bucketing:**

- Use it for a frequently joined high-cardinality key.
- Preserve matching bucket counts and sort behavior.
- Re-evaluate bucket strategy when data volume changes significantly.

**Avoid:** Thousands of tiny partitions or files.

---

## 16. Join large and small datasets efficiently

**For a small, bounded dimension:** use a broadcast hash join.

```python
result_df = fact_df.join(F.broadcast(dim_df), "customer_id", "left")
```

**For two large datasets:**

- Broadcast if one side is safely small.
- Repartition both datasets by the join key.
- Filter before joining.
- Avoid cross joins and unequal-range joins.
- Consider bucketed or sorted data when joins recur.

**Verify with the Spark UI:** confirm the selected join strategy and check for shuffle and skew.

---

## 17. Implement watermarking

A watermark tells the streaming engine when an event is considered too late for a result window.

```python
result = (
    events
    .withWatermark("event_time", "10 minutes")
    .groupBy(
        F.window("event_time", "5 minutes"),
        "customer_id"
    )
    .agg(F.sum("amount").alias("total_amount"))
)
```

**Decision points:**

- Event-time column
- Window duration
- Allowed lateness
- Output update semantics
- State cleanup
- Checkpoint location

---

## 18. Handle corrupted files

**Approach:**

- Read failed files separately and record the source path.
- Move or quarantine bad files instead of deleting them.
- Use permissive parsing only with a subsequent validation and rejection step.
- Add file-level and record-level status.

```python
raw_df = (
    spark.read
         .option("badRecordsPath", "/data/quarantine/bad_records")
         .option("columnNameOfCorruptRecord", "_corrupt_record")
         .json("/data/input/orders/")
)

valid_df = raw_df.filter(F.col("_corrupt_record").isNull())
quarantine_df = raw_df.filter(F.col("_corrupt_record").isNotNull())
```

**Production note:** Preserve the original file and failure reason for reprocessing.

---

## 19. Design a metadata-driven pipeline

**Metadata should include:**

| Attribute | Example |
|---|---|
| Source | S3, database, API |
| Table or object name | `public.orders` |
| Target | `/data/silver/orders` |
| Load mode | Full or incremental |
| Watermark or key | `updated_at` |
| Partition fields | `order_date` |
| Quality rules | Not-null, unique, range |
| Owner and SLA | `payments-team`, 30 minutes |

**Benefits:** fewer repeated implementations, centralized configuration, scalable orchestration, and consistent audit metadata.

**Trade-off:** excessive abstraction can hide critical business logic. Keep the framework simple and declarative.

---

## 20. Implement audit logging

Record at minimum:

- Pipeline and dataset names
- Run ID and attempt number
- Source and target locations
- Start and end timestamps
- Extracted, accepted, rejected, inserted, updated, and deleted counts
- Rows read and bytes read
- Status and error details
- Data and code versions

```python
audit = {
    "run_id": "run-20261219-001",
    "pipeline": "orders_silver",
    "status": "SUCCESS",
    "rows_read": source_df.count(),
    "rows_written": accepted_df.count()
}

spark.createDataFrame([audit]).write.mode("append").saveAsTable("audit.pipeline_runs")
```

Avoid logging secrets or sensitive record values.

---

## 21. Handle duplicate files in ingestion

**Approach:**

- Generate a stable file hash or checksum.
- Store ingested file metadata in a manifest table.
- Mark new files before processing and update status after success.
- Use object keys or ETags as an additional signal.
- Make downstream transformations idempotent.

```sql
INSERT INTO ingestion_manifest (file_name, file_hash, status)
SELECT 'orders_20261219.csv',
       'sha256-value',
       'PROCESSED'
WHERE NOT EXISTS (
    SELECT 1
    FROM ingestion_manifest
    WHERE file_hash = 'sha256-value'
);
```

**Important:** File names alone are not reliable because names can be reused or changed.

---

## 22. Design a medallion architecture

| Layer | Purpose |
|---|---|
| Bronze | Raw or lightly decoded source data |
| Silver | Validated, deduplicated, standardized data |
| Gold | Curated facts, dimensions, and aggregates |

**Core rules:**

- Preserve source lineage in Bronze.
- Keep business transformations in Silver and Gold.
- Make processing idempotent.
- Use Delta Lake or another ACID table format where appropriate.
- Apply a separate quality contract to every layer.
- Partition only on useful access patterns.

---

## 23. Reprocess historical data

**Approach:**

1. Freeze the affected run IDs and source partitions.
2. Announce a maintenance window or backfill owner.
3. Read the original source or immutable raw landing data.
4. Rebuild an isolated target or partition.
5. Compare row counts and reconciled totals.
6. Atomically publish or replace the affected output.
7. Record the backfill and downstream rerun dependencies.

**Prefer partition replacement or a snapshot rebuild** over deleting and reloading every historical row.

---

## 24. Implement parallel processing

**Options:**

- Separate independent jobs in Airflow or another orchestrator.
- Partition data and process partitions concurrently.
- Use thread or process pools for external API calls.
- Parallelize Spark tasks through partitions and cluster executors.
- Use bounded concurrency to protect downstream systems.

```python
from concurrent.futures import ThreadPoolExecutor

def process_partition(partition):
    # Read and write an isolated partition.
    return True

partitions = ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]

with ThreadPoolExecutor(max_workers=4) as executor:
    results = list(executor.map(process_partition, partitions))
```

**Protect against:** overload, data races, duplicate writes, API throttling, and excessive small tasks.

---

## 25. Build an end-to-end data pipeline

**Example architecture:**

```text
Source systems
     |
     v
Ingestion / CDC
     |
     v
Raw / Bronze storage
     |
     v
Validation + transformation
     |
     v
Silver and Gold tables
     |
     v
Warehouse / BI / ML / APIs
```

**Interview answer structure:**

1. State the source volume, latency, and delivery requirements.
2. Choose batch or streaming ingestion.
3. Define schemas, keys, and data contracts.
4. Use immutable raw data and ACID targets.
5. Implement incremental loading and idempotent merges.
6. Add quality checks, audit logging, quarantine, and retries.
7. Add monitoring, alerting, lineage, and access control.
8. Define replay, disaster recovery, and cost controls.

**Common follow-up questions:**

- How does the system handle duplicates and late data?
- What happens when a job fails halfway?
- How is backfill performed?
- How do you scale and reduce cost?
- How do you reconcile data with the source?
- How do you prevent sensitive data exposure?

---

<div align="center">

**Prepare the answer, demonstrate the implementation, and explain the trade-offs.**

</div>
