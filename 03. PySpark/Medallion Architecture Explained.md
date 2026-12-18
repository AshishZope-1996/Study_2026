# Medallion Architecture Explained -- Bronze, Silver & Gold Layers

**The Data Engineer \| By Ashish Zope \| @decode.dataengineer**

*A practical handbook from fundamentals to production-level data
engineering*

------------------------------------------------------------------------

## About this handbook

This guide explains the Medallion Architecture as a data design pattern
and demonstrates how to implement it with PySpark and Delta Lake.
Examples use an Employee and Department project so that the same data
can be followed from ingestion to business reporting.

**Technology baseline:** PySpark DataFrame API and Delta Lake concepts.
Databricks-specific features are identified separately. Some APIs and
product capabilities vary by Spark, Delta Lake, cloud, and Databricks
Runtime version; check the documentation for the version deployed in
your environment.

> **Important design principle:** Bronze preserves what arrived, Silver
> makes records dependable, and Gold makes data useful for a defined
> business decision. The layers are logical quality boundaries---not
> necessarily three physical folders or three separate clusters.

## Table of contents

1.  [Introduction](#1-introduction-to-medallion-architecture)
2.  [End-to-end architecture](#2-overall-architecture)
3.  [Bronze layer](#3-bronze-layer--raw-data)
4.  [Silver layer](#4-silver-layer--cleaned-and-transformed-data)
5.  [Gold layer](#5-gold-layer--business-level-data)
6.  [End-to-end Employee and Department
    project](#6-end-to-end-project--employee-and-department)
7.  [Advanced concepts](#7-advanced-concepts)
8.  [Medallion Architecture in
    Databricks](#8-medallion-architecture-in-databricks)
9.  [Industry scenarios](#9-real-world-industry-scenarios)
10. [Interview preparation](#10-interview-preparation)
11. [Best practices](#11-industry-best-practices)
12. [Learning roadmap and
    conclusion](#12-conclusion-and-learning-roadmap)
13. [References](#13-references)

------------------------------------------------------------------------

# 1. Introduction to Medallion Architecture

## 1.1 What is Medallion Architecture?

Medallion Architecture is a logical data organization pattern used in
modern lakehouse platforms. Data moves through layers that progressively
improve its quality, consistency, and business meaning:

-   **Bronze -- Raw:** source-aligned data retained with ingestion
    metadata.
-   **Silver -- Refined:** validated, cleaned, deduplicated,
    standardized, and conformed records.
-   **Gold -- Business-ready:** curated data products, dimensional
    models, aggregates, and KPIs for specific consumers.

The pattern is also called a multi-hop architecture. It is commonly
implemented with a data lake or lakehouse, Spark processing, and a table
format such as Delta Lake. It is not tied to Databricks; the same
logical pattern can be implemented with other storage and compute
technologies.

## 1.2 Why do we need it?

A data platform usually receives information from many systems. Each
source has its own schema, naming conventions, update frequency, data
quality, and business meaning. If every dashboard or analyst
independently reads raw files and applies its own cleaning rules,
results become inconsistent and difficult to maintain.

Medallion Architecture creates clear responsibilities:

  ---------------------------------------------------------------------
  Problem                            How the layers help
  ---------------------------------- ----------------------------------
  Source data changes unexpectedly   Bronze retains the incoming record
                                     and metadata for investigation and
                                     replay.

  Different systems represent the    Silver standardizes identifiers,
  same entity differently            data types, and business entities.

  Duplicate or invalid records       Silver applies explicit quality
  distort metrics                    and deduplication rules.

  Every report repeats the same      Gold publishes reusable
  joins and calculations             business-ready tables and metrics.

  A transformation bug requires      Bronze provides a durable input
  rebuilding downstream data         from which downstream layers can
                                     be rebuilt, subject to retention
                                     and source completeness.

  Users need different access levels Governance policies can grant
                                     access by data product and layer.
  ---------------------------------------------------------------------

## 1.3 Problems with traditional architectures

Traditional architectures are not automatically wrong. A well-designed
warehouse can serve analytical workloads very effectively. Problems
arise when the architecture does not match the scale, variety, latency,
or governance needs of the organization.

Common pain points include:

1.  **Siloed data:** separate systems hold customer, transaction,
    employee, and product information.
2.  **Repeated transformations:** every report cleans and joins data
    differently.
3.  **Limited history:** source systems may overwrite records, making
    historical reconstruction difficult.
4.  **Rigid ingestion:** schema changes can break pipelines if raw input
    is not retained safely.
5.  **Batch-only assumptions:** traditional daily loads may not meet
    near-real-time use cases.
6.  **Unclear ownership:** no one knows which dataset or metric is
    trusted.

Medallion Architecture addresses data organization and refinement. It
does not, by itself, solve governance, security, orchestration, data
contracts, or poor source-system design. Those must be engineered
separately.

## 1.4 Evolution toward the lakehouse

A simplified evolution:

``` mermaid
flowchart LR
    A[Operational databases] --> B[ETL and data warehouse]
    B --> C[Structured reporting]
    D[Files and object storage] --> E[Data lake]
    E --> F[Separate compute and formats]
    C --> G[Lakehouse]
    F --> G
    G --> H[Governed tables, BI, ML and applications]
```

A **data lake** stores large volumes of structured, semi-structured, and
unstructured data on scalable object storage. A **data warehouse**
provides structured, governed analytical models. A **lakehouse** aims to
combine flexible lake storage with reliable table management,
transactions, governance, and analytical performance.

Medallion Architecture is a way to organize data inside this broader
lakehouse approach. Delta Lake is one open table format that adds
transactional table capabilities to data lakes.

## 1.5 Real-world applications

-   Banks refine account, customer, loan, and transaction records before
    financial reporting.
-   E-commerce platforms combine clickstream, order, payment, and
    inventory data.
-   HR platforms create trusted employee and organization datasets.
-   Telecom companies combine network events, customer records, and
    usage data.
-   Healthcare analytics platforms standardize clinical and operational
    records under strict privacy controls.

## 1.6 Advantages and limitations

**Advantages**

-   Clear separation of raw, refined, and business-ready data.
-   Reusable cleansing and conformance logic.
-   Better traceability and reprocessing.
-   Multiple teams can consume consistent Silver and Gold products.
-   Supports batch and streaming patterns.
-   Encourages explicit quality checks and data ownership.

**Limitations and trade-offs**

-   More layers mean more storage, processing, metadata, and operational
    work.
-   Poorly designed pipelines can copy the same data unnecessarily.
-   Data can become stale if dependencies and refresh schedules are not
    managed.
-   A three-layer design can be excessive for a tiny, simple workload.
-   Bronze retention, privacy rules, and deletion requirements must be
    designed together.
-   "Gold" does not automatically mean correct; business definitions
    still need owners and tests.

------------------------------------------------------------------------

# 2. Overall Architecture

## 2.1 End-to-end architecture diagram

``` mermaid
flowchart TB
    subgraph SRC[Source systems]
      S1[(RDBMS / ERP / CRM)]
      S2[CSV / JSON / Parquet files]
      S3[Kafka / Event streams]
      S4[APIs / SaaS applications]
    end
    subgraph ING[Ingestion]
      I1[Batch ingestion]
      I2[Streaming / CDC ingestion]
      I3[File landing and schema capture]
    end
    subgraph LAKE[Lakehouse storage and processing]
      B[(BRONZE<br/>Raw + ingestion metadata)]
      SV[(SILVER<br/>Validated and conformed)]
      G[(GOLD<br/>Business data products)]
      Q[Quarantine / rejected records]
    end
    subgraph USE[Consumption]
      BI[BI dashboards and reports]
      SQL[SQL analytics]
      ML[Data science and ML]
      API[Applications and data sharing]
    end
    S1 --> I1
    S2 --> I1
    S3 --> I2
    S4 --> I1
    S1 --> I2
    I1 --> B
    I2 --> B
    I3 --> B
    B --> SV
    B --> Q
    SV --> Q
    SV --> G
    G --> BI
    G --> SQL
    G --> ML
    G --> API
```

**Figure 1.** Typical batch and streaming lakehouse flow. Quarantine is
a supporting pattern, not a mandatory fourth medallion layer.

## 2.2 Layer responsibilities

  -----------------------------------------------------------------------
  Layer             Main purpose      Typical data      Main consumers
                                      shape             
  ----------------- ----------------- ----------------- -----------------
  Bronze            Preserve source   Source-aligned,   Data engineers
                    input and         minimally         and ingestion
                    provenance        transformed       pipelines

  Silver            Establish         Typed,            Data engineers,
                    trusted, reusable deduplicated,     analysts, data
                    records           validated,        scientists
                                      conformed         

  Gold              Answer business   Facts,            BI, business
                    questions         dimensions,       analysts,
                                      aggregates, data  applications, ML
                                      marts             
  -----------------------------------------------------------------------

A common catalog layout is:

``` text
catalog
├── bronze
│   ├── employee_raw
│   └── department_raw
├── silver
│   ├── employee
│   └── department
└── gold
    ├── employee_department
    └── department_headcount
```

The catalog/schema arrangement is illustrative. A team may use separate
catalogs per environment or domain, and schemas per layer.

## 2.3 Data flow, step by step

1.  A source system creates or changes data.
2.  An ingestion process captures the data, ideally with source
    identity, ingestion time, batch ID, and source file or offset.
3.  Bronze persists the input with minimal alteration.
4.  Silver parses and casts fields, applies data-quality rules, resolves
    duplicates, standardizes values, and joins reference data where
    appropriate.
5.  Invalid records are retained in a quarantine or rejected-record
    dataset with reasons.
6.  Gold applies business rules, dimensional modeling, aggregations, and
    KPI definitions.
7.  BI tools, SQL users, applications, and ML workloads consume governed
    Gold products.

## 2.4 Batch, micro-batch, and streaming

-   **Batch:** process a bounded set of files or records on a schedule.
-   **Micro-batch:** process small groups of new events at short
    intervals.
-   **Streaming:** process continuously or near-continuously using a
    streaming engine and checkpoints.

The medallion layers do not dictate the ingestion mode. A Bronze table
can receive batch and streaming data; downstream layers can also be
incremental.

------------------------------------------------------------------------

# 3. Bronze Layer -- Raw Data

## 3.1 What is Bronze?

Bronze is the landing and historical preservation layer. Its goal is to
retain what the source delivered, with enough metadata to identify where
each record came from and when it was ingested.

Bronze should not become a place for extensive business logic. Light
parsing or format conversion may be necessary, but avoid silently
correcting or discarding source values.

## 3.2 Responsibilities

-   Ingest data from databases, files, APIs, message queues, and CDC
    feeds.
-   Preserve source fields and source-level semantics.
-   Add ingestion metadata.
-   Track batch IDs, file names, source offsets, and ingestion
    timestamps.
-   Retain bad or unexpected input for investigation.
-   Support replay and downstream rebuilds.
-   Record schema versions or source schema information where practical.

## 3.3 File formats

  -----------------------------------------------------------------------
  Format                  Characteristics         Common use
  ----------------------- ----------------------- -----------------------
  CSV                     Text rows, simple, weak Exports and small
                          type information        integrations

  JSON                    Nested and              APIs and event payloads
                          semi-structured         

  Parquet                 Columnar, compressed,   Analytics and
                          typed                   large-scale storage

  Avro                    Row-oriented binary     Event streaming and
                          with schema support     schema-based exchange
  -----------------------------------------------------------------------

Choose formats based on source compatibility, query patterns,
compression, schema needs, and interoperability. A source file can be
preserved in its original landing zone while Bronze is also stored as a
queryable table.

## 3.4 Schema handling

A source may add a column, change a field type, or send malformed
values. Decide explicitly how the ingestion pipeline reacts.

Common strategies:

-   Preserve raw payloads as strings, JSON, or binary when schema
    uncertainty is high.
-   Use an explicit schema for stable feeds.
-   Capture unexpected fields and schema versions.
-   Route corrupt records to a quarantine path.
-   Avoid automatic schema evolution without review for critical
    datasets.

## 3.5 Incremental ingestion

A robust incremental ingestion design needs a reliable cursor, such as:

-   Source change sequence / CDC log position.
-   Increasing event ID.
-   `updated_at` watermark with a defined overlap window.
-   Cloud file notification plus file identity.
-   Streaming checkpoint and source offset.

Do not rely only on a timestamp if records can arrive late or timestamps
can be edited. Use a stable tie-breaker and an overlap/reconciliation
strategy.

## 3.6 Audit columns

Recommended metadata fields:

  Column               Meaning
  -------------------- -------------------------------------------------
  `_ingested_at`       Timestamp when the pipeline ingested the record
  `_source_system`     Source application or database
  `_source_file`       Input file name, when applicable
  `_batch_id`          Unique ingestion run or batch identifier
  `_record_hash`       Optional hash used for change detection
  `_source_event_id`   Source event or CDC identifier
  `_schema_version`    Source schema version, if available

Keep source business timestamps separate from ingestion timestamps.

## 3.7 Duplicate and bad-record handling

Bronze may contain repeated deliveries. Do not delete records simply
because they look duplicated: repeated events may be legitimate, and the
same file may be delivered more than once. Preserve provenance and
define an idempotency key for downstream processing.

Bad records should remain observable. Depending on the risk and source,
keep the original payload, capture parsing errors, and write rejected
rows to a quarantine dataset. Avoid silently dropping records.

## 3.8 PySpark example: ingest CSV into Bronze

Example input `employees.csv`:

``` csv
employee_id,employee_name,department_id,salary,updated_at
101,Asha,10,75000,2026-12-17 10:00:00
102,Rahul,20,68000,2026-12-17 10:05:00
103,Meera,10,72000,2026-12-17 10:10:00
```

``` python
from pyspark.sql import functions as F

source_path = "/mnt/landing/employees/"
bronze_path = "/mnt/lake/bronze/employee"

raw_df = (
    spark.read
    .option("header", True)
    .option("inferSchema", False)  # Preserve source values as strings
    .csv(source_path)
)

bronze_df = (
    raw_df
    .withColumn("_ingested_at", F.current_timestamp())
    .withColumn("_source_system", F.lit("HR_SYSTEM"))
    .withColumn("_source_file", F.input_file_name())
    .withColumn("_batch_id", F.lit("employee_batch_20261218_001"))
)

(bronze_df.write
    .format("delta")
    .mode("append")
    .save(bronze_path))
```

The code uses Delta format, so it requires Delta Lake support in the
Spark environment. For a plain Apache Spark environment without Delta
Lake configured, replace `.format("delta")` with `.format("parquet")`.

**Illustrative Bronze output**

  ----------------------------------------------------------------------------
  employee_id   employee_name   department_id   salary       \_source_system
  ------------- --------------- --------------- ------------ -----------------
  101           Asha            10              75000        HR_SYSTEM

  102           Rahul           20              68000        HR_SYSTEM

  103           Meera           10              72000        HR_SYSTEM
  ----------------------------------------------------------------------------

The original business fields remain source-aligned; metadata is
appended.

## 3.9 Reading other formats

``` python
csv_df = spark.read.option("header", True).csv("/landing/file.csv")
json_df = spark.read.json("/landing/events.json")
parquet_df = spark.read.parquet("/landing/snapshot/")
```

For a stable source, provide an explicit schema instead of relying on
inference. For semi-structured data, preserve the raw payload before
flattening it in Silver.

------------------------------------------------------------------------

# 4. Silver Layer -- Cleaned and Transformed Data

## 4.1 What is Silver?

Silver is the trusted, detailed representation of source entities and
events. It applies technical and data-quality rules so that downstream
teams do not need to repeat basic cleanup.

Silver should normally retain row-level detail. Aggregated reporting
tables generally belong in Gold, although reusable intermediate
aggregates can be appropriate when they serve a well-defined engineering
purpose.

## 4.2 Common transformations

1.  Parse dates and timestamps.
2.  Convert data types safely.
3.  Trim whitespace and normalize case.
4.  Standardize codes and categories.
5.  Handle missing and invalid values.
6.  Deduplicate using a deterministic business rule.
7.  Validate keys and referential integrity.
8.  Join and conform data from multiple sources.
9.  Apply CDC and SCD logic where required.
10. Preserve rejected records and quality outcomes.

## 4.3 Sample data with quality problems

Employee source records:

  employee_id   employee_name   department_id     salary updated_at
  ------------- --------------- --------------- -------- ------------------
  101           `Asha`          10                 75000 2026-12-17 10:00
  102           Rahul           20                 68000 2026-12-17 10:05
  103           Meera           10                  NULL 2026-12-17 10:10
  102           Rahul Sharma    20                 70000 2026-12-18 09:00
  104           NULL            30                 -1000 2026-12-18 09:15

The two records for employee 102 represent updates. The later
`updated_at` is selected. Employee 104 has an invalid salary and missing
name; it should not silently become a valid employee record.

## 4.4 Clean, cast, and validate

``` python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

bronze_employee = spark.read.format("delta").load("/mnt/lake/bronze/employee")

typed_df = (
    bronze_employee
    .withColumn("employee_id", F.expr("try_cast(employee_id AS INT)"))
    .withColumn("department_id", F.expr("try_cast(department_id AS INT)"))
    .withColumn("salary", F.expr("try_cast(salary AS DECIMAL(12,2))"))
    .withColumn("employee_name", F.trim(F.col("employee_name")))
    .withColumn("updated_at", F.to_timestamp("updated_at", "yyyy-MM-dd HH:mm:ss"))
)

valid_condition = (
    F.col("employee_id").isNotNull()
    & F.col("employee_name").isNotNull()
    & (F.length("employee_name") > 0)
    & F.col("salary").isNotNull()
    & (F.col("salary") >= 0)
    & F.col("department_id").isNotNull()
)

valid_df = typed_df.filter(valid_condition)
rejected_df = (
    typed_df.filter(~valid_condition)
    .withColumn(
        "_reject_reason",
        F.concat_ws(
            "; ",
            F.when(F.col("employee_id").isNull(), F.lit("invalid employee_id")),
            F.when(F.col("employee_name").isNull(), F.lit("missing employee_name")),
            F.when(F.col("salary").isNull(), F.lit("invalid or missing salary")),
            F.when(F.col("salary") < 0, F.lit("negative salary")),
            F.when(F.col("department_id").isNull(), F.lit("missing department_id"))
        )
    )
)
```

`try_cast` is supported in current Spark SQL versions; confirm
availability in the runtime you use. On older versions, use a parsing
strategy appropriate to the data and capture conversion failures rather
than allowing silent data loss.

## 4.5 Deduplicate with a Window function

A common rule is: for each employee ID, retain the record with the
latest source update timestamp. A stable tie-breaker such as source
sequence or ingestion timestamp should be added if timestamps can tie.

``` python
dedupe_window = (
    Window
    .partitionBy("employee_id")
    .orderBy(
        F.col("updated_at").desc_nulls_last(),
        F.col("_ingested_at").desc()
    )
)

silver_employee = (
    valid_df
    .withColumn("_row_num", F.row_number().over(dedupe_window))
    .filter(F.col("_row_num") == 1)
    .drop("_row_num")
)
```

**Expected valid result (illustrative)**

    employee_id employee_name     department_id   salary
  ------------- --------------- --------------- --------
            101 Asha                         10    75000
            102 Rahul Sharma                 20    70000
            103 Meera                        10     NULL

If a missing salary is allowed by the business, keep it null and flag
it. If salary is mandatory, move that record to quarantine. Do not fill
a missing salary with zero unless zero has a valid business meaning.

## 4.6 NULL handling

Choose the rule by column meaning:

-   Required identifier: reject or quarantine.
-   Optional description: retain NULL.
-   Numeric measure: use a business-approved default only when
    justified.
-   Category: use a controlled "Unknown" member only if the data model
    defines it.
-   Date: do not invent a date to make a record pass validation.

Example:

``` python
silver_df = silver_df.fillna({"middle_name": "Not Provided"})
```

This is appropriate only if the downstream contract treats that text as
a display placeholder. Prefer NULL for analytical unknowns when
possible.

## 4.7 Join Employee and Department

Department sample:

    department_id department_name
  --------------- -----------------
               10 Engineering
               20 Finance
               30 Human Resources

``` python
department_df = (
    spark.read.format("delta")
    .load("/mnt/lake/bronze/department")
    .select(
        F.expr("try_cast(department_id AS INT)").alias("department_id"),
        F.trim("department_name").alias("department_name")
    )
    .dropDuplicates(["department_id"])
)

employee_department = (
    silver_employee.alias("e")
    .join(department_df.alias("d"), "department_id", "left")
    .withColumn(
        "department_name",
        F.coalesce(F.col("department_name"), F.lit("Unknown"))
    )
)
```

A left join retains employees even if a department reference is missing.
The pipeline should separately measure and report unmatched department
keys.

## 4.8 Data quality checks

Examples of quality rules:

  Rule                    Example test
  ----------------------- -------------------------------------------
  Unique key              One current row per employee ID
  Completeness            Employee ID and employee name are present
  Validity                Salary is non-negative
  Referential integrity   Department ID exists in department master
  Freshness               Latest update is within the agreed SLA
  Volume                  Daily row count is within expected bounds

Simple checks:

``` python
duplicate_keys = (
    silver_employee.groupBy("employee_id")
    .count()
    .filter(F.col("count") > 1)
)

invalid_salary_count = silver_employee.filter(
    F.col("salary") < 0
).count()

if duplicate_keys.limit(1).count() > 0:
    raise ValueError("Duplicate employee keys found")

if invalid_salary_count > 0:
    raise ValueError("Negative salary values found")
```

For large pipelines, use scalable metrics and aggregate checks rather
than collecting full datasets to the driver.

## 4.9 Slowly Changing Dimensions (SCD)

SCD patterns preserve changes in dimension attributes.

-   **Type 1:** overwrite the old attribute. No historical version is
    retained.
-   **Type 2:** close the previous version and insert a new version with
    effective dates and a current-row indicator.

A Type 2 dimension often contains:

``` text
employee_id
employee_name
department_id
effective_from
effective_to
is_current
```

Example: an employee moves from Finance to Engineering. Type 2 retains
both department assignments with their effective periods. See Section 7
for a Delta `MERGE` pattern.

## 4.10 Write Silver

``` python
(silver_employee.write
    .format("delta")
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .save("/mnt/lake/silver/employee"))
```

This overwrite example is suitable for a full rebuild of a small
learning dataset. Production incremental pipelines should use an
idempotent write strategy, such as a Delta `MERGE`, partition
replacement, or a supported incremental pipeline pattern. Avoid
overwriting a large production table on every run without a deliberate
reason.

------------------------------------------------------------------------

# 5. Gold Layer -- Business-Level Data

## 5.1 What is Gold?

Gold contains curated data products designed around business questions.
It may include dimensional models, reporting tables, KPI aggregates,
feature tables, and departmental data marts.

A Gold table should have a clear purpose, owner, refresh expectation,
metric definitions, and access policy.

## 5.2 Business transformations

Typical Gold operations:

-   Join trusted Silver entities.
-   Calculate business measures.
-   Aggregate by date, product, department, geography, or customer
    segment.
-   Create fact and dimension tables.
-   Apply approved KPI definitions.
-   Mask or exclude fields that consumers should not access.
-   Optimize for common query patterns.

## 5.3 Fact and dimension tables

A **fact table** stores measurable business events, such as
transactions, orders, payments, or employee snapshots. A **dimension
table** describes entities used to filter and group facts, such as
customer, product, department, or date.

Example star schema:

``` mermaid
flowchart TB
    F[(fact_employee_snapshot)]
    D1[(dim_employee)]
    D2[(dim_department)]
    D3[(dim_date)]
    D1 --> F
    D2 --> F
    D3 --> F
```

**Figure 2.** A simplified star schema. Dimension keys connect
descriptive entities to a measurable fact.

## 5.4 Create Gold department headcount and payroll

``` python
gold_department_summary = (
    employee_department
    .groupBy("department_id", "department_name")
    .agg(
        F.countDistinct("employee_id").alias("employee_count"),
        F.sum("salary").alias("total_salary"),
        F.avg("salary").alias("average_salary")
    )
    .withColumn("report_generated_at", F.current_timestamp())
)

(gold_department_summary.write
    .format("delta")
    .mode("overwrite")
    .save("/mnt/lake/gold/department_summary"))
```

**Illustrative output**

    department_id department_name     employee_count   total_salary
  --------------- ----------------- ---------------- --------------
               10 Engineering                      2         147000
               20 Finance                          1          70000

The sample assumes employee 103's salary is accepted as missing; Spark's
`sum` and `avg` ignore NULL values. The employee count still includes
that employee. If the business requires complete salary data, define a
separate payroll-eligible population and report the missing salary
count.

## 5.5 KPI design

A KPI is not merely a SQL expression. Define:

-   Business name and purpose.
-   Numerator and denominator.
-   Grain and time zone.
-   Inclusion and exclusion rules.
-   Treatment of late-arriving data.
-   Owner and approval process.
-   Refresh frequency and historical restatement policy.

Example: **Average salary by department** = sum of non-null salary
values divided by count of non-null salary values for employees in the
agreed population. This is not necessarily the same as payroll expense
per active employee.

## 5.6 Data marts

A data mart is a curated dataset for a domain or business function.

Examples:

-   HR mart: employee headcount, attrition, department structure.
-   Finance mart: balances, payments, revenue, expenses.
-   Sales mart: orders, revenue, customer cohorts.
-   Risk mart: loan applications, delinquency, risk segments.

A Gold layer can contain several data marts. Do not force every consumer
into one universal table.

------------------------------------------------------------------------

# 6. End-to-End Project -- Employee and Department

This project shows a complete learning pipeline. It assumes Spark has
been configured and that Delta Lake is available. Replace the paths with
storage locations appropriate to your environment.

## 6.1 Project layout

``` text
project/
├── landing/
│   ├── employees/
│   └── departments/
└── lake/
    ├── bronze/
    │   ├── employee/
    │   └── department/
    ├── silver/
    │   ├── employee/
    │   ├── department/
    │   └── employee_department/
    └── gold/
        ├── department_summary/
        └── employee_detail/
```

## 6.2 Sample source files

`employees.csv`

``` csv
employee_id,employee_name,department_id,salary,updated_at
101,Asha,10,75000,2026-12-17 10:00:00
102,Rahul,20,68000,2026-12-17 10:05:00
103,Meera,10,72000,2026-12-17 10:10:00
102,Rahul Sharma,20,70000,2026-12-18 09:00:00
104,,30,-1000,2026-12-18 09:15:00
```

`departments.csv`

``` csv
department_id,department_name
10,Engineering
20,Finance
30,Human Resources
```

## 6.3 Common setup

``` python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

BASE = "/mnt/lake"

EMPLOYEE_LANDING = "/mnt/landing/employees/"
DEPARTMENT_LANDING = "/mnt/landing/departments/"

BRONZE_EMPLOYEE = f"{BASE}/bronze/employee"
BRONZE_DEPARTMENT = f"{BASE}/bronze/department"

SILVER_EMPLOYEE = f"{BASE}/silver/employee"
SILVER_DEPARTMENT = f"{BASE}/silver/department"
SILVER_EMPLOYEE_DEPARTMENT = f"{BASE}/silver/employee_department"

GOLD_DEPARTMENT_SUMMARY = f"{BASE}/gold/department_summary"
GOLD_EMPLOYEE_DETAIL = f"{BASE}/gold/employee_detail"
```

## 6.4 Stage 1 -- Ingest into Bronze

``` python
def ingest_csv_to_bronze(source_path, target_path, source_name, batch_id):
    source_df = (
        spark.read
        .option("header", True)
        .option("inferSchema", False)
        .csv(source_path)
    )

    bronze_df = (
        source_df
        .withColumn("_ingested_at", F.current_timestamp())
        .withColumn("_source_system", F.lit(source_name))
        .withColumn("_source_file", F.input_file_name())
        .withColumn("_batch_id", F.lit(batch_id))
    )

    (bronze_df.write
        .format("delta")
        .mode("append")
        .save(target_path))

ingest_csv_to_bronze(
    EMPLOYEE_LANDING,
    BRONZE_EMPLOYEE,
    "HR_SYSTEM",
    "employee_20261218_001"
)

ingest_csv_to_bronze(
    DEPARTMENT_LANDING,
    BRONZE_DEPARTMENT,
    "HR_SYSTEM",
    "department_20261218_001"
)
```

For repeatable production ingestion, maintain a processed-file registry
or source cursor and ensure a rerun does not append the same batch
twice. A fixed batch ID is shown only to make the example readable.

## 6.5 Stage 2 -- Read Bronze and standardize types

``` python
employee_raw = spark.read.format("delta").load(BRONZE_EMPLOYEE)
department_raw = spark.read.format("delta").load(BRONZE_DEPARTMENT)

employee_typed = (
    employee_raw
    .withColumn("employee_id", F.expr("try_cast(employee_id AS INT)"))
    .withColumn("department_id", F.expr("try_cast(department_id AS INT)"))
    .withColumn("salary", F.expr("try_cast(salary AS DECIMAL(12,2))"))
    .withColumn("employee_name", F.trim("employee_name"))
    .withColumn("updated_at", F.to_timestamp("updated_at", "yyyy-MM-dd HH:mm:ss"))
)

department_typed = (
    department_raw
    .withColumn("department_id", F.expr("try_cast(department_id AS INT)"))
    .withColumn("department_name", F.trim("department_name"))
)
```

## 6.6 Stage 3 -- Split valid and rejected employees

``` python
employee_valid_condition = (
    F.col("employee_id").isNotNull()
    & F.col("employee_name").isNotNull()
    & (F.length(F.col("employee_name")) > 0)
    & F.col("department_id").isNotNull()
    & F.col("salary").isNotNull()
    & (F.col("salary") >= 0)
    & F.col("updated_at").isNotNull()
)

employee_valid = employee_typed.filter(employee_valid_condition)

employee_rejected = (
    employee_typed
    .filter(~employee_valid_condition)
    .withColumn(
        "_reject_reason",
        F.concat_ws(
            "; ",
            F.when(F.col("employee_id").isNull(), "invalid employee_id"),
            F.when(F.col("employee_name").isNull() | (F.length("employee_name") == 0),
                   "missing employee_name"),
            F.when(F.col("department_id").isNull(), "invalid department_id"),
            F.when(F.col("salary").isNull(), "invalid salary"),
            F.when(F.col("salary") < 0, "negative salary"),
            F.when(F.col("updated_at").isNull(), "invalid updated_at")
        )
    )
)

(employee_rejected.write
    .format("delta")
    .mode("append")
    .save(f"{BASE}/quarantine/employee"))
```

This example treats salary as mandatory. If the business permits missing
salary, remove that condition and retain a quality flag instead.

## 6.7 Stage 4 -- Deduplicate employee records

``` python
employee_window = (
    Window
    .partitionBy("employee_id")
    .orderBy(
        F.col("updated_at").desc(),
        F.col("_ingested_at").desc()
    )
)

silver_employee = (
    employee_valid
    .withColumn("_rn", F.row_number().over(employee_window))
    .filter(F.col("_rn") == 1)
    .drop("_rn")
)

(silver_employee.write
    .format("delta")
    .mode("overwrite")
    .save(SILVER_EMPLOYEE))
```

The latest update for employee 102 wins. In production, include a stable
source sequence or event ID as a final sort key if two updates can share
the same timestamp.

## 6.8 Stage 5 -- Clean Department

``` python
silver_department = (
    department_typed
    .filter(
        F.col("department_id").isNotNull()
        & F.col("department_name").isNotNull()
        & (F.length("department_name") > 0)
    )
    .dropDuplicates(["department_id"])
)

(silver_department.write
    .format("delta")
    .mode("overwrite")
    .save(SILVER_DEPARTMENT))
```

`dropDuplicates` is safe here only if each department ID is expected to
have one authoritative row. If multiple department versions are
possible, use a deterministic ordering rule as with employees.

## 6.9 Stage 6 -- Join Employee and Department

``` python
employee_silver = spark.read.format("delta").load(SILVER_EMPLOYEE)
department_silver = spark.read.format("delta").load(SILVER_DEPARTMENT)

employee_department_silver = (
    employee_silver.alias("e")
    .join(department_silver.alias("d"), "department_id", "left")
    .select(
        "employee_id",
        "employee_name",
        "department_id",
        "department_name",
        "salary",
        "updated_at",
        "_ingested_at"
    )
    .withColumn(
        "department_name",
        F.coalesce("department_name", F.lit("Unknown"))
    )
)

(employee_department_silver.write
    .format("delta")
    .mode("overwrite")
    .save(SILVER_EMPLOYEE_DEPARTMENT))
```

## 6.10 Stage 7 -- Create Gold datasets

``` python
employee_department = spark.read.format("delta").load(
    SILVER_EMPLOYEE_DEPARTMENT
)

gold_employee_detail = employee_department.select(
    "employee_id",
    "employee_name",
    "department_id",
    "department_name",
    "salary"
)

gold_department_summary = (
    employee_department
    .groupBy("department_id", "department_name")
    .agg(
        F.countDistinct("employee_id").alias("employee_count"),
        F.sum("salary").alias("total_salary"),
        F.avg("salary").alias("average_salary")
    )
    .withColumn("as_of_date", F.current_date())
)

(gold_employee_detail.write
    .format("delta")
    .mode("overwrite")
    .save(GOLD_EMPLOYEE_DETAIL))

(gold_department_summary.write
    .format("delta")
    .mode("overwrite")
    .save(GOLD_DEPARTMENT_SUMMARY))
```

## 6.11 Stage 8 -- Validate outputs

``` python
assert employee_department.filter(
    F.col("employee_id").isNull()
).count() == 0

assert employee_department.groupBy("employee_id").count().filter(
    F.col("count") > 1
).count() == 0

assert gold_department_summary.filter(
    F.col("employee_count") < 0
).count() == 0

gold_department_summary.orderBy("department_id").show(truncate=False)
```

Expected output for the sample after rejecting employee 104:

    department_id department_name     employee_count   total_salary
  --------------- ----------------- ---------------- --------------
               10 Engineering                      2         147000
               20 Finance                          1          70000

## 6.12 Stage 9 -- Consume Gold

A BI tool can connect through a SQL endpoint/warehouse or a supported
connector and query the published Gold table. Example SQL:

``` sql
SELECT
    department_name,
    employee_count,
    total_salary,
    average_salary
FROM gold.department_summary
ORDER BY department_name;
```

The exact table registration and connection method depend on the
platform. In Databricks, register the Delta data as a Unity Catalog
table and grant the reporting group `SELECT` access. Do not expose
Bronze broadly to dashboard users unless there is a specific governed
use case.

## 6.13 Production considerations missing from a classroom example

Before promoting this pipeline, add:

-   A unique run ID and idempotent ingestion.
-   A reliable source watermark or CDC position.
-   Explicit schemas and schema-change policy.
-   A deterministic deduplication tie-breaker.
-   Data-quality metrics and alert thresholds.
-   A retry and recovery strategy.
-   Table ownership, access controls, retention, and deletion policies.
-   Incremental Silver and Gold writes rather than full overwrite where
    data volume requires it.
-   Automated tests, deployment configuration, and environment
    separation.
-   Monitoring for freshness, volume, failures, and cost.

------------------------------------------------------------------------

# 7. Advanced Concepts

## 7.1 Delta Lake integration

Delta Lake is an open-source storage layer that adds table management
and transactional capabilities to data stored in a data lake. It
supports batch and streaming workloads, schema controls, version
history, and row-level operations such as `MERGE`, depending on the
runtime and feature configuration.

A Delta table typically consists of data files and a transaction log.
Readers use the log to determine a consistent table version.

## 7.2 ACID transactions

-   **Atomicity:** a committed table operation is all-or-nothing.
-   **Consistency:** transactions preserve table-level rules and
    supported constraints.
-   **Isolation:** concurrent operations follow the table format's
    isolation semantics.
-   **Durability:** committed changes persist in storage.

ACID transactions are a table-level property. They do not automatically
make an entire multi-table pipeline one atomic transaction. If Silver
succeeds and Gold fails, orchestration and retry logic must handle that
state.

## 7.3 Schema enforcement and schema evolution

-   **Schema enforcement** rejects writes that do not conform to the
    table schema, subject to supported casting and configuration.
-   **Schema evolution** allows approved schema changes, such as adding
    a column, under controlled conditions.

Do not enable broad automatic evolution as a substitute for
source-contract management. Review breaking changes, renamed fields,
type widening, and downstream consumers.

Example Delta write with schema merge (feature/configuration support
varies):

``` python
(df.write
   .format("delta")
   .mode("append")
   .option("mergeSchema", "true")
   .save("/mnt/lake/silver/example"))
```

Use schema evolution only when the change is expected and compatible.

## 7.4 Time Travel

Delta tables maintain versions in the transaction log. Time Travel can
query an earlier version while the required log and data files remain
available.

``` python
history_df = spark.sql("DESCRIBE HISTORY delta.`/mnt/lake/silver/employee`")

old_version_df = (
    spark.read.format("delta")
    .option("versionAsOf", 3)
    .load("/mnt/lake/silver/employee")
)
```

Time Travel is not a permanent backup. `VACUUM`, retention settings, and
storage lifecycle policies can remove files needed by older versions.
Use independent backup and disaster-recovery policies for critical data.

## 7.5 MERGE INTO for upserts

A `MERGE` applies inserts and updates based on a match condition. It is
commonly used for CDC and incremental processing.

``` sql
MERGE INTO silver.employee AS target
USING staging.employee_updates AS source
ON target.employee_id = source.employee_id
WHEN MATCHED AND source.updated_at > target.updated_at THEN
  UPDATE SET
    target.employee_name = source.employee_name,
    target.department_id = source.department_id,
    target.salary = source.salary,
    target.updated_at = source.updated_at
WHEN NOT MATCHED THEN
  INSERT (
    employee_id, employee_name, department_id, salary, updated_at
  )
  VALUES (
    source.employee_id, source.employee_name, source.department_id,
    source.salary, source.updated_at
  );
```

Before running a merge, ensure the source has at most one applicable row
per target key. Multiple source matches can make an update ambiguous or
fail.

## 7.6 Incremental processing

Incremental processing reads and transforms only new or changed records.
Common mechanisms:

-   Watermark column.
-   CDC sequence / log offset.
-   File arrival tracking.
-   Streaming checkpoints.
-   Delta Change Data Feed (where enabled and supported).

A watermark design should account for late-arriving data. One common
approach is to re-read a bounded overlap window and make writes
idempotent using keys and source versions.

## 7.7 Change Data Capture (CDC)

CDC captures inserts, updates, and deletes from a source. A CDC record
may include:

``` text
business_key
operation       # INSERT / UPDATE / DELETE
source_sequence
commit_timestamp
before_image
after_image
```

Apply events in source order. Preserve delete events so downstream
tables can remove or mark deleted records. Do not assume ingestion
timestamp is equivalent to source commit order.

## 7.8 SCD Type 1

Type 1 keeps only the latest attribute values. It is useful when history
is not required, such as correcting a misspelled department description.

``` sql
MERGE INTO silver.department AS t
USING staging.department AS s
ON t.department_id = s.department_id
WHEN MATCHED THEN UPDATE SET
  t.department_name = s.department_name
WHEN NOT MATCHED THEN INSERT *
```

Use explicit column lists in production to avoid accidental
schema-dependent writes.

## 7.9 SCD Type 2

Type 2 preserves history by expiring the old current row and inserting a
new version.

Typical columns:

-   `employee_id` -- business key.
-   `employee_sk` -- surrogate key.
-   `effective_from` and `effective_to`.
-   `is_current`.
-   Tracked descriptive attributes.

A common two-step pattern is to identify changed keys, expire current
records, and insert new versions. The exact implementation must also
handle unchanged rows, late-arriving changes, duplicate CDC events, and
concurrent runs.

Illustrative SQL for a prepared change set:

``` sql
-- Step A: expire the current version for changed business keys.
MERGE INTO dim_employee AS t
USING changed_employee_keys AS s
ON t.employee_id = s.employee_id AND t.is_current = true
WHEN MATCHED THEN UPDATE SET
  t.effective_to = s.change_timestamp,
  t.is_current = false;

-- Step B: insert the new current versions.
INSERT INTO dim_employee (
  employee_sk, employee_id, employee_name, department_id,
  effective_from, effective_to, is_current
)
SELECT
  next_surrogate_key,
  employee_id,
  employee_name,
  department_id,
  change_timestamp,
  TIMESTAMP '9999-12-31 00:00:00',
  true
FROM changed_employee_rows;
```

This is a conceptual pattern, not a complete concurrency-safe
key-generation implementation. Generate surrogate keys using a governed
method and make the process restart-safe.

## 7.10 Partitioning and optimization

Partition only when it helps prune large scans and the partition column
has suitable cardinality and query usage. Common candidates include
event date or business date. Avoid partitioning by high-cardinality IDs
such as customer ID or employee ID.

Performance checklist:

-   Store analytical data in columnar formats such as Parquet or Delta.
-   Filter early where it reduces data scanned.
-   Select only required columns.
-   Avoid unnecessary shuffles and wide joins.
-   Broadcast genuinely small dimension tables when appropriate.
-   Inspect the Spark execution plan.
-   Avoid thousands of tiny files.
-   Compact files using platform-supported operations.
-   Use clustering/data skipping features where supported.
-   Measure before and after changes.

Example:

``` python
large_df = spark.read.format("delta").load("/mnt/lake/silver/transactions")

result = (
    large_df
    .filter(F.col("transaction_date") >= F.lit("2026-12-01"))
    .select("transaction_id", "customer_id", "amount", "transaction_date")
)

result.explain("formatted")
```

Delta optimization syntax differs by platform and runtime. In Databricks
SQL, for example:

``` sql
OPTIMIZE silver.transactions;
```

Do not run compaction blindly on every table or after every tiny batch.

## 7.11 Data quality framework

A production quality framework should provide:

1.  Rule definitions with owners and severity.
2.  Row-level outcomes: pass, fail, quarantine, or approved exception.
3.  Metrics by pipeline run and source.
4.  Thresholds and alerting.
5.  Historical trend tracking.
6.  Reprocessing and remediation workflow.

Example rule catalogue:

  -----------------------------------------------------------------------
  Rule ID           Dataset           Rule              Severity
  ----------------- ----------------- ----------------- -----------------
  EMP-001           employee          employee_id is    Critical
                                      not null          

  EMP-002           employee          employee_id       Critical
                                      unique among      
                                      current rows      

  EMP-003           employee          salary \>= 0 when High
                                      present           

  EMP-004           employee          department_id     Medium
                                      resolves to       
                                      department master 
  -----------------------------------------------------------------------

## 7.12 Reprocessing and recovery

A good design makes it possible to rebuild downstream layers from a
known Bronze state.

-   Keep source batch IDs and ingestion boundaries.
-   Make transformations deterministic where possible.
-   Version code and configuration.
-   Reprocess a bounded date or batch range.
-   Write outputs idempotently.
-   Validate row counts and key metrics before publishing.
-   Publish Gold only after required upstream checks pass.
-   Document rollback and backfill procedures.

## 7.13 Orchestration

Orchestration coordinates dependencies, retries, schedules, parameters,
alerts, and operational state.

Example DAG:

``` mermaid
flowchart TD
    A[Ingest employee and department] --> B[Validate Bronze]
    B --> C[Build Silver employee]
    B --> D[Build Silver department]
    C --> E[Build employee-department]
    D --> E
    E --> F[Build Gold aggregates]
    F --> G[Quality gate]
    G --> H[Publish / refresh BI]
```

Use tools such as Apache Airflow, cloud-native workflow services,
Databricks Workflows, or managed declarative pipelines according to the
platform. Orchestration should make dependencies and failure states
visible; it should not hide data-quality failures.

------------------------------------------------------------------------

# 8. Medallion Architecture in Databricks

## 8.1 General pattern vs Databricks implementation

  -----------------------------------------------------------------------
  Concept                 General Medallion       Databricks example
                          Architecture            
  ----------------------- ----------------------- -----------------------
  Storage                 Object storage and      Cloud object storage
                          table format            with Delta tables

  Compute                 Spark or another        Databricks Runtime /
                          distributed engine      serverless compute

  Governance              Catalog, permissions,   Unity Catalog
                          lineage                 

  Development             SQL, Python, notebooks, Databricks notebooks
                          jobs                    and repos

  Orchestration           Scheduler or workflow   Databricks Workflows /
                          engine                  Lakeflow

  Data quality            Tests and validation    Pipeline expectations
                          rules                   and other quality
                                                  tooling

  Consumption             BI, SQL, ML, APIs       Databricks SQL, BI
                                                  connectors, ML
                                                  workloads
  -----------------------------------------------------------------------

Databricks is a platform that can implement the pattern. Medallion
Architecture itself is not a Databricks-only feature.

## 8.2 Databricks Lakehouse

The Databricks Lakehouse combines cloud object storage with table
management, distributed processing, SQL analytics, and governance
capabilities. Bronze, Silver, and Gold are commonly represented as Delta
tables, though the physical design depends on the workload and platform
capabilities.

## 8.3 Delta tables

A Delta table is a table backed by data files and a transaction log. It
supports operations such as transactional writes, schema controls,
history, and merge operations. Feature availability depends on Delta
version and runtime.

## 8.4 Unity Catalog

Unity Catalog is Databricks' governance layer for data and AI assets. It
provides a securable hierarchy, permissions, discovery, and lineage
capabilities.

Typical hierarchy:

``` text
Metastore
└── Catalog
    └── Schema
        └── Table / View / Volume / Function
```

A practical naming layout:

``` text
prod.bronze.employee_raw
prod.silver.employee
prod.gold.hr_department_summary
```

Catalogs can represent environments, business domains, or governance
boundaries. Schemas can represent layers or subject areas. Choose one
convention and document it.

## 8.5 Managed vs external tables

-   **Managed table:** the platform manages table storage lifecycle and
    metadata according to its rules.
-   **External table:** the data files live at a specified external
    location, while the catalog registers metadata and access.

Choose based on ownership, lifecycle, interoperability, and storage
requirements. Do not assume dropping a table has identical consequences
for managed and external tables; understand the platform's exact
behavior and permissions before production operations.

## 8.6 Notebooks and Workflows

Notebooks are useful for development, exploration, and modular
transformation code. Workflows/jobs coordinate tasks, parameters,
dependencies, schedules, retries, and notifications.

A production pipeline should separate reusable transformation logic from
environment-specific configuration. Promote code through development,
test, and production environments using version control and deployment
automation.

## 8.7 Example Unity Catalog table creation

``` sql
CREATE CATALOG IF NOT EXISTS prod;
CREATE SCHEMA IF NOT EXISTS prod.bronze;
CREATE SCHEMA IF NOT EXISTS prod.silver;
CREATE SCHEMA IF NOT EXISTS prod.gold;
```

Register or create tables using approved storage and governance
conventions. Example from a DataFrame:

``` python
(silver_employee.write
    .format("delta")
    .mode("overwrite")
    .saveAsTable("prod.silver.employee"))
```

For an existing production table, prefer controlled incremental
operations rather than unconditional overwrite.

## 8.8 Production implementation checklist

-   Unity Catalog metastore and storage credentials configured.
-   Separate development, test, and production environments.
-   Least-privilege access at catalog/schema/table level.
-   Clear table owners and descriptions.
-   Data lineage and audit requirements addressed.
-   Ingestion, transformation, and publishing workflows monitored.
-   Secrets stored in approved secret-management services.
-   Cluster/compute policies and budgets configured.
-   Retention, deletion, backup, and recovery policies documented.
-   CI/CD and automated tests in place.

------------------------------------------------------------------------

# 9. Real-World Industry Scenarios

Each scenario uses the same principle: retain source evidence in Bronze,
create trustworthy records in Silver, and publish business-specific
products in Gold.

  ------------------------------------------------------------------------------
              \# Scenario       Bronze         Silver            Gold
  -------------- -------------- -------------- ----------------- ---------------
               1 Banking        Raw            Standardized      Daily balances,
                 transactions   core-banking   accounts,         transaction
                                events,        validated         summaries,
                                payment files, amounts,          branch KPIs
                                CDC            deduplicated      
                                               transaction IDs,  
                                               reversal handling 

               2 Customer 360   CRM, mobile    Identity          Customer 360
                                app, web,      resolution,       profile,
                                support, and   normalized        lifetime value,
                                billing feeds  contact details,  segment and
                                               consent status,   engagement
                                               mastered customer metrics
                                               record            

               3 E-commerce     Orders, carts, Valid order       Revenue by
                 orders         payments,      states,           product, order
                                shipment       deduplicated      funnel,
                                events         events, currency  delivery SLA
                                               normalization,    
                                               order-line model  

               4 Employee       HRMS exports,  Employee          Headcount,
                 master         payroll,       identity,         payroll
                                attendance,    validated         summaries,
                                org changes    department        attrition and
                                               references, SCD   hiring metrics
                                               history           

               5 Financial      Ledger         Standardized      Trial balance,
                 reporting      entries,       account codes,    P&L, balance
                                invoices, bank reconciled        sheet support
                                statements     entries, fiscal   tables
                                               calendar mapping  

               6 Loan           Application    Validated         Approval rate,
                 processing     events, bureau application       turnaround
                                responses,     lifecycle,        time,
                                document       applicant         delinquency
                                metadata       matching,         cohort
                                               decision status   

               7 Fraud          Payment        Event-time        Risk features,
                 detection      events, device normalization,    alert queues,
                                events, login  customer/device   fraud
                                activity       joins,            monitoring
                                               deduplicated      aggregates
                                               signals           

               8 Inventory      Warehouse      SKU               Inventory
                 management     stock,         normalization,    aging, stockout
                                purchase       location mapping, risk,
                                orders, sales  stock movement    replenishment
                                and returns    ledger            metrics

               9 Customer       Web/app        Sessionization,   Conversion
                 analytics      events,        bot filtering,    funnel, cohort
                                campaign       identity mapping, retention,
                                events, CRM    event taxonomy    campaign
                                records                          performance

              10 Daily          Daily files or Watermark-based   Daily KPI
                 incremental    CDC changes    processing,       snapshot and
                 pipeline       with batch     late-data         trend tables
                                metadata       handling, merge   
                                               by business key   

              11 Telecom usage  Call detail    Validated event   Usage by plan,
                                records,       durations,        churn
                                network        subscriber        indicators,
                                events,        mapping, roaming  network quality
                                subscriber     normalization     
                                changes                          

              12 Healthcare     Appointment,   Standardized      Operational
                 operations     claims, and    codes, duplicate  utilization and
                                operational    claim checks,     approved
                                feeds          privacy controls  quality
                                                                 dashboards
  ------------------------------------------------------------------------------

## 9.1 Scenario: banking transaction processing

**Bronze:** ingest transaction events with source transaction ID,
account key, event timestamp, source sequence, and ingestion metadata.
Preserve reversals and raw status codes.

**Silver:** validate account references, amount and currency, normalize
timestamps, deduplicate by source event identity, and model reversals
explicitly. Reconcile source counts and totals.

**Gold:** publish daily transaction volume, net movement, channel
performance, and account-level summaries. Restrict access to sensitive
customer and account data.

## 9.2 Scenario: Customer 360

**Bronze:** capture CRM, web, mobile, support, and billing records
independently.

**Silver:** standardize email and phone formats, resolve identities
using approved matching rules, preserve consent and source lineage, and
flag ambiguous matches.

**Gold:** publish a customer profile and audience segments. Enforce
purpose-based access and consent rules before exposing personal data.

## 9.3 Scenario: fraud analytics

**Bronze:** retain raw payment, device, login, and network events.

**Silver:** normalize event time, deduplicate events, enrich with
customer and device context, and manage late-arriving events.

**Gold:** produce risk features, alert queues, and monitoring
aggregates. A real-time decision system may need a streaming serving
layer in addition to analytical Gold tables.

------------------------------------------------------------------------

# 10. Interview Preparation

## 10.1 Thirty theoretical interview questions and answers

**1. What is Medallion Architecture?**\
A layered lakehouse design that refines data through Bronze (raw),
Silver (cleaned and conformed), and Gold (business-ready) layers.

**2. Is Medallion Architecture specific to Databricks?**\
No. Databricks popularized and documents the pattern, but it is a
logical design that can be implemented on other platforms.

**3. What is the main purpose of Bronze?**\
To retain source data with provenance and enough history to support
audit, troubleshooting, and downstream reprocessing.

**4. Should we clean data in Bronze?**\
Keep transformations minimal. Capture metadata and perform necessary
parsing, but avoid business cleanup that destroys source fidelity.

**5. What belongs in Silver?**\
Validated, typed, standardized, deduplicated, and conformed detailed
records.

**6. What belongs in Gold?**\
Business-ready data products such as facts, dimensions, data marts,
aggregates, and KPIs.

**7. Why not build reports directly on Bronze?**\
Bronze may contain duplicates, inconsistent types, malformed values, and
source-specific semantics. It is usually not a trusted reporting
contract.

**8. Can Silver contain aggregated data?**\
It can when there is a clear reusable engineering purpose, but
business-facing aggregates are generally published in Gold.

**9. What is a lakehouse?**\
An architecture that combines data-lake flexibility with table
reliability, governance, and analytical capabilities commonly associated
with warehouses.

**10. What is Delta Lake?**\
An open-source storage layer that adds transactional table capabilities,
schema controls, version history, and merge operations to data lakes.

**11. What are ACID transactions?**\
Atomicity, Consistency, Isolation, and Durability---properties that help
ensure reliable table operations.

**12. What is schema enforcement?**\
A control that validates incoming writes against the target table schema
and rejects incompatible data.

**13. What is schema evolution?**\
A controlled process that allows compatible schema changes, such as
adding fields, to be incorporated into a table.

**14. What is Time Travel?**\
The ability to query a previous table version while the required
transaction log and data files are retained.

**15. What is MERGE INTO?**\
A table operation that applies inserts, updates, and sometimes deletes
based on a match condition; often used for upserts and CDC.

**16. What is CDC?**\
Change Data Capture records source inserts, updates, and deletes so
downstream systems can process changes incrementally.

**17. What is a watermark?**\
A progress marker, often a timestamp or sequence, used to identify which
source records have already been processed.

**18. Why can timestamp-only incremental loads miss data?**\
Late-arriving records, timestamp corrections, ties, and clock issues can
cause gaps. Use source sequence, overlap windows, and reconciliation.

**19. What is deduplication?**\
Applying a defined key and precedence rule to identify multiple
representations of the same logical record and retain or reconcile the
correct one.

**20. Why use Window functions for deduplication?**\
They allow records to be ranked within a business key group using
deterministic ordering rules.

**21. What is SCD Type 1?**\
It overwrites an attribute with its latest value and does not preserve
prior versions.

**22. What is SCD Type 2?**\
It creates a new dimension version and preserves prior values with
effective dates and a current-row indicator.

**23. What is a fact table?**\
A table containing measurable business events or snapshots at a defined
grain.

**24. What is a dimension table?**\
A descriptive table used to provide context for filtering and grouping
facts.

**25. What is a star schema?**\
A dimensional model with a central fact table linked to descriptive
dimension tables.

**26. What is a data mart?**\
A curated dataset designed for a business domain or analytical purpose,
such as HR or Finance.

**27. How do you handle bad records?**\
Capture them with a rejection reason in quarantine, monitor their
volume, and provide a controlled remediation and replay path.

**28. Why is idempotency important?**\
It ensures rerunning a batch or task does not create duplicate or
inconsistent results.

**29. How do you optimize a large Spark pipeline?**\
Reduce scanned data, select needed columns, manage shuffles and skew,
use appropriate joins, avoid small files, inspect execution plans, and
measure changes.

**30. What is Unity Catalog?**\
Databricks' governance solution for managing data and AI assets,
permissions, discovery, and lineage.

## 10.2 Twenty scenario-based questions with solutions

### Scenario 1 -- Duplicate employee records

**Question:** Employee data contains multiple rows for the same employee
ID. Keep the latest update.

**Solution:** Partition by employee ID and order by source update
timestamp plus a stable tie-breaker.

``` python
w = Window.partitionBy("employee_id").orderBy(
    F.col("updated_at").desc(),
    F.col("_ingested_at").desc()
)
latest = (df.withColumn("rn", F.row_number().over(w))
            .filter("rn = 1").drop("rn"))
```

### Scenario 2 -- Missing employee salary

**Question:** Salary is NULL. What should the pipeline do?

**Solution:** Follow the data contract. If salary is mandatory,
quarantine the row. If optional, retain NULL and publish a completeness
metric. Do not assume zero is correct.

### Scenario 3 -- New source column

**Question:** The source adds `employment_type`. How do you handle it?

**Solution:** Capture the new field in Bronze, review the contract,
update the Silver schema and tests, then enable controlled schema
evolution if compatible. Check downstream Gold consumers.

### Scenario 4 -- Late-arriving transaction

**Question:** A transaction arrives two days late.

**Solution:** Use event time separately from ingestion time. Reprocess
an overlap window or consume CDC offsets, make writes idempotent, and
restate affected Gold aggregates.

### Scenario 5 -- Department ID has no match

**Question:** Employee references a department absent from the
department master.

**Solution:** Keep the employee in Silver if valid, mark the unmatched
reference, route it for remediation, and use a governed Unknown member
in Gold only if the business model permits it.

### Scenario 6 -- Pipeline rerun creates duplicates

**Question:** A failed job is restarted and appends the same batch
again.

**Solution:** Use batch/file identity or source offsets, maintain a
processing ledger, and write with an idempotent merge or deduplication
key.

### Scenario 7 -- Source sends a delete

**Question:** A customer is deleted in the source.

**Solution:** Capture the CDC delete event. Apply the agreed deletion
policy downstream---physical delete, soft delete, or restricted
retention---while meeting legal and audit requirements.

### Scenario 8 -- One department has millions of employees

**Question:** A join or aggregation is slow due to skew.

**Solution:** Inspect the execution plan and key distribution. Consider
skew handling, salting where justified, adaptive query execution, and
pre-aggregation. Do not salt blindly.

### Scenario 9 -- Gold report is incorrect

**Question:** A KPI changed after a code deployment.

**Solution:** Compare input versions, transformation code, row counts,
and metric definitions. Rebuild from Bronze or a known Silver snapshot,
validate, then republish.

### Scenario 10 -- Finance and HR define headcount differently

**Question:** Two dashboards show different employee counts.

**Solution:** Define the population, status rules, effective date, and
grain with business owners. Publish separate named metrics if
definitions genuinely differ; do not hide the difference.

### Scenario 11 -- Duplicate CDC events

**Question:** The source emits the same change event twice.

**Solution:** Use a stable event ID or source sequence and make
processing idempotent. Keep the raw duplicate evidence in Bronze and
deduplicate in Silver.

### Scenario 12 -- Out-of-order updates

**Question:** An older update arrives after a newer update.

**Solution:** Compare source version/sequence or source update
timestamp, not arrival order alone. Ignore stale updates for
current-state tables while preserving event history if required.

### Scenario 13 -- Need historical department assignment

**Question:** Employee department changes and historical reports must
show the old department.

**Solution:** Implement SCD Type 2 with effective dates and a
current-row indicator, then join facts to the dimension version valid at
the fact timestamp.

### Scenario 14 -- Small dimension joined to a large fact

**Question:** How can the join be optimized?

**Solution:** If the dimension is genuinely small enough for executor
memory, use a broadcast join and validate the plan. Otherwise use normal
join strategies and optimize data layout.

### Scenario 15 -- Too many small files

**Question:** Query performance degrades after frequent tiny streaming
writes.

**Solution:** Use supported compaction/optimization, tune trigger and
output sizing, and avoid creating excessive partitions. Balance
freshness with file size.

### Scenario 16 -- Need to audit yesterday's output

**Question:** How do you inspect a prior Delta version?

**Solution:** Use table history and query by version or timestamp,
provided retention has not removed required files. For long-term audit,
keep separate immutable snapshots or backups as required.

### Scenario 17 -- PII should not be visible to analysts

**Question:** How should the layers be secured?

**Solution:** Classify sensitive columns, apply least-privilege
permissions, use masking or approved views, restrict Bronze access, and
audit access. Governance must cover copies and exports too.

### Scenario 18 -- Gold refresh failed but Silver succeeded

**Question:** Should Bronze ingestion be rolled back?

**Solution:** Usually no. Keep the successful upstream state, mark Gold
as failed, retry the Gold task after fixing the issue, and publish only
after quality gates pass.

### Scenario 19 -- Source changes date format

**Question:** Dates switch from `yyyy-MM-dd` to `dd/MM/yyyy`.

**Solution:** Detect the schema/format change, parse using explicit
supported formats, flag unparseable values, and retain original Bronze
values. Avoid ambiguous locale-dependent parsing.

### Scenario 20 -- Dashboard requires near-real-time metrics

**Question:** Is a daily Gold batch sufficient?

**Solution:** No, if the SLA requires near-real-time results. Design
streaming or frequent incremental transformations and a serving
table/materialized view with event-time, late-data, and freshness
controls.

## 10.3 Experienced Data Engineer questions

Be prepared to explain trade-offs, not just definitions:

-   How would you design idempotent ingestion for a CDC source?
-   How do you handle late and out-of-order events?
-   How do you prevent duplicate source matches during a Delta merge?
-   How would you backfill one month without affecting current
    production?
-   How do you make SCD Type 2 safe under retries and concurrent runs?
-   How do you design data contracts and schema-change approvals?
-   What is the difference between event time and processing time?
-   How do you monitor data freshness, completeness, and reconciliation?
-   How do you control small files, skew, and shuffle volume?
-   How do you manage PII deletion across Bronze, Silver, Gold, backups,
    and downstream extracts?

## 10.4 Architecture design interview prompts

1.  Design a banking transaction lakehouse for batch and streaming data.
2.  Design a Customer 360 platform with identity resolution and consent.
3.  Design an employee master with SCD Type 2 history.
4.  Design a daily financial reporting pipeline with reconciliation.
5.  Design an e-commerce order pipeline that handles updates,
    cancellations, and late shipment events.

For each prompt, discuss source contracts, ingestion mode, keys, event
ordering, layer responsibilities, quality gates, table design, security,
SLAs, monitoring, backfills, and cost.

## 10.5 Performance optimization interview prompts

-   What causes a shuffle, and how do you reduce unnecessary shuffles?
-   When is broadcast join appropriate?
-   How do you diagnose data skew?
-   What is partition pruning?
-   Why can high-cardinality partitioning hurt?
-   How do small files affect query planning and IO?
-   How do you read and interpret `explain("formatted")`?
-   When should you cache a DataFrame?
-   How does Adaptive Query Execution help?
-   How do you validate that an optimization improved end-to-end cost
    and runtime?

------------------------------------------------------------------------

# 11. Industry Best Practices

## 11.1 Bronze design

-   Preserve raw source values and provenance.
-   Add ingestion timestamps, batch IDs, and source identifiers.
-   Keep source event time distinct from ingestion time.
-   Retain malformed payloads or route them to quarantine.
-   Use explicit source cursors and file tracking.
-   Do not expose raw sensitive data broadly.
-   Define retention and replay policies.

## 11.2 Silver design

-   Use explicit schemas and safe type conversions.
-   Make deduplication deterministic.
-   Define NULL rules by business meaning.
-   Keep row-level detail for reusable entities and events.
-   Validate primary/business keys and relationships.
-   Preserve rejected records and reasons.
-   Standardize identifiers, dates, currencies, and codes.
-   Document SCD and CDC behavior.

## 11.3 Gold design

-   Design around specific business questions and consumers.
-   Define table grain before writing transformations.
-   Keep KPI definitions documented and approved.
-   Use facts and dimensions where appropriate.
-   Avoid one enormous table for every use case.
-   Publish freshness, owner, and quality status.
-   Restrict columns and rows based on consumer access needs.

## 11.4 Naming conventions

Use consistent names and avoid ambiguous abbreviations.

  Object                Example
  --------------------- -----------------------------
  Bronze table          `bronze.employee_raw`
  Silver table          `silver.employee`
  Gold table            `gold.department_headcount`
  Ingestion timestamp   `_ingested_at`
  Batch identifier      `_batch_id`
  Rejection reason      `_reject_reason`
  Business key          `employee_id`
  Surrogate key         `employee_sk`

Use lowercase snake_case for columns and tables unless the
organization's standards require otherwise.

## 11.5 Logging and monitoring

Monitor each pipeline run for:

-   Start/end time and duration.
-   Input and output row counts.
-   Insert/update/delete counts.
-   Rejected-record counts by reason.
-   Source watermark or offset.
-   Data freshness and SLA status.
-   Schema changes.
-   Failed tasks and retry count.
-   Compute cost and resource utilization.

Logs should include run IDs and correlation IDs but should not expose
secrets or unnecessary personal data.

## 11.6 Security and access control

-   Apply least privilege.
-   Separate developer, service-principal, and analyst permissions.
-   Restrict raw PII and credentials.
-   Use secret managers rather than hardcoded secrets.
-   Encrypt data in transit and at rest according to policy.
-   Audit reads, writes, grants, and exports.
-   Define retention, legal hold, and deletion workflows.
-   Secure temporary locations, checkpoints, and quarantine tables.

## 11.7 Cost optimization

-   Avoid unnecessary copies and repeated full scans.
-   Process incrementally where practical.
-   Right-size compute and use autoscaling or serverless options
    appropriately.
-   Compact files based on observed workload.
-   Apply lifecycle policies consistent with audit and recovery needs.
-   Avoid caching data that is not reused.
-   Track cost by domain, job, and data product.

## 11.8 Production deployment

A reliable release process includes:

1.  Version-controlled code and configuration.
2.  Unit tests for transformation logic.
3.  Integration tests against representative data.
4.  Data-quality and reconciliation gates.
5.  Separate dev/test/prod environments.
6.  Parameterized paths, catalogs, and secrets.
7.  CI/CD deployment and approvals.
8.  Rollback and replay runbooks.
9.  Monitoring, alerting, and ownership.
10. Documented operational SLAs.

## 11.9 Common mistakes to avoid

-   Treating Bronze as a temporary dump with no replay strategy.
-   Cleaning or overwriting source values in Bronze.
-   Building business reports directly from raw data.
-   Using `dropDuplicates()` without a business precedence rule.
-   Replacing NULLs with zero without approval.
-   Running full overwrites for every incremental batch.
-   Merging when the source contains multiple rows per target key.
-   Partitioning by a high-cardinality identifier.
-   Assuming Time Travel is a backup.
-   Treating a successful Spark job as proof of correct business data.

------------------------------------------------------------------------

# 12. Conclusion and Learning Roadmap

Medallion Architecture provides a practical way to organize data as it
moves from source systems to analytics. Bronze preserves source
evidence, Silver establishes reusable trust, and Gold delivers
business-ready products. The pattern works best when each layer has a
clear contract, quality checks, ownership, governance, and a reliable
recovery strategy.

## 12.1 Suggested 4-week learning roadmap

  -----------------------------------------------------------------------
  Week                    Focus                   Hands-on task
  ----------------------- ----------------------- -----------------------
  1                       Lakehouse basics, file  Ingest CSV and JSON
                          formats, Bronze         with audit metadata
                          ingestion               

  2                       Silver cleansing,       Build Employee and
                          types, NULLs,           Department Silver
                          deduplication, joins    tables

  3                       Gold, dimensional       Build department KPIs
                          modeling, Delta Lake,   and an SCD Type 2
                          CDC, SCD                dimension

  4                       Production operations,  Add tests, monitoring,
                          Databricks, governance, incremental processing,
                          performance             and deployment workflow
  -----------------------------------------------------------------------

## 12.2 Practical checklist

-   [ ] Explain Bronze, Silver, and Gold without confusing them with
    file formats.
-   [ ] Ingest CSV, JSON, and Parquet using PySpark.
-   [ ] Add audit metadata and identify source records.
-   [ ] Cast types and quarantine invalid rows.
-   [ ] Deduplicate with Window functions and deterministic ordering.
-   [ ] Join multiple Silver datasets.
-   [ ] Build a Gold aggregate and define its grain.
-   [ ] Perform an incremental upsert with Delta `MERGE`.
-   [ ] Explain CDC, SCD Type 1, and SCD Type 2.
-   [ ] Describe partitioning, small files, skew, and query plans.
-   [ ] Design a replay, monitoring, and access-control strategy.

**The Data Engineer**\
**By Ashish Zope**\
**Instagram:
[@decode.dataengineer](https://www.instagram.com/decode.dataengineer/)**\
**LinkedIn: [Ashish
Zope](https://www.linkedin.com/in/ashish-zope-627628169/)**

------------------------------------------------------------------------

# 13. References

The following official documentation is useful for checking
implementation details and version-specific behavior.

1.  [Databricks -- Medallion lakehouse
    architecture](https://docs.databricks.com/aws/en/lakehouse/medallion)
2.  [Databricks -- Design Delta Lake
    architecture](https://docs.databricks.com/aws/en/lakehouse-architecture/deployment-guide/delta-lake)
3.  [Databricks -- Lakeflow pipeline best
    practices](https://docs.databricks.com/aws/en/ldp/best-practices)
4.  [Delta Lake -- Official documentation](https://docs.delta.io/)
5.  [Delta Lake -- Quick start](https://docs.delta.io/quick-start/)
6.  [Apache Spark -- PySpark API
    reference](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/)
7.  [Apache Spark -- DataFrame
    guide](https://spark.apache.org/docs/latest/api/python/user_guide/dataframes.html)
8.  [Databricks -- Unity Catalog
    documentation](https://docs.databricks.com/aws/en/data-governance/unity-catalog/)
9.  [Databricks -- Data warehousing
    concepts](https://docs.databricks.com/aws/en/sql/get-started/data-warehousing-concepts)

## Diagram and image guidance

The Mermaid diagrams in this handbook are editable text diagrams and are
the preferred source for the custom architecture flows. They can be
rendered by Mermaid-compatible Markdown tools. For PDF generation,
confirm that your Markdown-to-PDF renderer supports Mermaid; otherwise
export the diagrams to SVG/PNG and insert them before conversion.

Official architecture references with diagrams and explanatory
visuals: - [Databricks lakehouse medallion
architecture](https://docs.databricks.com/aws/en/lakehouse/medallion) -
[Databricks data warehousing
concepts](https://docs.databricks.com/aws/en/sql/get-started/data-warehousing-concepts) -
[Delta Lake documentation](https://docs.delta.io/)

Use the diagrams in the linked documentation in accordance with the
publisher's terms. Do not assume that an image is open-licensed merely
because it is publicly accessible.

## 14. Reference architecture images (direct image URLs)

The custom Mermaid diagrams above are the primary editable diagrams for
this handbook. The following externally hosted images are optional
visual references. Their availability and licensing terms are controlled
by their publishers; verify reuse permissions before redistribution in a
public PDF.

### Medallion architecture overview

![Medallion architecture
overview](https://www.databricks.com/sites/default/files/inline-images/db-763-blog-img-1.png?v=1695122572)

*Figure 3. Databricks-published illustration of medallion layers and
downstream BI integration. Source: [Databricks
blog](https://www.databricks.com/blog/orchestrating-data-analytics-databricks-workflows).*

### Lakehouse and layer overview

![Lakehouse architecture with Bronze, Silver, and Gold
layers](https://quicklearnpro.com/domains/data-analytics/databricks/diagrams/databricks-overview.png)

*Figure 4. Third-party lakehouse overview showing Delta Lake, medallion
layers, governance, and consumers. Source:
[QuickLearnPro](https://quicklearnpro.com/domains/data-analytics/databricks/overview).
Check the publisher's terms before reuse.*

### Data flow across the medallion layers

![Medallion architecture
layers](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2ApcqavWbrc5BeH-UXMswyjA.jpeg)

*Figure 5. Third-party illustration of raw ingestion, Silver refinement,
and Gold consumption. Source: [Medium
article](https://medium.com/%40eliswanson/from-messy-to-meaningful-integrating-life-sciences-data-into-the-medallion-architecture-e30db0d571c0).
Check the publisher's terms before reuse.*

> **PDF note:** Some Markdown-to-PDF converters do not render Mermaid
> blocks. Export Mermaid diagrams to SVG/PNG first if your converter
> does not support Mermaid. Remote image fetching may also be disabled
> by the converter; if so, download images only when their licenses and
> terms permit it, then use local relative paths.
