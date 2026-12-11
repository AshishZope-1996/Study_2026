

<h1 align="center">PySpark fundamentals</h1>
<!-- <h3 align="center">PySpark Learning + Revision Roadmap – Part 1</h3> -->

## 1. What Is PySpark?
> 
> **Definition:**  
> PySpark is the Python API for Apache Spark. It allows Python developers to process distributed data using Spark operations.
> 
> **Why Is It Required?**  
> Data Engineers use PySpark to read, transform, analyze, and write large datasets that are difficult to process efficiently on a single machine.
> 
> **How It Works:**  
> PySpark code describes operations on distributed DataFrames or RDDs. Spark creates an execution plan and runs tasks across partitions on available executor cores or machines.
> 
> **Example:**
> 
> ```python
> it_employees = employee_df.filter(
>     F.col("department") == "IT"
> )
> 
> it_employees.show()
> ```
> 
> **Important Points:**
> 
> - PySpark is the Python API for Apache Spark.
> - Spark can run in local mode or on a cluster.
> - PySpark is commonly used for ETL, analytics, and data pipelines.
> 
> **Main Idea:** PySpark brings Apache Spark distributed processing to Python.

---
 
## 2. Why Is PySpark Required?
> 
> **Definition:**  
> PySpark is required when a dataset or processing workload exceeds what a single-machine workflow can efficiently handle.
> 
> **Why Is It Required?**  
> It divides work across partitions and executors, supports scalable transformations, and integrates with batch and streaming data sources.
> 
> **Example:**  
> Processing 1 TB of customer events can include reading cloud files, removing invalid records, joining customer dimensions, aggregating events, and writing curated data.
> 
> ```text
> Customer events
>       |
>       v
> PySpark pipeline
>       |
>       +--> Validate
>       +--> Clean
>       +--> Join
>       +--> Aggregate
>       |
>       v
> Curated data
> ```
> 
> **Important Points:**
> 
> - PySpark is not always faster for small datasets.
> - Performance depends on partitioning, shuffle operations, cluster resources, and query design.
> - Spark is a processing engine, not a storage system.
> 
> **Main Idea:** Use PySpark when distributed processing provides scalability and practical performance.

---
 
## 3. How Does PySpark Work Internally?
> 
> **Definition:**  
> A PySpark application consists of a driver, executors, partitions, tasks, and optional cluster resource management.
> 
> **Execution Flow:**
> 
> ```text
> PySpark code
>      |
>      v
> Driver
>      |
>      v
> Cluster Manager
>      |
>      v
> Executors
>      |
>      v
> Tasks process partitions
>      |
>      v
> Result or target output
> ```
> 
> **Internal Working:**
> 
> 1. The driver creates the SparkSession and builds query plans.
> 2. The cluster manager allocates executor resources in cluster mode.
> 3. Executors run tasks and retain partitions when data is cached.
> 4. Spark divides data into partitions.
> 5. Tasks process partitions concurrently.
> 6. A shuffle moves data between partitions when required.

> **Important Points:**
> 
> - The driver coordinates the application.
> - Executors perform distributed task processing.
> - The cluster manager is responsible for resource allocation.
> - Local mode can use local threads instead of separate machines.
> 
> **Main Idea:** The driver plans work, executors process partitions, and tasks perform the computation.

---
 
## 4. What Is Apache Spark?
> 
> **Definition:**  
> Apache Spark is an open-source distributed computing engine for large-scale data processing.
> 
> **Why It Is Required:**  
> Spark provides batch processing, SQL, streaming, machine learning, and graph-related capabilities through a unified execution engine.
> 
> | Component | Purpose |
> | --- | --- |
> | Spark Core | Distributed execution foundation |
> | Spark SQL | Structured DataFrames and SQL queries |
> | Structured Streaming | Incremental stream processing |
> | MLlib | Distributed machine learning |
> | GraphX | Graph processing, mainly in Scala |
> 
> **Relationship:**
> 
> ```text
> PySpark
>    |
>    v
> Apache Spark Engine
>    |
>    v
> Cluster resources and external storage
> ```
> 
> **Main Idea:** Apache Spark is the engine, and PySpark is the Python API for it.

