


![alt text](image-16.png)

# Capgemini Interview Experience – GCP Data Engineer

## Complete Interview Preparation Guide

**Experience:** 3+ Years  
**Position:** B2 – Consultant  
**Technology:** GCP | SQL | PySpark | Databricks | Airflow  
**Reported Result:** Selected  
**Reported CTC:** 14 LPA

---

# 1. Interview Process Overview

The interview process consisted of the following stages:

1. L1 – Technical Interview
2. L2 – Technical Interview with Client
3. Mocha EnglishPro Assessment
4. Documentation and Offer Process

The technical rounds focused on SQL, Data Engineering concepts, GCP services, Spark/PySpark, Databricks, orchestration, project architecture, and real-world production scenarios.

---

# 2. L1 – Technical Interview

The first technical round evaluated core technical knowledge, practical implementation experience, and understanding of cloud-based data engineering solutions.

## 2.1 SQL Interview Questions

### Question 1: Find the second-highest salary using DENSE_RANK().

**Topics to prepare:**
- Window functions
- DENSE_RANK()
- ORDER BY
- Subqueries and CTEs

### Question 2: Find the penultimate (second-to-last) order for every customer.

**Topics to prepare:**
- ROW_NUMBER()
- PARTITION BY
- ORDER BY
- Customer-level ranking

### Question 3: Explain the difference between RANK(), DENSE_RANK(), and ROW_NUMBER().

Understand how these functions behave when duplicate values exist.

### Question 4: What is indexing in SQL? Explain its different types.

**Topics to prepare:**
- Clustered index
- Non-clustered index
- Unique index
- Composite index
- Index performance and trade-offs

### Question 5: Explain different types of SQL joins with practical examples.

**Topics to prepare:**
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN
- CROSS JOIN
- SELF JOIN

### Question 6: What is a CTE? How is it different from a subquery?

Understand:
- Common Table Expressions
- Recursive CTEs
- Query readability
- Query execution considerations

### Question 7: How do you identify and remove duplicate records in SQL?

**Topics to prepare:**
- ROW_NUMBER()
- PARTITION BY
- DELETE using CTE
- Identifying duplicate business keys
- Keeping the latest updated record

---

## 2.2 Data Engineering Interview Questions

### Question 1: What is CDC (Change Data Capture)?

Explain how CDC identifies and captures INSERT, UPDATE, and DELETE operations from source systems.

**Important areas:**
- Full load vs incremental load
- Log-based CDC
- Timestamp-based CDC
- Change tracking
- CDC implementation in ETL pipelines
- Handling deletes and late-arriving changes

### Question 2: What is SCD (Slowly Changing Dimension)? Explain its types.

Understand the different approaches to maintaining historical changes in dimension tables.

**Important types:**
- SCD Type 0 – Retain original values
- SCD Type 1 – Overwrite existing values
- SCD Type 2 – Maintain complete history using new records
- SCD Type 3 – Maintain limited history using additional columns

Prepare practical examples involving customer address, employee department, and product information.

### Question 3: What is a Materialized View?

Explain how a materialized view stores the results of a query physically to improve read performance.

**Topics to prepare:**
- View vs Materialized View
- Refresh strategies
- Performance benefits
- Storage overhead
- Real-world use cases

---

## 2.3 Spark and PySpark Interview Questions

### Question 1: Explain Apache Spark architecture.

Prepare the following concepts:

- Driver Program
- SparkSession and SparkContext
- Cluster Manager
- Worker Nodes
- Executors
- Jobs, Stages, and Tasks
- DAG (Directed Acyclic Graph)
- Execution flow

### Question 2: What is the difference between transformations and actions?

**Transformations:**
- map()
- filter()
- select()
- groupBy()

**Actions:**
- collect()
- count()
- show()
- take()

Understand lazy evaluation and when Spark actually executes a job.

### Question 3: Explain narrow and wide transformations.

**Narrow transformations:**
- filter()
- map()
- select()

**Wide transformations:**
- groupBy()
- distinct()
- repartition()
- join() (depending on the execution plan)

Understand the relationship between wide transformations and shuffle operations.

### Question 4: What causes a shuffle in Spark?

Prepare:
- GroupBy operations
- Joins
- Distinct operations
- Repartitioning
- Sorting
- Data redistribution between executors

### Question 5: How would you optimize a Spark job?

Important optimization techniques:

- Predicate pushdown
- Partition pruning
- Broadcast joins
- Caching and persistence
- Avoiding unnecessary shuffles
- Optimizing file sizes
- Adaptive Query Execution (AQE)
- Handling data skew
- Choosing appropriate partition counts

### Question 6: How do you handle large datasets using PySpark?

Discuss:
- Distributed processing
- Partition management
- Incremental processing
- Efficient file formats such as Parquet
- Avoiding collect() on large datasets
- Memory optimization
- Spark job monitoring

