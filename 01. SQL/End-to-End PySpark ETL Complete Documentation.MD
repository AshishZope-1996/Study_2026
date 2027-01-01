



<!-- # **End-to-End PySpark ETL Complete Documentation** -->

<!-- Practical project documentation

**Project:** Banking Customer & Transaction Data Processing

**Technology:** Python · PySpark · Spark SQL · Databricks · Delta Lake

**Architecture:** Source → Bronze → Silver → Gold → Reporting

**Level:** Beginner to Advanced / Senior Data Engineer -->


<div align="center">

![alt text](image-3.png)

# **End-to-End PySpark ETL Complete Documentation**


![Status](https://img.shields.io/badge/Status-Active-16A34A?style=for-the-badge&logo=github&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-2563EB?style=for-the-badge&logo=bookstack&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Data%20Engineering-0891B2?style=for-the-badge&logo=databricks&logoColor=white)

</div>


## **1. Complete ETL architecture**

![alt text](image-2.png)

## **2. End-to-end ETL activities**

| No. | Activity             | Purpose                             |
| --- | -------------------- | ----------------------------------- |
| 1   | Requirement Analysis | Understand business requirements    |
| 2   | Source Analysis      | Identify source systems and formats |
| 3   | Data Ingestion       | Read data from source               |
| 4   | Bronze Loading       | Store raw data                      |
| 5   | Data Profiling       | Understand data quality             |
| 6   | Data Cleaning        | Handle nulls and invalid records    |
| 7   | Deduplication        | Remove duplicate records            |
| 8   | Transformation       | Apply business logic                |
| 9   | Data Integration     | Join multiple datasets              |
| 10  | Data Validation      | Validate business rules             |
| 11  | Silver Loading       | Store cleansed data                 |
| 12  | Aggregation          | Prepare analytical datasets         |
| 13  | Gold Loading         | Store business-ready data           |
| 14  | Reconciliation       | Compare source and target           |
| 15  | Monitoring           | Track failures and execution        |
| 16  | Scheduling           | Automate ETL execution              |

Let's understand and implement each activity.

## **3. Understand the source datasets**

Assume the bank provides two files every day.

**Customer.csv**

| customer_id | customer_name | city   | updated_at |
| ----------- | ------------- | ------ | ---------- |
| 101         | Rahul         | Pune   | 2026-12-30 |
| 102         | Amit          | Mumbai | 2026-12-30 |
| 103         | Priya         | Delhi  | 2026-12-30 |

**Transactions.csv**

| transaction_id | customer_id | amount | status  |
| -------------- | ----------- | ------ | ------- |
| T001           | 101         | 5000   | SUCCESS |
| T002           | 102         | 3000   | SUCCESS |
| T003           | 101         | 2000   | FAILED  |
| T004           | 103         | 7000   | SUCCESS |

Business requirement:

- Load customer and transaction data.
- Remove duplicate customers.
- Handle missing values.
- Reject invalid transaction amounts.
- Join customer and transaction data.
- Calculate total successful transactions per customer.
- Generate Gold reporting tables.

## **4. Step-by-step PySpark implementation**

### **Step 1: Create SparkSession**

**Purpose:** Initialize the Spark application.

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("AshishApplication") \
    .getOrCreate()

print(spark.version)
```

### **Step 2: Define source paths**

```python
customer_path = "/mnt/source/customer/"
transaction_path = "/mnt/source/transactions/"

bronze_path = "/mnt/bronze/"
silver_path = "/mnt/silver/"
gold_path = "/mnt/gold/"
```

In production, these paths can point to ADLS Gen2 or Unity Catalog-managed storage.

### **Step 3: Read source data**

**Purpose:** Ingest data from different source systems.

```python
customers_df = spark.read \
    .option("header", True) \
    .option("inferSchema", True) \
    .csv(customer_path)

transactions_df = spark.read \
    .option("header", True) \
    .option("inferSchema", True) \
    .csv(transaction_path)
```

Other commonly used source formats:

```python
# CSV
df = spark.read.csv(path, header=True)

# JSON
df = spark.read.json(path)

# Parquet
df = spark.read.parquet(path)

# Delta
df = spark.read.format("delta").load(path)

# Database using JDBC
df = spark.read.format("jdbc") \
    .option("url", jdbc_url) \
    .option("dbtable", "customer") \
    .option("user", username) \
    .option("password", password) \
    .load()
```

### **Step 4: Perform initial data profiling**

**Purpose:** Understand the incoming data before transformation.

```python
# Display data
customers_df.show()

# Check schema
customers_df.printSchema()

# Total records
print(customers_df.count())

# Statistical summary
customers_df.describe().show()

# Check columns
print(customers_df.columns)
```

Also check:

- Duplicate records.
- Null values.
- Unexpected data types.
- Invalid dates.
- Unexpected source volume changes.

### **Step 5: Load raw data into Bronze**

**Purpose:** Preserve source data for auditing and reprocessing.

```python
from pyspark.sql.functions import (
    current_timestamp,
    input_file_name
)

customers_bronze = customers_df \
    .withColumn("ingestion_timestamp", current_timestamp()) \
    .withColumn("source_file", input_file_name())

transactions_bronze = transactions_df \
    .withColumn("ingestion_timestamp", current_timestamp()) \
    .withColumn("source_file", input_file_name())

customers_bronze.write \
    .format("delta") \
    .mode("append") \
    .save(bronze_path + "customers")

transactions_bronze.write \
    .format("delta") \
    .mode("append") \
    .save(bronze_path + "transactions")
```

**Architect-level point:** Bronze should retain the original source information, along with ingestion metadata. Avoid applying business transformations in this layer.

### **Step 6: Handle null values**

**Purpose:** Handle missing or incomplete records.

```python
from pyspark.sql.functions import col

customers_clean = customers_bronze \
    .fillna({
        "customer_name": "UNKNOWN",
        "city": "UNKNOWN"
    })

# Identify null customer IDs
null_records = customers_clean.filter(
    col("customer_id").isNull()
)

# Valid records
valid_records = customers_clean.filter(
    col("customer_id").isNotNull()
)
```

In real projects, don't automatically replace every null. Some fields should be rejected, some defaulted, and others retained as null according to business rules.

### **Step 7: Remove duplicate records**

**Purpose:** Maintain one latest customer record per customer ID.

Use Window Functions.

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import row_number, desc

window_spec = Window.partitionBy(
    "customer_id"
).orderBy(
    desc("updated_at")
)

customers_dedup = customers_clean \
    .withColumn(
        "row_num",
        row_number().over(window_spec)
    ) \
    .filter(col("row_num") == 1) \
    .drop("row_num")
```

**Interview question:** Why use `row_number()` instead of `dropDuplicates()`?

Because `row_number()` lets us choose which record to retain, such as the latest updated record.

For reliable results, add a deterministic tie-breaker when two records have the same `updated_at`.

### **Step 8: Data type conversion**

**Purpose:** Convert source data into the correct data types.

```python
from pyspark.sql.functions import to_timestamp

customers_typed = customers_dedup \
    .withColumn(
        "customer_id",
        col("customer_id").cast("int")
    ) \
    .withColumn(
        "updated_at",
        to_timestamp("updated_at")
    )

transactions_typed = transactions_bronze \
    .withColumn(
        "transaction_id",
        col("transaction_id").cast("string")
    ) \
    .withColumn(
        "customer_id",
        col("customer_id").cast("int")
    ) \
    .withColumn(
        "amount",
        col("amount").cast("decimal(18,2)")
    )
```

In production, use explicit schemas and capture invalid casts rather than silently losing information.

### **Step 9: Apply business validations**

**Purpose:** Separate valid and invalid transactions.

Business rules:

- Transaction ID cannot be null.
- Customer ID cannot be null.
- Transaction amount must be greater than zero.
- Status must be SUCCESS or FAILED.

```python
valid_transactions = transactions_typed.filter(
    (col("transaction_id").isNotNull()) &
    (col("customer_id").isNotNull()) &
    (col("amount").isNotNull()) &
    (col("amount") > 0) &
    (col("status").isin("SUCCESS", "FAILED"))
)

invalid_transactions = transactions_typed.subtract(
    valid_transactions
)
```

Save rejected records separately:

```python
invalid_transactions.write \
    .format("delta") \
    .mode("append") \
    .save(silver_path + "rejected_transactions")
```

For production, prefer explicit validation flags and rejection reasons rather than relying on `subtract()`.

### **Step 10: Join customer and transaction datasets**

**Purpose:** Combine information from multiple source systems.

```python
customer_transaction_df = valid_transactions.join(
    customers_typed,
    on="customer_id",
    how="inner"
)

customer_transaction_df.show()
```

Important join types:

| Join       | Meaning                           |
| ---------- | --------------------------------- |
| Inner      | Matching records only             |
| Left       | All left records + matching right |
| Right      | All right records + matching left |
| Full Outer | All records from both sides       |
| Left Anti  | Records from left without a match |
| Left Semi  | Matching records from left only   |

For banking transactions, consider whether unmatched customer transactions should be rejected or retained for investigation instead of simply dropping them through an inner join.

### **Step 11: Apply business transformations**

**Purpose:** Create business-ready transaction information.

Example: Calculate successful transaction amounts per customer.

```python
from pyspark.sql.functions import (
    sum as spark_sum,
    count,
    when
)

customer_summary = customer_transaction_df \
    .groupBy(
        "customer_id",
        "customer_name",
        "city"
    ) \
    .agg(
        spark_sum(
            when(
                col("status") == "SUCCESS",
                col("amount")
            ).otherwise(0)
        ).alias("total_success_amount"),

        count("transaction_id").alias(
            "total_transactions"
        )
    )
```

Expected output:

| customer_id | customer_name | total_success_amount | total_transactions |
| ----------- | ------------- | -------------------- | ------------------ |
| 101         | Rahul         | 5000                 | 2                  |
| 102         | Amit          | 3000                 | 1                  |
| 103         | Priya         | 7000                 | 1                  |

Note: The example assumes all customer IDs match and all source records are valid except those explicitly rejected.

### **Step 12: Save transformed data into Silver**

```python
customers_typed.write \
    .format("delta") \
    .mode("overwrite") \
    .save(silver_path + "customers")

valid_transactions.write \
    .format("delta") \
    .mode("overwrite") \
    .save(silver_path + "transactions")
```

Silver contains cleansed, standardized and validated data.

### **Step 13: Create Gold layer**

**Purpose:** Prepare data for reporting and business analytics.

```python
customer_summary.write \
    .format("delta") \
    .mode("overwrite") \
    .save(gold_path + "customer_transaction_summary")
```

Other possible Gold tables:

- Daily transaction summary.
- Monthly loan disbursement.
- Customer 360.
- Branch-wise transaction report.
- Failed transaction analysis.

### **Step 14: Perform source-to-target reconciliation**

**Purpose:** Ensure data has been processed correctly.

```python
source_count = transactions_bronze.count()

valid_count = valid_transactions.count()

rejected_count = invalid_transactions.count()

print("Source Count:", source_count)
print("Valid Count:", valid_count)
print("Rejected Count:", rejected_count)

assert source_count == valid_count + rejected_count
```

Additional checks should include:

- Duplicate counts.
- Financial amount reconciliation.
- Null counts.
- Business-level aggregates.
- Source-to-target key matching.

### **Step 15: Read final Gold data**

```python
gold_df = spark.read \
    .format("delta") \
    .load(gold_path + "customer_transaction_summary")

gold_df.show()
```

You can now connect the Gold tables to Databricks SQL or Power BI.

## **5. Complete ETL activities – Real project execution order**

This is the sequence you should remember for interviews.

## **PySpark ETL lifecycle**

1. **Requirement gathering** – Understand business requirements.
2. **Source identification** – Identify files, databases and APIs.
3. **Ingestion** – Read data using PySpark.
4. **Bronze loading** – Preserve raw source data.
5. **Profiling** – Check schema, volume and quality.
6. **Cleaning** – Handle nulls, duplicates and invalid records.
7. **Transformation** – Apply business rules.
8. **Integration** – Join multiple datasets.
9. **Silver loading** – Save standardized data.
10. **Aggregation** – Generate analytical datasets.
11. **Gold loading** – Save reporting-ready data.
12. **Reconciliation** – Validate source and target.
13. **Monitoring** – Track execution and failures.
14. **Orchestration** – Schedule and automate pipelines.

## **6. Important activities beyond basic ETL**

For a Senior Data Engineer or Architect, you must also understand these production concepts.

| Concept             | Why it is needed                     |
| ------------------- | ------------------------------------ |
| Incremental Loading | Process only new or changed records  |
| CDC                 | Capture inserts, updates and deletes |
| SCD Type 1          | Overwrite existing dimension values  |
| SCD Type 2          | Maintain historical changes          |
| MERGE INTO          | Perform Delta upserts                |
| Idempotency         | Safely rerun a pipeline              |
| Checkpointing       | Maintain streaming progress          |
| Schema Evolution    | Handle source schema changes         |
| Error Handling      | Manage failed records and tasks      |
| Partitioning        | Organize data for query efficiency   |
| Optimization        | Improve Spark performance            |
| CI/CD               | Deploy code across environments      |

**Important production difference:** The example above uses overwrite for demonstration. A production incremental pipeline should generally use a controlled ingestion strategy, batch identifiers, deduplication, Delta MERGE where appropriate, and safe retry handling. Blindly appending the same batch twice can create duplicates.

## **7. Common PySpark functions you should know**

| Activity      | Functions                     |
| ------------- | ----------------------------- |
| Read          | `spark.read`                  |
| Write         | `df.write`                    |
| Filter        | `filter()`, `where()`         |
| Select        | `select()`                    |
| Add column    | `withColumn()`                |
| Rename        | `withColumnRenamed()`         |
| Remove column | `drop()`                      |
| Null handling | `fillna()`, `dropna()`        |
| Duplicates    | `dropDuplicates()`            |
| Window        | `Window`, `row_number()`      |
| Join          | `join()`                      |
| Aggregation   | `groupBy()`, `agg()`          |
| Sorting       | `orderBy()`, `sort()`         |
| SQL           | `createOrReplaceTempView()`   |
| Casting       | `cast()`                      |
| Conditional   | `when()`, `otherwise()`       |
| Date          | `to_date()`, `to_timestamp()` |
| Delta upsert  | `MERGE INTO`                  |

## **8. Interview preparation – Questions to practice**

1. Explain your complete ETL pipeline from source to target.
2. What happens when a pipeline fails in the middle?
3. How do you handle duplicate records?
4. How do you process incremental data?
5. How do you implement CDC using Delta Lake?
6. How do you implement SCD Type 2?
7. How do you handle schema evolution?
8. How do you handle corrupt records?
9. How do you optimize a slow PySpark job?
10. How do you validate source-to-target data?
11. How do you make a pipeline idempotent?
12. What is the difference between repartition and coalesce?
13. How do you handle data skew?
14. How do you implement logging and monitoring?
15. How do you orchestrate PySpark pipelines using Databricks Jobs and ADF?

## **9. Your practical assignments**

**ETL hands-on progress**

### **0/10**

Create a SparkSession with AshishApplication.

Read customer and transaction CSV files.

Inspect schema and record counts.

Write raw data into Bronze Delta tables.

Handle nulls and duplicate customer records.

Apply transaction validation and quarantine bad records.

Join customers and transactions.

Calculate customer-wise transaction summaries.

Write Silver and Gold Delta tables.

Perform source-to-target reconciliation.

## **10. Recommended next learning sequence**

After completing this documentation, study these topics in order:

1. PySpark ETL with multiple source files.
2. Incremental ETL using watermark columns.
3. Delta Lake MERGE and CDC.
4. SCD Type 1 and Type 2.
5. Metadata-driven ETL framework.
6. Error handling, logging and monitoring.
7. PySpark performance optimization.
8. End-to-end orchestration using ADF and Databricks Workflows.

**My recommendation:** First implement the basic ETL flow above yourself. Then upgrade the same banking project with incremental loading, CDC, SCD Type 2 and production-grade error handling. That progression will help you move from writing PySpark transformations to designing complete data engineering solutions.