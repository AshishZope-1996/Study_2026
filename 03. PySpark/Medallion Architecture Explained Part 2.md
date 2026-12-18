# **Medallion Architecture – Complete Documentation (Beginner to Advanced)**

**The Data Engineer | By Ashish Zope | @decode.dataengineer**

## **1. Introduction to Medallion Architecture**

### **1.1 What is Medallion Architecture?**

Medallion Architecture is a modern data engineering design pattern used to organize data into multiple layers based on its quality, structure, and business readiness.

It divides a data platform into three primary layers:

1. **Bronze Layer:** Stores raw data exactly as received from source systems.
2. **Silver Layer:** Stores cleaned, validated, deduplicated, and transformed data.
3. **Gold Layer:** Stores business-ready, aggregated, and analytics-friendly data.

The primary objective is to progressively improve data quality as it moves from one layer to another.

![alt text](image-3.png)


### **1.2 Why Do We Need Medallion Architecture?**

In traditional data processing systems, raw data, transformation logic, and reporting datasets are often mixed together.

This creates several challenges:

- Difficult to maintain data pipelines.
- Repeated data cleansing logic.
- Poor data quality.
- Difficult debugging and troubleshooting.
- Limited data lineage.
- Complex reporting queries.
- Difficult historical data recovery.
- Lack of standardization across data pipelines.

Medallion Architecture addresses these challenges by separating data processing into logical layers.

### **1.3 Key Objectives**

- Improve data quality progressively.
- Maintain historical raw data.
- Create reusable data transformation pipelines.
- Separate technical processing from business logic.
- Improve data governance.
- Support scalable data processing.
- Simplify reporting and analytics.
- Enable reliable data pipelines.

### **1.4 Where Is Medallion Architecture Used?**

Medallion Architecture is commonly implemented in:

- Banking and Financial Services.
- E-commerce.
- Healthcare.
- Retail.
- Telecommunications.
- Insurance.
- Manufacturing.
- Customer Analytics.
- Fraud Detection.
- Enterprise Data Warehousing.

## **2. Overall Medallion Architecture**

The complete architecture consists of data sources, ingestion mechanisms, three processing layers, and consumption systems.

![alt text](image-5.png)