---
 
## 5. What Is SparkSession?
> 
> **Definition:**  
> `SparkSession` is the main entry point for Spark SQL and DataFrame functionality in PySpark.
> 
> **Why It Is Required:**  
> It creates DataFrames, reads and writes data, runs SQL queries, and provides access to Spark configuration.
> 
> **Example:**
> 
> ```python
> from pyspark.sql import SparkSession
> 
> spark = (
>     SparkSession.builder
>     .appName("AshishApplication")
>     .getOrCreate()
> )
> ```
> 
> **Important Points:**
> 
> - `appName()` assigns a readable application name.
> - `getOrCreate()` returns an existing session or creates a new one.
> - Managed notebooks may provide an existing `spark` object.
> 
> **Main Idea:** `SparkSession` is the starting point for a PySpark application.

---
 
## 6. What Is a DataFrame?
> 
> **Definition:**  
> A PySpark DataFrame is a distributed collection of rows organized into named columns with a schema.
> 
> **Example:**
> 
> ```python
> employee_df.select(
>     "employee_name",
>     "department",
>     "salary",
> ).show()
> ```
> 
> **Expected Output:**
> 
> ```text
> +-------------+----------+------+
> |employee_name|department|salary|
> +-------------+----------+------+
> |Rahul        |IT        |50000 |
> |Amit         |HR        |60000 |
> |Priya        |IT        |70000 |
> |Neha         |Finance   |55000 |
> +-------------+----------+------+
> ```
> 
> **Important Points:**
> 
> - DataFrames use named columns and structured types.
> - Spark optimizes DataFrame operations through Catalyst.
> - Row order is not guaranteed unless `orderBy()` is used.
> 
> **Main Idea:** DataFrames provide a structured, optimized API for distributed data processing.

---
 
## 7. What Is an RDD?
> 
> **Definition:**  
> An RDD, or Resilient Distributed Dataset, is Spark's low-level distributed collection of records.
> 
> **Why It Is Required:**  
> RDDs provide fine-grained control for specialized workloads that do not fit the structured DataFrame API.
> 
> **How It Works:**
> 
> - Data is divided into partitions.
> - RDD transformations create a logical lineage.
> - If a partition is lost, Spark can recompute it from the lineage.
> 
> **Example:**
> 
> ```python
> numbers_rdd = spark.sparkContext.parallelize(
>     [10, 20, 30, 40]
> )
> 
> squared_rdd = numbers_rdd.map(
>     lambda number: number * number
> )
> 
> print(squared_rdd.collect())
> ```
> 
> **Output:**
> 
> ```text
> [100, 400, 900, 1600]
> ```
> 
> **Important Points:**
> 
> - RDDs are immutable.
> - RDDs do not have a named-column schema like DataFrames.
> - `collect()` sends results to the driver and should be used only for small results.
> 
> **Main Idea:** RDD is the low-level distributed API, while DataFrame is the preferred structured API.

---
 
## 8. RDD vs DataFrame
> 
> **Difference:**
> 
> | Feature | RDD | DataFrame |
> | --- | --- | --- |
> | API level | Low level | High level |
> | Data representation | Python or JVM objects | Rows with named columns |
> | Schema | Not required | Schema is available |
> | Optimization | Less automatic | Catalyst optimization |
> | Common use | Specialized processing | ETL and analytics |
> 
> **Example:**
> 
> ```python
> # RDD
> salary_rdd = spark.sparkContext.parallelize(
>     [50000, 60000, 70000]
> )
> 
> # DataFrame
> salary_df = spark.createDataFrame(
>     [(50000,), (60000,), (70000,)],
>     ["salary"],
> )
> ```
> 
> **Main Idea:** Use DataFrames for structured data and RDDs only when low-level control is needed.

---
 