### Question 7: What is data skew? How do you identify and resolve it?

**Common causes:**
- Uneven key distribution
- Highly frequent join keys
- Uneven partition sizes
- Large volumes of records associated with specific keys

**Identification techniques:**
- Spark UI
- Task execution time
- Shuffle read/write metrics
- Partition-level record counts
- Executor memory utilization

**Resolution techniques:**
- Salting keys
- Broadcast joins
- AQE skew join optimization
- Repartitioning
- Filtering unnecessary records
- Pre-aggregating data

---

## 2.4 Google Cloud Platform (GCP) Interview Questions

### Question 1: Explain the GCP services you have worked with.

Prepare a clear explanation of each service, its purpose, and how you used it in your project.

Important services:

- Google Cloud Storage (GCS)
- BigQuery
- Dataproc
- Cloud Composer
- Pub/Sub
- Dataflow
- Cloud Logging
- Cloud Monitoring
- IAM

### Question 2: How do you use BigQuery and GCS in a data pipeline?

Explain a typical architecture:

1. Data is extracted from source systems.
2. Raw files are stored in GCS.
3. Data is processed using Dataproc or Dataflow.
4. Transformed data is loaded into BigQuery.
5. Business users consume the data through reporting and analytics tools.

### Question 3: Explain your experience with Dataproc.

Prepare:
- What is Dataproc?
- Dataproc clusters
- Spark jobs on Dataproc
- Cluster creation and configuration
- Autoscaling
- Ephemeral vs persistent clusters
- Cost optimization
- Job monitoring

### Question 4: Explain BigQuery architecture.

Important concepts:

- Serverless architecture
- Separation of storage and compute
- Distributed query execution
- Columnar storage
- Slots and query processing
- BigQuery datasets and tables
- Query execution and optimization

### Question 5: Explain BigQuery cost optimization techniques.

Prepare:
- Partitioned tables
- Clustered tables
- Avoid SELECT *
- Query only required columns
- Reduce scanned data
- Materialized views
- Monitor query usage
- Appropriate storage management

### Question 6: What is Cloud Composer?

Explain how Cloud Composer is used for workflow orchestration.

Important topics:
- Apache Airflow
- DAGs
- Tasks and dependencies
- Operators
- Sensors
- Scheduling
- Retries
- Monitoring and alerting

### Question 7: Explain different GCS storage classes.

Understand:
- Standard
- Nearline
- Coldline
- Archive

Prepare the use cases, retrieval costs, storage costs, and lifecycle management policies.

### Question 8: Design a real-time data pipeline for large-scale retail datasets with low latency.

Prepare an architecture covering:

- Source systems such as POS and e-commerce platforms
- Pub/Sub for event ingestion
- Dataflow for stream processing
- GCS for raw data storage
- BigQuery for analytical storage
- Cloud Composer for batch orchestration
- Cloud Monitoring for operational visibility

Be prepared to explain data quality, duplicate handling, fault tolerance, scalability, and latency requirements.

---

# 3. L2 – Technical Interview with Client

The second round focused more on project experience, architecture, implementation decisions, and real-world production challenges.

## 3.1 Project-Based Questions

### Question 1: Explain your project end-to-end.

Prepare a structured explanation covering:

1. Project business objective
2. Source systems
3. Data ingestion mechanism
4. Data processing and transformation
5. Data storage
6. Orchestration
7. Data quality checks
8. Monitoring and alerting
9. Downstream consumption

### Question 2: Explain the complete data flow from source to target.

Be prepared to draw and explain your architecture.

Example:

Source Systems → Ingestion → GCS → Dataproc/PySpark → BigQuery → Reporting Layer

### Question 3: What are your roles and responsibilities?

Discuss your actual contributions, such as:

- Developing ETL pipelines
- Writing SQL queries
- Building PySpark transformations
- Integrating cloud services
- Implementing incremental loads
- Performing data validation
- Troubleshooting production issues
- Optimizing pipeline performance

### Question 4: How do your pipelines run in production?

Prepare to explain:

- Scheduling
- Orchestration
- Dependency management
- Retry mechanisms
- Logging
- Monitoring
- Failure notifications
- Data reconciliation

### Question 5: How do you handle large volumes of data?

Discuss:
- Distributed processing
- Incremental loading
- Partitioning
- Parallel processing
- Efficient joins
- File format optimization
- Resource management

---

## 3.2 Production Support and Troubleshooting

### Question 6: What happens when a production pipeline fails?

Explain a systematic troubleshooting approach:

1. Identify the failed pipeline or task.
2. Check execution logs.
3. Identify the root cause.
4. Check source data availability.
5. Validate configurations and dependencies.
6. Fix the issue.
7. Rerun the failed task safely.
8. Validate the output.
9. Communicate the incident and document the RCA.