[medium.com](https://medium.com/microsoftazure/striking-gold-mastering-medallion-architecture-for-bronze-silver-and-gold-tiers-0742aa7e5756?utm_source=chatgpt.com)

### **2.1 Architecture Flow**

```
                  DATA SOURCES
                       |
          +------------+------------+
          |            |            |
       Database       APIs       CSV/JSON
          |            |            |
          +------------+------------+
                       |
                DATA INGESTION
                       |
                       v
               BRONZE LAYER
                 Raw Data
                       |
                       v
               SILVER LAYER
           Cleaned and Validated
                       |
                       v
                GOLD LAYER
           Business-Ready Data
                       |
                       v
              DATA CONSUMPTION
                       |
          +------------+------------+
          |            |            |
       Power BI     Tableau       ML/AI
```

### **2.2 Components of the Architecture**

| Component      | Responsibility                      |
| -------------- | ----------------------------------- |
| Data Sources   | Generate source data                |
| Data Ingestion | Extract and load source data        |
| Bronze         | Store raw data                      |
| Silver         | Clean and standardize data          |
| Gold           | Prepare business-ready datasets     |
| Consumption    | Support reporting, analytics and ML |

### **2.3 Data Flow Explanation**

**Step 1: Data Sources**

Data originates from different systems, such as databases, applications, APIs, and flat files.

Example:

- Employee database.
- Customer database.
- Banking transaction system.
- Loan management system.

**Step 2: Data Ingestion**

Data is extracted from source systems using batch or streaming ingestion mechanisms.

Examples:

- Apache Kafka.
- Azure Data Factory.
- Databricks Auto Loader.
- Apache NiFi.
- Database CDC tools.

**Step 3: Bronze Layer**

The incoming data is stored in its original form with ingestion metadata.

**Step 4: Silver Layer**

The raw data is cleaned, validated, standardized, and deduplicated.

**Step 5: Gold Layer**

Business transformations and aggregations are performed.

**Step 6: Data Consumption**

Final datasets are consumed by BI tools, analytical applications, data scientists, and machine learning systems.

# **3. Bronze Layer – Raw Data**

## **3.1 What Is the Bronze Layer?**

The Bronze Layer is the first storage layer in Medallion Architecture.

It stores raw data received from source systems with minimal transformation.

The objective is to preserve the original source information so that it can be processed again whenever required.

![alt text](image-6.png)

[medium.com](https://medium.com/microsoftazure/striking-gold-mastering-medallion-architecture-for-bronze-silver-and-gold-tiers-0742aa7e5756?utm_source=chatgpt.com)

## **3.2 Responsibilities of Bronze Layer**

- Ingest data from multiple source systems.
- Preserve original source records.
- Maintain historical data.
- Capture ingestion timestamps.
- Store source metadata.
- Support incremental ingestion.
- Maintain audit information.
- Handle malformed records.
- Enable data reprocessing.

## **3.3 What Transformations Are Performed?**

Typically, Bronze processing includes:

1. Reading source data.
2. Adding ingestion metadata.
3. Capturing source file names.
4. Adding ingestion timestamps.
5. Recording batch or transaction identifiers.
6. Applying minimal structural handling.
7. Writing raw records into storage.

Business-level transformations should generally be avoided in this layer.

## **3.4 Example: Employee Source Data**

Suppose an employee management system provides the following data.

**Source Dataset**

| employee_id | employee_name | department | salary |
| ----------- | ------------- | ---------- | ------ |
| 101         | Amit          | IT         | 60000  |
| 102         | Rahul         | HR         | 50000  |
| 103         | Priya         | Finance    | 70000  |
| 104         | Sneha         | IT         | 65000  |

This data is ingested into the Bronze Layer.

**Bronze Dataset**

| employee_id | employee_name | department | salary |
| ----------- | ------------- | ---------- | ------ |
| 101         | Amit          | IT         | 60000  |
| 102         | Rahul         | HR         | 50000  |
| 103         | Priya         | Finance    | 70000  |
| 104         | Sneha         | IT         | 65000  |

Additional metadata:

- ingestion_timestamp
- source_file_name
- batch_id
- source_system

## **3.5 PySpark Implementation – Bronze Layer**

**Step 1: Create Spark Session**

```
from pyspark.sql import SparkSessionfrom pyspark.sql.functions import current_timestamp, input_file_namespark = SparkSession.builder \    .appName("AshishApplication") \    .getOrCreate()
```

**Step 2: Read Source Data**

```
df = spark.read \    .option("header", True) \    .option("inferSchema", True) \    .csv("/data/source/employee.csv")
```

**Step 3: Add Ingestion Metadata**

```
bronze_df = df.withColumn(    "ingestion_timestamp",    current_timestamp()).withColumn(    "source_file_name",    input_file_name())
```

**Step 4: Write Bronze Data**

```
bronze_df.write \    .format("delta") \    .mode("append") \    .save("/data/bronze/employee")
```

## **3.6 Important Bronze Layer Concepts**

**Raw Data Preservation**

Original source data should be preserved to support auditing, historical analysis, and reprocessing.

**Incremental Ingestion**

Instead of loading the complete source dataset every time, only newly arrived or changed records can be ingested.

**Audit Columns**

Common audit columns include:

| Column                   | Purpose                       |
| ------------------------ | ----------------------------- |
| ingestion_timestamp      | When data was ingested        |
| source_file_name         | Original source file          |
| batch_id                 | Identifies ingestion batch    |
| source_system            | Identifies source application |
| record_created_timestamp | Source creation time          |

**Bad Record Handling**

Malformed or invalid records should be captured separately where appropriate, rather than silently discarded.

# **4. Silver Layer – Cleaned and Validated Data**

## **4.1 What Is the Silver Layer?**

The Silver Layer contains cleaned, validated, standardized, and deduplicated data.

It receives raw data from Bronze and applies data quality and transformation rules.

![alt text](image-7.png)


The primary objective is to create reliable and consistent datasets that can be reused by multiple downstream systems.

## **4.2 Responsibilities of Silver Layer**

- Remove duplicate records.
- Handle missing values.
- Correct data types.
- Standardize column names.
- Validate business rules.
- Handle invalid records.
- Normalize inconsistent values.
- Join related datasets.
- Maintain consistent data structures.
- Implement CDC and SCD processing where required.

## **4.3 Common Silver Layer Transformations**

### **A. Handling NULL Values**

Source data:

| employee_id | employee_name | department |
| ----------- | ------------- | ---------- |
| 101         | Amit          | IT         |
| 102         | Rahul         | NULL       |
| 103         | Priya         | Finance    |

PySpark:

```
from pyspark.sql.functions import coldf_clean = df.fillna({    "department": "Unknown"})
```

### **B. Removing Duplicate Records**

Suppose the same employee is received multiple times.

| employee_id | employee_name | updated_date |
| ----------- | ------------- | ------------ |
| 101         | Amit          | 2026-01-01   |
| 101         | Amit          | 2026-02-01   |
| 102         | Rahul         | 2026-01-15   |

We need to retain the latest record for each employee.

PySpark:

```
from pyspark.sql.window import Windowfrom pyspark.sql.functions import row_number, colwindow_spec = Window.partitionBy("employee_id") \    .orderBy(col("updated_date").desc())dedup_df = df.withColumn(    "row_num",    row_number().over(window_spec)).filter(    col("row_num") == 1).drop("row_num")
```

### **C. Data Type Conversion**

Source data may contain numeric values stored as strings.

```
from pyspark.sql.functions import coldf = df.withColumn(    "salary",    col("salary").cast("double"))
```

For production pipelines, invalid conversions should be detected and handled instead of silently treating them as valid data.

### **D. Column Standardization**

```
df = df.withColumnRenamed(    "EmployeeName",    "employee_name")
```

### **E. Data Validation**

Example validation rules:

- Employee ID must not be NULL.
- Salary must be greater than zero.
- Employee name must not be empty.
- Department must belong to an approved department list.

```
valid_df = df.filter(    (col("employee_id").isNotNull()) &    (col("salary") > 0))invalid_df = df.filter(    (col("employee_id").isNull()) |    (col("salary") <= 0))
```

## **4.4 Joining Multiple Datasets**

Suppose we have two datasets.

**Employee Dataset**

| employee_id | employee_name | department_id |
| ----------- | ------------- | ------------- |
| 101         | Amit          | 10            |
| 102         | Rahul         | 20            |
| 103         | Priya         | 30            |

**Department Dataset**

| department_id | department_name |
| ------------- | --------------- |
| 10            | IT              |
| 20            | HR              |
| 30            | Finance         |

PySpark:

```
employee_df = spark.read.format("delta").load(    "/data/bronze/employee")department_df = spark.read.format("delta").load(    "/data/bronze/department")silver_df = employee_df.join(    department_df,    "department_id",    "left")
```

Expected output:

| employee_id | employee_name | department_name |
| ----------- | ------------- | --------------- |
| 101         | Amit          | IT              |
| 102         | Rahul         | HR              |
| 103         | Priya         | Finance         |

## **4.5 Writing Silver Data**

```
silver_df.write \    .format("delta") \    .mode("overwrite") \    .save("/data/silver/employee")
```

For production incremental pipelines, use an appropriate upsert or incremental processing strategy rather than blindly overwriting the entire dataset.

## **4.6 Important Silver Layer Concepts**

- Data cleansing.
- Data standardization.
- Deduplication.
- Referential integrity.
- Data quality checks.
- CDC processing.
- SCD Type 1.
- SCD Type 2.
- Schema enforcement.
- Error handling.

# **5. Gold Layer – Business-Ready Data**

## **5.1 What Is the Gold Layer?**

The Gold Layer is the final processing layer in Medallion Architecture.

It contains highly refined, business-oriented datasets designed for reporting, analytics, dashboards, and machine learning.

![alt text](image-8.png)


Unlike Bronze and Silver, Gold focuses heavily on business requirements and analytical use cases.

## **5.2 Responsibilities of Gold Layer**

- Business-level transformations.
- Aggregations and calculations.
- KPI generation.
- Fact and dimension tables.
- Data marts.
- Reporting datasets.
- Analytical models.
- Dashboard-ready datasets.

## **5.3 Example: Department-Wise Salary Analysis**

Silver Dataset:

| employee_id | employee_name | department | salary |
| ----------- | ------------- | ---------- | ------ |
| 101         | Amit          | IT         | 60000  |
| 102         | Rahul         | HR         | 50000  |
| 103         | Priya         | Finance    | 70000  |
| 104         | Sneha         | IT         | 65000  |

Business Requirement:

Calculate department-wise:

- Total employees.
- Total salary.
- Average salary.
- Maximum salary.

PySpark:

```
from pyspark.sql.functions import (    count,    sum,    avg,    max)gold_df = silver_df.groupBy(    "department").agg(    count("employee_id").alias("total_employees"),    sum("salary").alias("total_salary"),    avg("salary").alias("average_salary"),    max("salary").alias("maximum_salary"))
```

Expected Output:

| department | total_employees | total_salary | average_salary | maximum_salary |
| ---------- | --------------- | ------------ | -------------- | -------------- |
| IT         | 2               | 125000       | 62500          | 65000          |
| HR         | 1               | 50000        | 50000          | 50000          |
| Finance    | 1               | 70000        | 70000          | 70000          |

## **5.4 Fact and Dimension Tables**

Gold commonly contains dimensional models.

**Fact Table**

A fact table stores measurable business events.

Example: Employee Salary Fact.

| employee_id | department_id | salary | date_id  |
| ----------- | ------------- | ------ | -------- |
| 101         | 10            | 60000  | 20260101 |
| 102         | 20            | 50000  | 20260101 |

**Dimension Table**

A dimension table contains descriptive attributes.

Example: Department Dimension.

| department_id | department_name |
| ------------- | --------------- |
| 10            | IT              |
| 20            | HR              |

## **5.5 Star Schema**

A Star Schema is a dimensional modeling approach in which a central fact table connects to multiple dimension tables.

![alt text](image-9.png)

Example:

```
             DIM_EMPLOYEE
                   |
                   |
DIM_DATE ---- FACT_SALES ---- DIM_PRODUCT
                   |
                   |
              DIM_LOCATION
```

## **5.6 Writing Gold Data**

```
gold_df.write \    .format("delta") \    .mode("overwrite") \    .save("/data/gold/department_salary")
```

Gold datasets can then be consumed by Power BI, Tableau, SQL analytics engines, and machine learning applications.

# **6. End-to-End Medallion Architecture Project**

Let's implement a practical Employee Data Pipeline using PySpark and Delta Lake.

## **6.1 Business Requirement**

An organization receives employee information from its HR application every day.

The business wants:

- Centralized employee data.
- Duplicate-free employee records.
- Standardized employee information.
- Department-wise salary analysis.
- Reporting-ready datasets.

## **6.2 Project Architecture**

```
HR APPLICATION
      |
      v
  SOURCE CSV
      |
      v
  BRONZE LAYER
  Raw Employee Data
      |
      v
  SILVER LAYER
  Cleaning and Validation
  Deduplication
  Data Standardization
      |
      v
   GOLD LAYER
  Department Aggregation
  Business KPIs
      |
      v
  POWER BI REPORTS
```

## **6.3 Step 1: Read Source Data**

```
source_df = spark.read \    .option("header", True) \    .option("inferSchema", True) \    .csv("/data/source/employee.csv")
```

## **6.4 Step 2: Store in Bronze**

```
from pyspark.sql.functions import current_timestampbronze_df = source_df.withColumn(    "ingestion_timestamp",    current_timestamp())bronze_df.write \    .format("delta") \    .mode("append") \    .save("/data/bronze/employee")
```

## **6.5 Step 3: Read Bronze Data**

```
bronze_df = spark.read \    .format("delta") \    .load("/data/bronze/employee")
```

## **6.6 Step 4: Clean Data**

```
from pyspark.sql.functions import col, trim, uppersilver_df = bronze_df \    .filter(col("employee_id").isNotNull()) \    .withColumn(        "employee_name",        trim(col("employee_name"))    ) \    .withColumn(        "department",        upper(trim(col("department")))    ) \    .withColumn(        "salary",        col("salary").cast("double")    )
```

## **6.7 Step 5: Remove Duplicates**

```
from pyspark.sql.window import Windowfrom pyspark.sql.functions import row_numberwindow_spec = Window.partitionBy(    "employee_id").orderBy(    col("updated_date").desc())silver_df = silver_df.withColumn(    "rn",    row_number().over(window_spec)).filter(    col("rn") == 1).drop("rn")
```

## **6.8 Step 6: Store Silver Data**

```
silver_df.write \    .format("delta") \    .mode("overwrite") \    .save("/data/silver/employee")
```

## **6.9 Step 7: Create Gold Aggregation**

```
from pyspark.sql.functions import count, sum, avggold_df = silver_df.groupBy(    "department").agg(    count("employee_id").alias("employee_count"),    sum("salary").alias("total_salary"),    avg("salary").alias("average_salary"))
```

## **6.10 Step 8: Store Gold Data**

```
gold_df.write \    .format("delta") \    .mode("overwrite") \    .save("/data/gold/department_summary")
```

## **6.11 Step 9: Consume Gold Data**

```
result_df = spark.read \    .format("delta") \    .load("/data/gold/department_summary")result_df.show()
```

This completes a basic end-to-end Medallion Architecture pipeline.

**Production consideration:** This is a learning implementation. A production pipeline should additionally handle incremental loads, deterministic deduplication, data quality failures, concurrent writes, audit logging, retries, and recovery.

# **7. Advanced Medallion Architecture Concepts**

## **7.1 Delta Lake**

Delta Lake is an open-source storage framework that provides reliability and transactional capabilities on top of data lakes.

Important features:

- ACID transactions.
- Schema enforcement.
- Schema evolution.
- Time Travel.
- MERGE operations.
- Update and delete operations.
- Batch and streaming support.

![alt text](image-10.png)


## **7.2 ACID Transactions**

ACID stands for:

- Atomicity.
- Consistency.
- Isolation.
- Durability.

Delta Lake uses a transaction log to provide ACID guarantees for supported operations.

## **7.3 Schema Enforcement**

Schema Enforcement ensures that incoming data follows the expected table schema.

For example, if a salary column is defined as an integer, an incompatible incoming value may cause a write to fail rather than being silently accepted.

## **7.4 Schema Evolution**

Schema Evolution allows supported schema changes to be incorporated into existing Delta tables.

Example:

```
df.write \    .format("delta") \    .mode("append") \    .option("mergeSchema", "true") \    .save("/data/bronze/employee")
```

This example enables supported schema merging during the write.

## **7.5 Time Travel**

Time Travel allows users to query previous versions of Delta tables.

Example:

```
SELECT *
FROM delta.`/data/silver/employee`
VERSION AS OF 5;
```

It is useful for:

- Auditing.
- Historical comparisons.
- Debugging.
- Recovering previous table states.

## **7.6 MERGE INTO**

MERGE INTO supports inserting, updating, and optionally deleting records based on matching conditions.

Example:

```
MERGE INTO target_employee AS target
USING source_employee AS source
ON target.employee_id = source.employee_id

WHEN MATCHED THEN
    UPDATE SET *

WHEN NOT MATCHED THEN
    INSERT *;
```

This is commonly used for incremental data processing and CDC pipelines.

## **7.7 Change Data Capture (CDC)**

CDC captures changes occurring in source systems.

Common operations:

- INSERT.
- UPDATE.
- DELETE.

Example:

If an employee's salary changes from ₹50,000 to ₹60,000, CDC captures that modification and passes it through the processing pipeline.

Typical flow:

```
SOURCE DATABASE
       |
       v
     CDC
       |
       v
    BRONZE
       |
       v
    SILVER
       |
       v
     GOLD
```

## **7.8 Slowly Changing Dimensions (SCD)**

SCD manages historical changes in dimension data.

**SCD Type 1**

Overwrites existing records. Historical values are not retained.

Example:

| employee_id | department |
| ----------- | ---------- |
| 101         | Finance    |

If the employee moves to IT, the existing record is updated.

**SCD Type 2**

Maintains historical versions by creating new records.

Example:

| employee_id | department | start_date | end_date   | is_current |
| ----------- | ---------- | ---------- | ---------- | ---------- |
| 101         | Finance    | 2024-01-01 | 2025-12-31 | False      |
| 101         | IT         | 2026-01-01 | NULL       | True       |

SCD Type 2 is useful when historical reporting is required.

# **8. Medallion Architecture in Databricks**

Databricks provides a Lakehouse platform where Medallion Architecture can be implemented using Apache Spark, Delta Lake, and Unity Catalog.

![alt text](image-11.png)

## **8.1 Important Databricks Components**

**Databricks Workspace**

Provides an environment to develop and execute notebooks, workflows, and data engineering jobs.

**Delta Tables**

Store data in Delta format and provide transactional capabilities.

**Unity Catalog**

Provides centralized data governance, access control, auditing, and data discovery.

**Databricks Workflows**

Used to orchestrate and schedule data pipelines.

**Auto Loader**

Incrementally processes new files arriving in cloud storage.

**Databricks SQL**

Allows users to query analytical datasets using SQL.

## **8.2 Example Databricks Catalog Structure**

```
main
 |
 +-- bronze
 |    |
 |    +-- employee
 |    +-- department
 |
 +-- silver
 |    |
 |    +-- employee
 |    +-- department
 |
 +-- gold
      |
      +-- employee_summary
      +-- department_salary
```

Example SQL:

```
CREATE SCHEMA IF NOT EXISTS main.bronze;

CREATE SCHEMA IF NOT EXISTS main.silver;

CREATE SCHEMA IF NOT EXISTS main.gold;
```

This structure separates the layers into different schemas within a catalog.

# **9. Real-World Industry Scenarios**

## **9.1 Banking Transaction Processing**

**Business Requirement:** Process banking transactions and generate daily financial reports.

| Layer  | Implementation                                                |
| ------ | ------------------------------------------------------------- |
| Bronze | Raw banking transactions                                      |
| Silver | Validate transaction IDs, remove duplicates, validate amounts |
| Gold   | Daily transaction summaries and customer-level analytics      |

## **9.2 E-commerce Order Processing**

**Business Requirement:** Analyze customer orders and sales performance.

| Layer  | Implementation                                                    |
| ------ | ----------------------------------------------------------------- |
| Bronze | Raw order, customer, and product data                             |
| Silver | Clean orders, validate customer IDs, standardize product data     |
| Gold   | Revenue reports, product performance, customer purchase analytics |

## **9.3 Customer 360**

**Business Requirement:** Create a unified customer view.

| Layer  | Implementation                                               |
| ------ | ------------------------------------------------------------ |
| Bronze | CRM, mobile application, website, transaction data           |
| Silver | Customer deduplication, identity resolution, standardization |
| Gold   | Unified customer profile and customer segmentation           |

## **9.4 Fraud Detection**

**Business Requirement:** Identify suspicious financial transactions.

| Layer  | Implementation                                              |
| ------ | ----------------------------------------------------------- |
| Bronze | Raw transaction events                                      |
| Silver | Validated transactions, standardized customer information   |
| Gold   | Fraud indicators, transaction patterns, analytical features |

## **9.5 Loan Processing**

**Business Requirement:** Analyze loan applications and approval trends.

| Layer  | Implementation                                                        |
| ------ | --------------------------------------------------------------------- |
| Bronze | Raw loan applications and customer data                               |
| Silver | Validate customer details, income, loan amount and application status |
| Gold   | Loan approval rate, outstanding amount and risk analytics             |

## **9.6 Inventory Management**

**Business Requirement:** Track inventory levels and product availability.

| Layer  | Implementation                                        |
| ------ | ----------------------------------------------------- |
| Bronze | Raw inventory and purchase records                    |
| Silver | Clean product information, validate stock movements   |
| Gold   | Stock summaries, reorder metrics and inventory trends |

# **10. Performance Optimization**

Performance optimization is important when Medallion Architecture handles millions or billions of records.

## **10.1 Partitioning**

Partitioning divides large datasets into smaller logical sections.

Example:

```
df.write \    .format("delta") \    .partitionBy("department") \    .save("/data/silver/employee")
```

Partitioning can improve query performance when queries filter on the partition column. Avoid creating too many small partitions.

## **10.2 OPTIMIZE**

Delta Lake supports OPTIMIZE to compact small files.

```
OPTIMIZE main.silver.employee;
```

## **10.3 Z-ORDER**

Z-Ordering co-locates related data to improve data skipping for suitable query patterns.

```
OPTIMIZE main.silver.employee
ZORDER BY (employee_id);
```

## **10.4 Other Optimization Techniques**

- Predicate pushdown.
- Column pruning.
- Broadcast joins.
- Adaptive Query Execution.
- Avoid unnecessary shuffles.
- Cache frequently reused datasets when beneficial.
- Control small-file generation.
- Use appropriate partitioning.
- Monitor Spark execution plans.

# **11. Data Quality and Governance**

Data quality is essential at every layer.

| Quality Dimension | Description                            |
| ----------------- | -------------------------------------- |
| Accuracy          | Data correctly represents reality      |
| Completeness      | Required data is available             |
| Consistency       | Data remains consistent across systems |
| Validity          | Data follows defined business rules    |
| Uniqueness        | Duplicate records are controlled       |
| Timeliness        | Data arrives when expected             |

### **11.1 Data Quality Across Layers**

**Bronze:**

- Verify ingestion completeness.
- Capture source metadata.
- Track malformed records.
- Reconcile source and ingested record counts.

**Silver:**

- Validate required columns.
- Remove duplicates.
- Validate data types.
- Apply business rules.
- Track rejected records.

**Gold:**

- Validate business metrics.
- Reconcile aggregations.
- Check reporting completeness.
- Ensure KPI calculations are correct.

### **11.2 Data Governance**

Important governance capabilities:

- Role-based access control.
- Data lineage.
- Data catalog.
- Data classification.
- Data masking.
- Audit logging.
- Data retention policies.

# **12. Medallion Architecture Best Practices**

1. Preserve raw data in Bronze.
2. Avoid unnecessary business transformations in Bronze.
3. Apply reusable cleansing rules in Silver.
4. Keep business-specific aggregations in Gold.
5. Maintain consistent naming conventions.
6. Implement incremental data processing.
7. Use Delta Lake where its capabilities are required.
8. Maintain audit columns.
9. Implement proper error handling.
10. Track pipeline execution metrics.
11. Implement data quality checks.
12. Avoid unnecessary data duplication.
13. Monitor storage and compute costs.
14. Implement access controls.
15. Maintain documentation and data lineage.
16. Design pipelines to support safe retries and reprocessing.
17. Validate data before publishing it to downstream consumers.

# **13. Medallion Architecture Interview Questions**

## **13.1 Theoretical Questions**

**Q1. What is Medallion Architecture?**

Medallion Architecture is a data design pattern that organizes data into Bronze, Silver, and Gold layers to progressively improve data quality and business readiness.

**Q2. What is the purpose of the Bronze Layer?**

It stores raw data from source systems while preserving source information and ingestion metadata.

**Q3. What is the purpose of the Silver Layer?**

It stores cleaned, standardized, validated, and deduplicated data.

**Q4. What is the purpose of the Gold Layer?**

It stores business-ready datasets designed for reporting, analytics, and machine learning.

**Q5. Can we directly move data from Bronze to Gold?**

Yes, when the business requirement is simple and the intermediate transformations are unnecessary. However, a consistent Silver layer is beneficial for reusable cleansing and validation.

**Q6. What is Delta Lake?**

Delta Lake is an open-source storage framework that adds ACID transactions, schema enforcement, and other reliability features to data lakes.

**Q7. What is the difference between SCD Type 1 and Type 2?**

Type 1 overwrites existing data, while Type 2 preserves historical changes by maintaining multiple versions of a record.

**Q8. What is CDC?**

Change Data Capture identifies and captures inserts, updates, and deletes from source systems.

**Q9. What is Time Travel?**

Time Travel allows querying previous versions of Delta tables.

**Q10. What is the purpose of the Gold Layer in BI?**

It provides prepared and optimized datasets for business reporting and analytical consumption.

## **13.2 Scenario-Based Questions**

**Scenario 1: Duplicate Employee Records**

You receive multiple records for the same employee. How do you retain only the latest record?

**Solution:** Use Window Functions with `row_number()` partitioned by employee ID and ordered by the updated timestamp.

**Scenario 2: Missing Department Values**

Some employee records have NULL department values.

**Solution:** Apply appropriate business rules, such as replacing missing departments with Unknown or routing records for investigation.

**Scenario 3: Employee Salary Changes**

An employee's salary changes every month, and historical salary information must be maintained.

**Solution:** Implement SCD Type 2 or a suitable historical fact model, depending on the business requirement.

**Scenario 4: New Columns in Source Data**

The source system introduces additional columns.

**Solution:** Evaluate the schema change, validate compatibility, and implement controlled schema evolution.

**Scenario 5: Pipeline Failure**

The Silver pipeline fails after Bronze ingestion.

**Solution:** Use pipeline checkpoints, batch identifiers, transaction-safe writes, and retry mechanisms to process the data without unintended duplication.

# **14. Important Differences Between Bronze, Silver, and Gold**

| Parameter      | Bronze         | Silver              | Gold                   |
| -------------- | -------------- | ------------------- | ---------------------- |
| Data Type      | Raw            | Cleaned             | Business-ready         |
| Data Quality   | Source quality | Validated           | Analytics-ready        |
| Transformation | Minimal        | Technical           | Business-oriented      |
| Duplicates     | May exist      | Controlled          | Business-specific      |
| Aggregations   | Generally no   | Limited             | Common                 |
| Data Consumers | Engineers      | Engineers, analysts | BI, analysts, business |
| Main Purpose   | Preservation   | Standardization     | Analytics              |

# **15. Frequently Asked Questions**

**1. Is Medallion Architecture only available in Databricks?**

No. It is a general architectural pattern that can be implemented using different cloud and data engineering technologies.

**2. Is Delta Lake mandatory?**

No. Delta Lake is commonly used, but the architecture can also be implemented using other table formats and storage technologies.

**3. Can Bronze contain duplicate records?**

Yes. Bronze generally preserves source records, including duplicates, depending on the ingestion design.

**4. Should we perform joins in Silver or Gold?**

It depends on the purpose. Reusable technical joins and data standardization commonly belong in Silver, while business-specific analytical joins commonly belong in Gold.

**5. Can we have multiple Gold tables?**

Yes. Different business departments and reporting requirements can have separate Gold datasets.

**6. Is Silver always mandatory?**

No. Some simple pipelines may not need all three layers, but Silver is valuable for data quality, reuse, and standardization.

**7. Can Medallion Architecture support streaming?**

Yes. It can support both batch and streaming pipelines.

# **16. Conclusion**

Medallion Architecture provides a structured and scalable approach to modern Data Engineering.

The three layers have distinct responsibilities:

- **Bronze:** Preserve raw data.
- **Silver:** Improve data quality.
- **Gold:** Deliver business insights.

Understanding these layers is essential for Data Engineers working with Apache Spark, PySpark, Delta Lake, Databricks, cloud storage, and modern Lakehouse platforms.

The key is not simply understanding the three layers, but knowing where to apply ingestion logic, data quality rules, transformations, historical processing, and business calculations.

**Remember:**

> Bronze stores the data. Silver prepares the data. Gold delivers business value.

# **17. Official Learning Resources**

Use these resources to deepen your understanding:

1. [Databricks – Medallion Architecture](https://docs.databricks.com/aws/en/lakehouse/medallion?utm_source=chatgpt.com)
2. [Delta Lake Official Documentation](https://docs.delta.io/?utm_source=chatgpt.com)
3. [Apache Spark Documentation](https://spark.apache.org/docs/latest/?utm_source=chatgpt.com)
4. [Databricks Documentation](https://docs.databricks.com/?utm_source=chatgpt.com)
5. [PySpark API Documentation](https://spark.apache.org/docs/latest/api/python/?utm_source=chatgpt.com)
6. [Medallion Architecture – Databricks Glossary](https://www.databricks.com/glossary/medallion-architecture?utm_source=chatgpt.com)

**End of Documentation**

The Data Engineer | By Ashish Zope | @decode.dataengineer