## 9. What Is a Partition?
> 
> **Definition:**  
> A partition is a logical division of a dataset that Spark can process as an independent unit.
> 
> **Why It Is Required:**  
> Partitions enable parallel task execution and control how data is distributed across executors.
> 
> **Example:**
> 
> ```python
> print(
>     "Partitions:",
>     employee_df.rdd.getNumPartitions(),
> )
> ```
> 
> **Flow:**
> 
> ```text
> DataFrame
>    |
>    +--> Partition 1 --> Task
>    +--> Partition 2 --> Task
>    +--> Partition 3 --> Task
> ```
> 
> **Important Points:**
> 
> - A partition is not a physical machine.
> - Too few partitions reduce parallelism.
> - Too many small partitions increase scheduling overhead.
> - `repartition()` changes partition count and commonly causes a shuffle.
> 
> **Main Idea:** Partitions are the units Spark schedules for parallel processing.

---
 
## 10. What Is Parallel Processing?
> 
> **Definition:**  
> Parallel processing executes multiple independent tasks concurrently.
> 
> **Why It Is Required:**  
> It allows Spark to process different partitions at the same time instead of processing the entire dataset sequentially.
> 
> **Example:**
> 
> ```text
> 100 Million Rows
>        |
>    Partitions
>        |
>  +-----+-----+
>  |     |     |
> Task1 Task2 Task3
>  |     |     |
>  +-----+-----+
>        |
>  Final Result
> ```
> 
> **Important Points:**
> 
> - Available executor cores limit parallel execution.
> - The number of partitions affects scheduling opportunities.
> - Data skew can leave some tasks slower than others.
> 
> **Main Idea:** Spark achieves parallelism by scheduling partition-level tasks across available resources.

---
 
## 11. What Is a Transformation?
> 
> **Definition:**  
> A transformation creates a new DataFrame or RDD from an existing distributed collection.
> 
> **Examples:** `select()`, `filter()`, `where()`, `groupBy()`, `join()`, `distinct()`, `withColumn()`, and `orderBy()`.
> 
> **Example:**
> 
> ```python
> high_salary_df = employee_df.filter(
>     F.col("salary") > 55000
> )
> ```
> 
> This operation creates a logical filtered DataFrame without immediately executing the computation.
> 
> **Important Points:**
> 
> - Transformations are lazy in Spark's DataFrame and RDD APIs.
> - Transformations do not modify the original DataFrame.
> - Wide transformations such as joins and aggregations may require shuffles.
> 
> **Main Idea:** Transformations describe operations without immediately producing the final result.

---
 
## 12. What Is an Action?
> 
> **Definition:**  
> An action requests a result or output and triggers Spark to execute the transformations needed for that request.
> 
> **Common Actions:** `show()`, `count()`, `collect()`, `take()`, `first()`, and `write()`.
> 
> **Example:**
> 
> ```python
> # Transformation
> high_salary_df = employee_df.filter(
>     F.col("salary") > 55000
> )
> 
> # Action
> high_salary_df.show()
> ```
> 
> **Important Points:**
> 
> - `show()` displays a limited number of rows.
> - `count()` returns a result to the driver.
> - `collect()` must be limited to small results.
> - `write()` starts output processing.
> 
> **Main Idea:** Actions trigger computation and produce or write the requested result.

---
 
## 13. What Is Lazy Evaluation?
> 
> **Definition:**  
> Lazy evaluation means Spark delays the execution of most transformations until an action is called.
> 
> **Example:**
> 
> ```python
> filtered_df = employee_df.filter(
>     F.col("salary") > 55000
> )
> 
> selected_df = filtered_df.select(
>     "employee_name",
>     "salary",
> )
> 
> # Action starts execution
> selected_df.show()
> ```
> 
> **Execution Flow:**
> 
> ```text
> filter()
>    |
>    v
> select()
>    |
>    v
> Create logical plan
>    |
>    v
> show() action
>    |
>    v
> Execute optimized plan
> ```
> 
> **Important Points:**
> 
> - Lazy evaluation allows query optimization.
> - Spark may combine, reorder, or remove operations.
> - An action can execute the same reusable source repeatedly unless data is cached or persisted.
> 
> **Main Idea:** Spark builds a plan and executes transformations when an action requires a result.

---
 