### Question 7: How do you troubleshoot production issues?

Prepare examples involving:

- Data quality failures
- Schema changes
- Job failures
- Memory errors
- Executor failures
- Data skew
- Slow-running queries
- Network or connectivity issues

### Question 8: How do you ensure data quality?

Important validation techniques:

- Null checks
- Duplicate checks
- Schema validation
- Data type validation
- Referential integrity
- Record count reconciliation
- Business rule validation
- Source-to-target reconciliation

### Question 9: How do you handle delayed or incomplete source data?

Prepare:
- Watermarking
- Incremental loading
- Late-arriving data handling
- Reprocessing strategies
- Retry mechanisms
- Data completeness checks
- Idempotent processing

---

## 3.3 Databricks Interview Questions

### Question 10: Explain your experience with GCP and Databricks.

Prepare how Databricks integrates with GCP services and how you use it for distributed data processing.

### Question 11: What is Z-Ordering in Databricks?

Explain how Z-Ordering co-locates related data values to improve data skipping and query performance.

Prepare:
- OPTIMIZE command
- ZORDER BY
- Data skipping
- Query performance
- When to use Z-Ordering
- Limitations and maintenance considerations

### Question 12: What is Auto Loader in Databricks? Explain its use cases.

Prepare:
- Incremental file ingestion
- CloudFiles
- Schema inference
- Schema evolution
- Checkpointing
- Exactly-once processing guarantees within supported configurations
- Handling newly arriving files
- Streaming and availableNow processing

### Question 13: How would you design a scalable pipeline for high-volume data?

Discuss:
- Distributed processing
- Partitioning
- Incremental ingestion
- Delta Lake
- Auto Loader
- Optimized joins
- Data quality
- Monitoring
- Fault tolerance

### Question 14: Explain partitioning and clustering in BigQuery with examples.

**Partitioning:**

Divides a table into smaller segments based on a partitioning column, such as transaction_date.

**Clustering:**

Organizes data based on selected columns to improve query efficiency.

Prepare examples using transaction_date, customer_id, and product_id.

---

# 4. Mocha EnglishPro Assessment

The assessment evaluated English communication and language proficiency.

The areas included:

1. English communication
2. Listening and comprehension
3. Grammar and language skills
4. Speaking ability
5. Communication clarity

**Preparation suggestions:**

- Practice speaking about your project in English.
- Improve technical explanation skills.
- Practice listening comprehension.
- Revise basic grammar.
- Practice answering questions confidently and clearly.

---

# 5. Documentation and Offer Process

After completing the interview rounds and assessment, the process moved to documentation and offer-related formalities.

The reported outcome of this interview experience was:

- Position: B2 – Consultant
- Experience: 3+ Years
- Reported CTC: 14 LPA
- Result: Selected

---

# 6. Important Preparation Strategy

For a Data Engineer with 3+ years of experience, preparing definitions alone is not enough.

You should be able to explain your project from beginning to end.

## Understand the Complete Data Engineering Lifecycle

**Source → Ingestion → Transformation → Storage → Orchestration → Data Quality → Monitoring → Downstream Consumption**

For every stage, prepare answers to these questions:

1. Why did you choose this technology?
2. How does it work internally?
3. What challenges did you face?
4. How did you optimize performance?
5. How do you handle failures?
6. How do you ensure data consistency?
7. How do you monitor the pipeline?
8. What would you improve in the architecture?

---

# 7. Final Interview Preparation Checklist

Before attending a similar Data Engineer interview, revise the following:

- [ ] SQL joins, CTEs and window functions
- [ ] Duplicate handling and ranking problems
- [ ] Indexing and query optimization
- [ ] CDC and SCD Types 0, 1, 2 and 3
- [ ] Materialized Views
- [ ] Spark architecture and execution flow
- [ ] Narrow vs Wide transformations
- [ ] Shuffle and data skew
- [ ] PySpark performance optimization
- [ ] GCP services and architecture
- [ ] BigQuery partitioning and clustering
- [ ] GCS storage classes and cost optimization
- [ ] Dataproc and Cloud Composer
- [ ] Databricks Auto Loader
- [ ] Z-Ordering and Delta Lake
- [ ] End-to-end project explanation
- [ ] Production troubleshooting
- [ ] Data quality and reconciliation
- [ ] Real-time pipeline architecture
- [ ] English communication practice

---

## Final Takeaway

The biggest takeaway from this interview experience is that companies expect Data Engineers to understand not only individual technologies but also how these technologies work together in real-world data platforms.

Focus on SQL, PySpark, GCP, Databricks, architecture design, and production troubleshooting.

**Don't just explain what you built. Explain why you built it, how it works, and how you handle challenges in production.**

---

**The Data Engineer**

Instagram: @decode.dataengineer

By Ashish Zope

*Learn. Build. Optimize. Grow.*