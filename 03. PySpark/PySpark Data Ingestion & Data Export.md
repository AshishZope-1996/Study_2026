# PySpark Data Ingestion and Export

<!-- *30 practical interview questions with PySpark DataFrame examples* -->
<!-- 
**By Ashish Zope · The Data Engineer**  
Instagram: [@decode.dataengineer](https://www.instagram.com/decode.dataengineer/)  
LinkedIn: [Ashish Zope](https://www.linkedin.com/in/ashish-zope-627628169/)

> **Compatibility:** Apache Spark 3.x DataFrame API. Replace sample paths and connection settings with values from your environment. The Delta examples require Delta Lake to be installed and configured for the Spark version in use.

## Table of Contents

- [Setup and conventions](#setup-and-conventions)
- [1. Reading data](#1-reading-data)
- [2. Writing data](#2-writing-data)
- [3. Files and schema handling](#3-files-and-schema-handling)
- [4. JDBC and Delta Lake](#4-jdbc-and-delta-lake)
- [Quick reference](#quick-reference)

## Setup and conventions

Run this setup once in a PySpark session. The examples use the `employee_df` DataFrame for writes and some transformations. File paths are examples; files must exist at the specified locations.

```python
import os
from datetime import date
from decimal import Decimal

from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql import types as T

spark = (
    SparkSession.builder
    .appName("DataIngestionInterview")
    .getOrCreate()
)

employee_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), False),
        T.StructField("emp_name", T.StringType(), False),
        T.StructField("salary", T.DecimalType(12, 2), True),
        T.StructField("department", T.StringType(), True),
        T.StructField("joining_date", T.DateType(), True),
    ]
)

employee_data = [
    (1, "Ashish", Decimal("60000.00"), "IT", date(2022, 1, 10)),
    (2, "Rahul", Decimal("80000.00"), "IT", date(2021, 8, 15)),
    (3, "Priya", Decimal("90000.00"), "HR", date(2020, 4, 1)),
]

employee_df = spark.createDataFrame(employee_data, employee_schema)

sales_schema = T.StructType(
    [
        T.StructField("sale_id", T.IntegerType(), False),
        T.StructField("sale_date", T.DateType(), False),
        T.StructField("product", T.StringType(), False),
        T.StructField("amount", T.DoubleType(), False),
    ]
)

sales_df = spark.createDataFrame(
    [
        (1, date(2026, 12, 1), "Laptop", 1200.0),
        (2, date(2026, 12, 2), "Mobile", 800.0),
    ],
    sales_schema,
)
```

For production ingestion, prefer an explicit schema over `inferSchema`. Spark DataFrames are unordered; use `orderBy` when output order matters. `show()` is for inspecting small samples, not exporting complete datasets to the driver. -->

## 1. Reading data

### Question 1: How do you read a CSV file with a header and a known schema?

**Scenario:** Load an employee extract while keeping column types predictable.

```python
employee_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), True),
        T.StructField("emp_name", T.StringType(), True),
        T.StructField("salary", T.DecimalType(12, 2), True),
        T.StructField("department", T.StringType(), True),
        T.StructField("joining_date", T.DateType(), True),
    ]
)

employees_csv_df = (
    spark.read
    .schema(employee_schema)
    .option("header", True)
    .option("dateFormat", "yyyy-MM-dd")
    .option("mode", "FAILFAST")
    .csv("/data/employee.csv")
)

employees_csv_df.printSchema()
```

**Why:** An explicit schema avoids the extra scan and inconsistent type guesses associated with schema inference. `FAILFAST` stops on malformed records rather than silently accepting them.

### Question 2: How do you read a delimited file that uses a pipe character?

**Scenario:** The source is a pipe-delimited text file with a header.

```python
pipe_df = (
    spark.read
    .option("header", True)
    .option("sep", "|")
    .schema(employee_schema)
    .option("dateFormat", "yyyy-MM-dd")
    .csv("/data/employee.psv")
)
```

**Why:** The CSV reader supports custom separators. A pipe-delimited file can still be read with the CSV data source.

### Question 3: How do you read all CSV files from a directory?

**Scenario:** Load daily files with the same schema from a landing directory.

```python
daily_employees_df = (
    spark.read
    .schema(employee_schema)
    .option("header", True)
    .option("dateFormat", "yyyy-MM-dd")
    .csv("/data/employee/daily/")
)
```

**Why:** Spark reads matching files under the directory as one logical DataFrame. Ensure the files share compatible structure.

### Question 4: How do you read files matching a wildcard?

**Scenario:** Load only CSV files whose names start with `employee_`.

```python
wildcard_employees_df = (
    spark.read
    .schema(employee_schema)
    .option("header", True)
    .option("dateFormat", "yyyy-MM-dd")
    .csv("/data/employee/employee_*.csv")
)
```

**Why:** Hadoop-compatible file systems support glob patterns. For cloud storage, verify the path and credentials for the configured filesystem connector.

### Question 5: How do you read line-delimited JSON?

**Scenario:** Each source line contains one employee JSON object.

```python
employees_json_df = (
    spark.read
    .schema(employee_schema)
    .option("mode", "FAILFAST")
    .json("/data/employee/employee.json")
)
```

**Why:** Spark's default JSON mode expects one JSON object per line. Use `multiLine=True` only when each file contains a single multi-line JSON document.

### Question 6: How do you read a multi-line JSON document?

**Scenario:** The file contains a JSON array or a formatted JSON object spanning multiple lines.

```python
multiline_json_df = (
    spark.read
    .option("multiLine", True)
    .option("mode", "FAILFAST")
    .json("/data/employee/employee_multiline.json")
)
```

**Why:** The `multiLine` option changes how Spark identifies a JSON record. Confirm the file's JSON shape and schema before loading production data.

### Question 7: How do you read Parquet data?

**Scenario:** Read a typed columnar employee dataset.

```python
employees_parquet_df = spark.read.parquet("/data/employee/parquet/")
```

**Why:** Parquet stores schema and columnar data, so an explicit schema usually is not needed. Use column projection and filters to take advantage of column pruning and predicate pushdown.

### Question 8: How do you read a specific partition from a partitioned dataset?

**Scenario:** Read sales for December 2026 from folders partitioned by year and month.

```python
december_sales_df = spark.read.parquet(
    "/data/sales/year=2026/month=12/"
)
```

**Why:** Reading the partition path limits input to that directory. If reading the table root, filter on partition columns and let partition pruning exclude irrelevant directories.

### Question 9: How do you provide a schema when reading CSV?

**Scenario:** Define nullable fields and types explicitly instead of inferring them.

```python
schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), True),
        T.StructField("emp_name", T.StringType(), True),
        T.StructField("salary", T.DecimalType(12, 2), True),
        T.StructField("department", T.StringType(), True),
    ]
)

typed_csv_df = (
    spark.read
    .schema(schema)
    .option("header", True)
    .option("mode", "FAILFAST")
    .csv("/data/employee/simple_employee.csv")
)
```

**Why:** A declared schema makes the expected structure visible and prevents inference from changing types across runs.

### Question 10: How do you capture malformed CSV records?

**Scenario:** Preserve malformed input records for quarantine and investigation.

```python
corrupt_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), True),
        T.StructField("emp_name", T.StringType(), True),
        T.StructField("salary", T.DecimalType(12, 2), True),
        T.StructField("_corrupt_record", T.StringType(), True),
    ]
)

parsed_df = (
    spark.read
    .schema(corrupt_schema)
    .option("header", True)
    .option("mode", "PERMISSIVE")
    .option("columnNameOfCorruptRecord", "_corrupt_record")
    .csv("/data/employee/employee_with_bad_rows.csv")
)

valid_rows_df = parsed_df.filter(F.col("_corrupt_record").isNull())
bad_rows_df = parsed_df.filter(F.col("_corrupt_record").isNotNull())
```

**Why:** The corrupt-record field must be part of the schema to retain malformed input. Store or report `bad_rows_df` separately instead of silently discarding it.

## 2. Writing data

### Question 11: How do you write a DataFrame to CSV?

**Scenario:** Export employee data with a header.

```python
(
    employee_df.write
    .mode("overwrite")
    .option("header", True)
    .csv("/output/employee_csv/")
)
```

**Why:** Spark writes a directory containing one or more part files and metadata; it does not normally create one named CSV file.

### Question 12: How do you write Parquet data?

```python
employee_df.write.mode("overwrite").parquet("/output/employee_parquet/")
```

**Why:** Parquet is a common analytical storage format with columnar encoding and schema information.

### Question 13: How do you write JSON data?

```python
employee_df.write.mode("overwrite").json("/output/employee_json/")
```

**Why:** Spark writes newline-delimited JSON part files by default.

### Question 14: How do you write ORC data?

```python
employee_df.write.mode("overwrite").orc("/output/employee_orc/")
```

**Why:** ORC is another columnar format commonly used in Hadoop-based data platforms.

### Question 15: What write modes are available?

**Scenario:** Choose what happens when the output path already exists.

```python
output_path = "/output/employee/"
write_mode = "append"  # Choose one mode for the job.

employee_df.write.mode(write_mode).parquet(output_path)
```

**Modes:** `append` adds data, `overwrite` replaces existing output, `ignore` skips the write when output exists, and `error`/`errorifexists` fails when output exists.

**Why:** Choose the mode based on the job's idempotency and destination semantics. Do not run all modes sequentially against the same path.

### Question 16: How do you append a daily batch to an existing Parquet location?

```python
daily_batch_df.write.mode("append").parquet("/output/employee/")
```

**Why:** Append adds new part files. Validate the incoming schema and ensure reruns will not create duplicate business records.

### Question 17: How do you write partitioned data?

**Scenario:** Partition employee output by department for common department filters.

```python
(
    employee_df.write
    .mode("overwrite")
    .partitionBy("department")
    .parquet("/output/employee_by_department/")
)
```

**Why:** Spark creates a directory for each partition value. Avoid high-cardinality partition columns that would create excessive small directories or files.

### Question 18: How do you partition output by year and month?

**Scenario:** Derive calendar partitions from a date column before writing.

```python
sales_with_partitions_df = (
    sales_df
    .withColumn("year", F.year("sale_date"))
    .withColumn("month", F.month("sale_date"))
)

(
    sales_with_partitions_df.write
    .mode("overwrite")
    .partitionBy("year", "month")
    .parquet("/output/sales_by_month/")
)
```

**Why:** Partition columns should align with frequent filters and retention operations. The input `sales_df` is expected to contain a date or timestamp column named `sale_date`.

### Question 19: How do you create one CSV part file?

```python
(
    employee_df
    .coalesce(1)
    .write
    .mode("overwrite")
    .option("header", True)
    .csv("/output/employee_single_part/")
)
```

**Why:** `coalesce(1)` reduces output to one partition without a full shuffle when possible. This can bottleneck large datasets and still creates a directory with a generated part-file name.

### Question 20: How do you control the number of output partitions?

**Scenario:** Rebalance output into a chosen number of tasks before writing.

```python
(
    employee_df
    .repartition(5)
    .write
    .mode("overwrite")
    .parquet("/output/employee_five_partitions/")
)
```

**Why:** `repartition` performs a shuffle and can increase or decrease partition count. Use `coalesce(n)` mainly to reduce partitions when avoiding a full shuffle is desirable.

## 3. Files and schema handling

### Question 21: How do you combine CSV and Parquet data by column name?

**Scenario:** Combine historical CSV rows with new Parquet rows that share a compatible schema.

```python
csv_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), True),
        T.StructField("emp_name", T.StringType(), True),
        T.StructField("salary", T.DecimalType(12, 2), True),
    ]
)

csv_df = (
    spark.read
    .schema(csv_schema)
    .option("header", True)
    .csv("/data/archive/employee.csv")
)

parquet_df = (
    spark.read
    .parquet("/data/current/employee/")
    .select("emp_id", "emp_name", "salary")
)

combined_df = csv_df.unionByName(
    parquet_df,
    allowMissingColumns=True,
)
```

**Why:** `unionByName` aligns columns by name rather than position. Ensure corresponding columns have compatible types; `allowMissingColumns=True` fills absent columns with null.

### Question 22: How do you read GZIP-compressed CSV files?

**Scenario:** Load compressed files without manually decompressing them.

```python
compressed_df = (
    spark.read
    .option("header", True)
    .schema(csv_schema)
    .csv("/data/compressed/employee.csv.gz")
)
```

**Why:** Spark can read common compression formats based on the file extension. GZIP files are not splittable in the same way as many uncompressed inputs, which can limit parallelism for very large files.

### Question 23: How do you read a text file as one row per line?

```python
text_df = spark.read.text("/data/logs/application.log")
```

**Why:** The resulting DataFrame has a `value` string column containing each line.

### Question 24: How do you add each row's source filename?

**Scenario:** Track lineage when ingesting files from a landing directory.

```python
from pyspark.sql.functions import input_file_name

source_df = (
    spark.read
    .option("header", True)
    .csv("/data/employee/incoming/")
    .withColumn("source_file", input_file_name())
)
```

**Why:** `input_file_name()` adds the source path for each row. Verify the returned URI format for your storage connector.

### Question 25: How do you merge Parquet schemas across files?

**Scenario:** Files in one dataset contain compatible schema versions with additional columns.

```python
evolved_parquet_df = (
    spark.read
    .option("mergeSchema", True)
    .parquet("/data/employee/evolving/")
)
```

**Why:** Schema merging discovers compatible fields across files but can add read overhead. Prefer an explicit, governed schema when the data contract is known.

## 4. JDBC and Delta Lake

### Question 26: How do you read a table from PostgreSQL using JDBC?

**Prerequisites:** The PostgreSQL JDBC driver must be available to the Spark driver and executors. Set connection values as environment variables rather than hard-coding credentials.

```python
jdbc_url = os.environ["PG_JDBC_URL"]
jdbc_properties = {
    "user": os.environ["PG_USER"],
    "password": os.environ["PG_PASSWORD"],
    "driver": "org.postgresql.Driver",
    "fetchsize": "10000",
}

postgres_employee_df = spark.read.jdbc(
    url=jdbc_url,
    table="public.employee",
    properties=jdbc_properties,
)
```

**Why:** JDBC reads can overload a database if run without limits. For large tables, consider predicate-based partitioning, fetch size, connection limits, and database workload.

### Question 27: How do you write a DataFrame to PostgreSQL?

**Prerequisites:** Configure the PostgreSQL JDBC driver and environment variables as in Question 26.

```python
(
    employee_df.write
    .format("jdbc")
    .option("url", jdbc_url)
    .option("dbtable", "public.employee_target")
    .option("user", jdbc_properties["user"])
    .option("password", jdbc_properties["password"])
    .option("driver", jdbc_properties["driver"])
    .option("batchsize", 1000)
    .mode("append")
    .save()
)
```

**Why:** Spark may open multiple JDBC connections depending on partition count. Size writes carefully and use secure secret management for credentials.

### Question 28: How do you read a Delta table?

**Prerequisites:** Delta Lake is installed and configured for the Spark runtime.

```python
delta_employee_df = (
    spark.read
    .format("delta")
    .load("/mnt/delta/employee/")
)
```

**Why:** Delta reads use the transaction log to resolve a consistent table snapshot.

### Question 29: How do you write a DataFrame to Delta format?

```python
(
    employee_df.write
    .format("delta")
    .mode("overwrite")
    .save("/mnt/delta/employee/")
)
```

**Why:** Overwrite replaces table data at the target. For an existing managed Delta table, consider `saveAsTable` and explicit overwrite/schema-evolution policy.

### Question 30: How do you upsert a batch into a Delta table with `MERGE`?

**Scenario:** Keep one latest source record per employee, update changed salary or department values, and insert new employees.

**Prerequisites:** Install and configure a Delta Lake version compatible with Spark. The target Delta table must already exist and match the columns used below. `source_df` must contain `emp_id`, `emp_name`, `salary`, `department`, `updated_at`, and `source_sequence`.

```python
from pyspark.sql import Window
from delta.tables import DeltaTable

source_window = Window.partitionBy("emp_id").orderBy(
    F.col("updated_at").desc(),
    F.col("source_sequence").desc(),
)

merge_source_df = (
    source_df
    .withColumn("row_num", F.row_number().over(source_window))
    .filter(F.col("row_num") == 1)
    .drop("row_num", "source_sequence")
)

target_table = DeltaTable.forPath(
    spark,
    "/mnt/delta/employee/",
)

(
    target_table.alias("target")
    .merge(
        merge_source_df.alias("source"),
        "target.emp_id = source.emp_id",
    )
    .whenMatchedUpdate(
        condition=(
            "NOT (target.salary <=> source.salary) "
            "OR NOT (target.department <=> source.department)"
        ),
        set={
            "emp_name": "source.emp_name",
            "salary": "source.salary",
            "department": "source.department",
            "updated_at": "source.updated_at",
        },
    )
    .whenNotMatchedInsert(
        values={
            "emp_id": "source.emp_id",
            "emp_name": "source.emp_name",
            "salary": "source.salary",
            "department": "source.department",
            "updated_at": "source.updated_at",
        }
    )
    .execute()
)
```

**Why:** The window selects a deterministic latest source row per key before merging. The null-safe comparison `<=>` avoids unnecessary updates when both values are null.

## Quick reference

| Task | PySpark API |
|---|---|
| Read CSV / JSON / Parquet / ORC | `spark.read.csv()`, `.json()`, `.parquet()`, `.orc()` |
| Read text | `spark.read.text()` |
| Define a schema | `T.StructType([...])` |
| Write a format | `df.write.csv()`, `.json()`, `.parquet()`, `.orc()` |
| Set write mode | `.mode("append")`, `.mode("overwrite")` |
| Write partitioned data | `.partitionBy("column")` |
| Reduce partitions | `.coalesce(n)` |
| Repartition data | `.repartition(n)` |
| Add source filename | `F.input_file_name()` |
| Read/write JDBC | `spark.read.jdbc()`, `df.write.format("jdbc")` |
| Read/write Delta | `spark.read.format("delta")`, `df.write.format("delta")` |

---

*End of PySpark data ingestion and export interview guide.*