## 14. What Is a DAG?
> 
> **Definition:**  
> A DAG, or Directed Acyclic Graph, represents the dependencies between Spark operations.
> 
> **Why It Is Required:**  
> Spark uses the DAG to separate stages, schedule tasks, and determine when shuffle boundaries are needed.
> 
> **Example:**
> 
> ```text
> Read data
>    |
>    v
> Filter
>    |
>    v
> Select
>    |
>    v
> Group by
>    |
>    v
> Write
> ```
> 
> **Important Points:**
> 
> - The DAG has dependency direction and no circular loops.
> - Shuffle operations often separate stages.
> - Spark lineage can help recompute lost partitions.
> 
> **Main Idea:** The DAG describes the dependency graph used to plan and execute a Spark job.

---
 
## 15. What Is the Catalyst Optimizer?
> 
> **Definition:**  
> Catalyst is Spark SQL's query optimizer for DataFrames and SQL.
> 
> **Why It Is Required:**  
> Catalyst converts a logical DataFrame query into an efficient physical execution plan.
> 
> **Example:**
> 
> ```python
> result_df = (
>     employee_df
>     .filter(F.col("salary") > 55000)
>     .select("employee_name", "salary")
> )
> 
> result_df.explain("formatted")
> ```
> 
> **Important Points:**
> 
> - Catalyst mainly optimizes structured Spark SQL and DataFrame operations.
> - It can apply rules such as predicate pushdown and column pruning.
> - `explain()` displays the plan but does not prove end-to-end performance.
> 
> **Main Idea:** Catalyst creates and improves the execution plan for structured Spark queries.

---
 
## 16. What Is a Shuffle?
> 
> **Definition:**  
> A shuffle redistributes data across partitions so records that share a key can be processed together.
> 
> **Why It Happens:**
> 
> - `groupBy()`
> - `join()`
> - `distinct()`
> - `repartition()`
> - `orderBy()` in distributed execution
> 
> **Example:**
> 
> ```python
> department_count_df = (
>     employee_df
>     .groupBy("department")
>     .count()
> )
> 
> department_count_df.show()
> ```
> 
> **Shuffle Flow:**
> 
> ```text
> Input partitions
>       |
>       v
> Redistribute by department
>       |
>       v
> Aggregate records
> ```
> 
> **Important Points:**
> 
> - Shuffles involve network, serialization, and disk activity.
> - They are not always avoidable.
> - Filter early and select required columns to reduce data movement.
> 
> **Main Idea:** Shuffle moves related data together across partitions and can be expensive.

---
 
## 17. What Is Cache?
> 
> **Definition:**  
> `cache()` stores computed DataFrame partitions for reuse using Spark's default storage level.
> 
> **Why It Is Required:**  
> It can prevent repeated recomputation when the same DataFrame is used multiple times.
> 
> **Example:**
> 
> ```python
> it_df = employee_df.filter(
>     F.col("department") == "IT"
> ).cache()
> 
> # Materializes cached partitions
> it_df.count()
> 
> # Reuses the cache
> it_df.show()
> 
> # Releases cached partitions
> it_df.unpersist()
> ```
> 
> **Important Points:**
> 
> - `cache()` is lazy; an action triggers partition materialization.
> - Caching consumes executor memory or disk.
> - It is useful for reused, expensive transformations.
> 
> **Main Idea:** Cache can improve reuse but consumes cluster storage.

---
 
## 18. What Is Persist?
> 
> **Definition:**  
> `persist()` stores a DataFrame or RDD using a selected storage level.
> 
> **Why It Is Required:**  
> It gives you control over whether computed partitions remain in memory, disk, or both.
> 
> **Example:**
> 
> ```python
> from pyspark import StorageLevel
> 
> reusable_df = employee_df.filter(
>     F.col("salary") > 50000
> ).persist(StorageLevel.MEMORY_AND_DISK)
> 
> reusable_df.count()
> reusable_df.show()
> 
> reusable_df.unpersist()
> ```
> 
> **Important Points:**
> 
> - `cache()` uses a default persistence level.
> - `persist()` accepts an explicit storage level.
> - Spark can recompute evicted partitions from lineage.
> 
> **Main Idea:** `persist()` provides storage-level control, while `cache()` uses the default level.

---
 
## 19. What Is a Schema?
> 
> **Definition:**  
> A schema defines column names, data types, and nullability in a DataFrame.
> 
> **Why It Is Required:**  
> An explicit schema provides predictable ingestion behavior and helps validate data structure.
> 
> **Example:**
> 
> ```python
> from pyspark.sql.types import (
>     IntegerType,
>     StringType,
>     StructField,
>     StructType,
> )
> 
> schema = StructType([
>     StructField("employee_id", IntegerType(), False),
>     StructField("employee_name", StringType(), False),
>     StructField("salary", IntegerType(), True),
> ])
> 
> data = [
>     (101, "Rahul", 50000),
>     (102, "Amit", 60000),
> ]
> 
> typed_df = spark.createDataFrame(
>     data,
>     schema,
> )
> 
> typed_df.printSchema()
> ```
> 
> **Schema Output:**
> 
> ```text
> root
>  |-- employee_id: integer (nullable = false)
>  |-- employee_name: string (nullable = false)
>  |-- salary: integer (nullable = true)
> ```
> 
> **Important Points:**
> 
> - Explicit schemas are suitable for predictable production pipelines.
> - Schema inference adds an extra scan for some file formats.
> - Nullability and real data-quality validation are separate concerns.
> 
> **Main Idea:** A schema tells Spark how to interpret DataFrame data.

---
 
## 20. What Is ETL in PySpark?
> 
> **Definition:**  
> ETL means Extract, Transform, and Load. It extracts raw data, applies transformations, and writes curated data to a target.
> 
> **Example:**
> 
> ```python
> # Extract
> source_df = spark.read.csv(
>    "input/employees.csv",
>    header=True,
>    inferSchema=True,
> )
> 
> # Transform
> clean_df = (
>    source_df
>    .dropDuplicates(["employee_id"])
>    .filter(F.col("salary") > = 0)
>    .withColumn(
>        "employee_name",
>        F.trim(F.col("employee_name")),
>    )
> )
> 
> # Load
> clean_df.write.mode("overwrite").parquet(
>    "output/employees"
> )
> ```
> 
> **ETL Flow:**
> 
> ```text
> Source
>  |
>  v
> Extract
>  |
>  v
> Clean and Transform
>  |
>  v
> Load
>  |
>  v
> Target
> ```
> 
> **Important Points:**
> 
> - ETL uses Spark for extraction, transformation, and loading.
> - ELT loads raw data first and transforms it in the target environment.
> - A full overwrite replaces destination data and should be intentional.
> - Production pipelines need schema, data-quality, retry, and audit controls.
> 
> **Main Idea:** PySpark ETL converts raw data into trusted target data at scale.
> 
> ---

## Part 1 - Revision Checklist

- [ ] Q1. What is PySpark?
- [ ] Q2. Why is PySpark required?
- [ ] Q3. How does PySpark work internally?
- [ ] Q4. What is Apache Spark?
- [ ] Q5. What is SparkSession?
- [ ] Q6. What is a DataFrame?
- [ ] Q7. What is an RDD?
- [ ] Q8. RDD vs DataFrame
- [ ] Q9. What is a partition?
- [ ] Q10. What is parallel processing?
- [ ] Q11. What is a transformation?
- [ ] Q12. What is an action?
- [ ] Q13. What is lazy evaluation?
- [ ] Q14. What is a DAG?
- [ ] Q15. What is the Catalyst Optimizer?
- [ ] Q16. What is a shuffle?
- [ ] Q17. What is cache?
- [ ] Q18. What is persist?
- [ ] Q19. What is a schema?
- [ ] Q20. What is ETL in PySpark?

## Suggested Learning Plan

1. **Day 1:** Questions 1-5 - Spark fundamentals.
2. **Day 2:** Questions 6-10 - Data structures and partitions.
3. **Day 3:** Questions 11-15 - Execution and optimization.
4. **Day 4:** Questions 16-20 - Shuffles, caching, schema, and ETL.
5. **Day 5:** Revise all questions and execute the examples.

**Interview Tip:** Explain the concept, state why it is used, and mention one practical limitation or trade-off.
