
<h1 align="center">PySpark fundamentals</h1>
<h3 align="center">PySpark Learning + Revision Roadmap – Part 1</h3>

## 1. What is PySpark?

> PySpark is the Python API for Apache Spark.
> 
> It is used to process and analyze very large amounts of data quickly by distributing the work across multiple computers.
> 
> Simple example:
> 
> - Python → Processes data mainly on one machine.
> - PySpark → Processes huge data using multiple machines.
> 
> PySpark = Python + Apache Spark
> 
> Commonly used in Data Engineering, ETL, Databricks, Big Data, and data processing.

--- 

## 2. Why is PySpark required?
> 
> PySpark is required when you need to process huge amounts of data efficiently.
> 
> ### Why PySpark?
> 
> - ⚡ Fast processing of large datasets.
> - 📊 Handles millions/billions of records.
> - 🖥️ Can use multiple machines together.
> - 🔄 Useful for ETL/Data Pipelines.
> - ☁️ Widely used with Databricks, AWS, and Azure.
> - 💼 Important skill for Data Engineers.
> 
> Example:
> 
> Processing 1 TB of customer data is difficult with normal Python/Pandas, but PySpark can distribute the work across multiple machines.


----


## 3. How does PySpark work internally?
> 
> Simple flow:
> 
> PySpark Code → Driver → Cluster Manager → Executors → Tasks → Result
> 
> 1. Driver – Runs your PySpark application and creates the execution plan.
> 2. Cluster Manager – Allocates resources to the application.
> 3. Executors – Perform the actual data processing.
> 4. Partitions – Divide data into smaller logical pieces.
> 5. Tasks – Process individual partitions.
> 6. Result – Processed data is returned or stored.
> 
> Example:
> 
> ```
>        1 TB Data
>            |
>        Partitions
>            |
>     -----------------
>     |       |       |
> Executor  Executor Executor
>    1        2       3
>     |       |       |
>   Part 1  Part 2  Part 3
>     |       |       |
>     -----------------
>            |
>      Final Result
> ```
> 
> 👉 Main idea: PySpark divides large datasets into partitions and processes them in parallel.


----


## 4. What is Apache Spark?
> 
> Apache Spark is an open-source distributed computing engine used for processing large-scale data.
> 
> It provides different libraries for data processing and analytics.
> 
> ### Main components of Apache Spark
> 
> - Spark Core – Basic execution engine.
> - Spark SQL – SQL queries and structured data processing.
> - Spark Streaming / Structured Streaming – Stream processing.
> - MLlib – Machine learning.
> - GraphX – Graph processing.
> 
> Example:
> 
> ```
>         Apache Spark
>              |
>     ---------------------
>     |         |         |
>  Spark SQL  MLlib    Streaming
>     |
>  DataFrame
>     |
>  Data Processing
> ```
> 
> 👉 Main idea: Apache Spark is the processing engine, and PySpark allows us to use it through Python.


----


## 5. What is SparkSession?
> 
> SparkSession is the entry point for working with Spark functionality using PySpark.
> 
> It allows us to create DataFrames, read files, execute SQL queries, and perform data operations.
> 
> ### Why is SparkSession required?
> 
> - Create DataFrames.
> - Read CSV, JSON, and Parquet files.
> - Execute SQL queries.
> - Access Spark functionality.
> - Manage Spark application configuration.
> 
> Example:
> 
> ```
> spark = SparkSession.builder \    .appName("AshishApplication") \    .getOrCreate()
> ```
> 
> 👉 Main idea: SparkSession is the starting point of a PySpark application.


----


## 6. What is a DataFrame in PySpark?
> 
> A DataFrame is a distributed collection of data organized into named columns and rows.
> 
> It is similar to a table in a database or a DataFrame in Pandas.
> 
> ### Example:
> 
> | employee_id | employee_name | salary |
> | ----------- | ------------- | ------ |
> | 101         | Rahul         | 50000  |
> | 102         | Amit          | 60000  |
> | 103         | Priya         | 70000  |
> 
> ### Why DataFrames?
> 
> - Store structured data.
> - Perform filtering and sorting.
> - Apply aggregations.
> - Join multiple datasets.
> - Process large datasets.
> 
> Example:
> 
> ```
> df = spark.createDataFrame(data, schema)df.show()
> ```
> 
> 👉 Main idea: DataFrame is one of the most commonly used structures in PySpark for data processing.


----


## 7. What is RDD in PySpark?
> 
> RDD (Resilient Distributed Dataset) is the basic distributed data structure in Apache Spark.
> 
> It is an immutable collection of objects distributed across multiple partitions.
> 
> ### Important characteristics
> 
> - Resilient – Can recover lost data using lineage.
> - Distributed – Data is distributed across multiple partitions.
> - Dataset – Collection of records.
> - Immutable – Existing RDD cannot be modified.
> 
> Example:
> 
> ```
> rdd = spark.sparkContext.parallelize([10, 20, 30, 40])rdd.collect()
> ```
> 
> Output:
> 
> ```
> [10, 20, 30, 40]
> ```
> 
> 👉 Main idea: RDD is a low-level distributed data structure, whereas DataFrames provide a higher-level structured API with query optimization.


----


## 8. What is the difference between RDD and DataFrame?
> 
> Both are used for distributed data processing, but they work differently.
> 
> ### RDD
> 
> - Low-level API.
> - Works with objects.
> - Does not have a predefined tabular schema.
> - Less automatic query optimization.
> 
> ### DataFrame
> 
> - High-level API.
> - Works with rows and named columns.
> - Supports schema.
> - Uses Catalyst Optimizer.
> - Generally preferred for structured data processing.
> 
> Example:
> 
> ```
> # RDDrdd = spark.sparkContext.parallelize([10, 20, 30])# DataFramedf = spark.createDataFrame(    [(10,), (20,), (30,)],    ["salary"])
> ```
> 
> 👉 Main idea: DataFrames are generally preferred for ETL pipelines because Spark can optimize their execution.


----


## 9. What is a Partition in PySpark?
> 
> A Partition is a logical division of data into smaller pieces.
> 
> Spark processes these partitions independently using tasks.
> 
> ### Why are partitions required?
> 
> - Enable parallel processing.
> - Distribute workloads.
> - Improve processing efficiency.
> - Allow multiple executors to process data simultaneously.
> 
> Example:
> 
> ```
>        Total Data
>            |
>     ----------------
>     |      |       |
>  Partition 1  Partition 2  Partition 3
>     |      |       |
>   Task 1  Task 2  Task 3
>     |      |       |
>     ----------------
>            |
>        Final Result
> ```
> 
> Example syntax:
> 
> ```
> df.rdd.getNumPartitions()
> ```
> 
> 👉 Main idea: Partitions help Spark process large datasets in parallel.


----


## 10. What is Parallel Processing in PySpark?
> 
> Parallel Processing means executing multiple tasks simultaneously instead of processing everything one by one.
> 
> PySpark uses partitions and executors to process data in parallel.
> 
> ### Example:
> 
> Suppose you have 100 million records.
> 
> - Without parallel processing → Data processing happens sequentially.
> - With parallel processing → Multiple partitions are processed simultaneously.
> 
> ```
>        100 Million Records
>                 |
>           Divide Data
>                 |
>        -------------------
>        |        |        |
>      Task 1   Task 2   Task 3
>        |        |        |
>        -------------------
>                 |
>           Final Result
> ```
> 
> 👉 Main idea: Parallel processing helps reduce processing time by utilizing multiple available resources.


----


## 11. What is a Transformation in PySpark?
> 
> A Transformation is an operation that creates a new DataFrame or RDD from an existing one.
> 
> Transformations are lazily evaluated.
> 
> ### Common Transformations
> 
> - `select()`
> - `filter()`
> - `where()`
> - `groupBy()`
> - `join()`
> - `distinct()`
> - `withColumn()`
> - `orderBy()`
> 
> Example:
> 
> ```
> filtered_df = df.filter(df.salary > 50000)
> ```
> 
> Here, Spark creates a new logical DataFrame representing the filtered data.
> 
> 👉 Main idea: Transformations define what operations need to be performed on the data.


----


## 12. What is an Action in PySpark?
> 
> An Action is an operation that triggers the execution of transformations.
> 
> Actions instruct Spark to execute the required computation and produce a result or output.
> 
> ### Common Actions
> 
> - `show()`
> - `collect()`
> - `count()`
> - `take()`
> - `first()`
> - `write()`
> 
> Example:
> 
> ```
> filtered_df = df.filter(df.salary > 50000)filtered_df.show()
> ```
> 
> Here:
> 
> - `filter()` → Transformation.
> - `show()` → Action.
> 
> 👉 Main idea: Actions trigger Spark execution.


----


## 13. What is Lazy Evaluation in PySpark?
> 
> Lazy Evaluation means Spark does not execute transformations immediately.
> 
> Instead, Spark records the operations and executes them when an action is called.
> 
> ### Example:
> 
> ```
> df1 = df.filter(df.salary > 50000)df2 = df1.select("employee_name", "salary")df2.show()
> ```
> 
> Execution flow:
> 
> ```
> filter()
>    |
> select()
>    |
> Logical Plan Created
>    |
> show() Called
>    |
> Execution Starts
>    |
> Result Generated
> ```
> 
> ### Why Lazy Evaluation?
> 
> - Optimizes query execution.
> - Avoids unnecessary computation.
> - Combines operations where possible.
> - Improves performance.
> 
> 👉 Main idea: Spark delays execution until an action requires a result.


----


## 14. What is DAG in PySpark?
> 
> DAG (Directed Acyclic Graph) represents the sequence of operations Spark needs to perform.
> 
> Spark creates a DAG based on the transformations defined in your program.
> 
> ### Why DAG is required?
> 
> - Tracks execution dependencies.
> - Helps organize processing stages.
> - Supports execution optimization.
> - Helps recover lost data using lineage.
> 
> Example:
> 
> ```
>       Read Data
>           |
>         Filter
>           |
>         Select
>           |
>        GroupBy
>           |
>         Write
> ```
> 
> 👉 Main idea: DAG represents the execution flow of operations in Spark.


----


## 15. What is Catalyst Optimizer in PySpark?
> 
> Catalyst Optimizer is Spark SQL's query optimization framework.
> 
> It optimizes DataFrame and SQL queries before execution.
> 
> ### Why is Catalyst Optimizer required?
> 
> - Optimizes query plans.
> - Removes unnecessary operations.
> - Pushes filters closer to data sources when possible.
> - Improves execution efficiency.
> - Selects optimized execution strategies.
> 
> Example:
> 
> ```
> df.filter(df.salary > 50000) \  .select("employee_name", "salary") \  .show()
> ```
> 
> Spark analyzes the operations and creates an optimized execution plan.
> 
> 👉 Main idea: Catalyst Optimizer helps Spark execute DataFrame and SQL operations efficiently.


----


## 16. What is Shuffle in PySpark?
> 
> Shuffle is the process of redistributing data across partitions, usually across executors.
> 
> It commonly happens when Spark needs to move related records together.
> 
> ### When does Shuffle happen?
> 
> - `groupBy()`
> - `join()`
> - `distinct()`
> - `repartition()`
> - Some `orderBy()` operations.
> 
> Example:
> 
> ```
> df.groupBy("department").count().show()
> ```
> 
> Spark may need to move records with the same department into the same output partition.
> 
> Simple flow:
> 
> ```
>    Executor 1       Executor 2
>        |                |
>     Records          Records
>        |                |
>        ------------------
>                |
>             Shuffle
>                |
>        ------------------
>        |                |
>   Department IT   Department HR
>        |                |
>        ------------------
>                |
>           Aggregation
> ```
> 
> 👉 Main idea: Shuffle moves data between partitions and can be expensive because of network and disk I/O.


----


## 17. What is Cache in PySpark?
> 
> Cache is used to store a DataFrame's computed partitions for reuse.
> 
> It helps avoid recomputing the same transformations repeatedly.
> 
> ### Why Cache?
> 
> - Reuse the same DataFrame.
> - Reduce repeated computation.
> - Improve performance for iterative operations.
> 
> Example:
> 
> ```
> df.cache()df.count()df.show()
> ```
> 
> The `count()` action materializes the cached DataFrame, and later operations can reuse the cached partitions.
> 
> To remove it:
> 
> ```
> df.unpersist()
> ```
> 
> 👉 Main idea: Cache is useful when the same DataFrame is used multiple times.


----


## 18. What is Persist in PySpark?
> 
> Persist is used to store a DataFrame or RDD using a specified storage level.
> 
> It provides more control over how Spark stores the data.
> 
> ### Why Persist?
> 
> - Reuse computed data.
> - Control storage strategy.
> - Reduce repeated calculations.
> - Support memory and disk storage options.
> 
> Example:
> 
> ```
> from pyspark import StorageLeveldf.persist(StorageLevel.MEMORY_AND_DISK)df.count()
> ```
> 
> To remove persisted data:
> 
> ```
> df.unpersist()
> ```
> 
> 👉 Main idea: Cache uses the default storage level, whereas Persist allows you to specify a storage level.


----


## 19. What is Schema in PySpark?
> 
> Schema defines the structure of a DataFrame.
> 
> It specifies column names and their data types.
> 
> ### Example:
> 
> | Column Name   | Data Type |
> | ------------- | --------- |
> | employee_id   | Integer   |
> | employee_name | String    |
> | salary        | Double    |
> 
> ### Why Schema?
> 
> - Defines column data types.
> - Maintains data structure.
> - Helps validate input data.
> - Avoids unnecessary schema inference.
> - Supports consistent ETL processing.
> 
> Example:
> 
> ```
> schema = "employee_id INT, employee_name STRING, salary DOUBLE"df = spark.createDataFrame(data, schema)
> ```
> 
> To check schema:
> 
> ```
> df.printSchema()
> ```
> 
> 👉 Main idea: Schema defines how data is structured inside a DataFrame.


----


## 20. What is ETL in PySpark?
> 
> ETL (Extract, Transform, Load) is a process used to move data from source systems to target systems after applying required transformations.
> 
> PySpark is commonly used to build large-scale ETL pipelines.
> 
> ### ETL Process
> 
> 1. Extract
> 
> Read data from different sources.
> 
> Examples:
> 
> - CSV files.
> - JSON files.
> - Databases.
> - APIs.
> - Cloud storage.
> 
> 2. Transform
> 
> Perform data processing.
> 
> Examples:
> 
> - Remove duplicates.
> - Handle null values.
> - Filter records.
> - Join datasets.
> - Apply aggregations.
> - Change data types.
> 
> 3. Load
> 
> Store processed data into the target system.
> 
> Examples:
> 
> - Parquet files.
> - Delta tables.
> - Databases.
> - Data warehouses.
> 
> Example PySpark ETL:
> 
> ```
> # Extractdf = spark.read.csv(    "employees.csv",    header=True,    inferSchema=True)# Transformdf = df.dropDuplicates(["employee_id"])df = df.filter(df.salary > 0)# Loaddf.write.mode("overwrite").parquet(    "output/employees")
> ```
> 
> ETL Flow:
> 
> ```
>        Source Data
>             |
>          Extract
>             |
>        PySpark DataFrame
>             |
>          Transform
>             |
>        Cleaned Data
>             |
>            Load
>             |
>       Target Database
> ```
> 
> 👉 Main idea: PySpark helps build scalable ETL pipelines to extract, transform, and load large amounts of data.
> 
> # Part 1 – Revision Checklist
> 
> Use this checklist to track your learning progress.
> 
> Your learning progress
> 
> ### 0/20
> 
> Q1. What is PySpark?
> 
> Q2. Why is PySpark required?
> 
> Q3. How PySpark works internally
> 
> Q4. What is Apache Spark?
> 
> Q5. What is SparkSession?
> 
> Q6. What is DataFrame?
> 
> Q7. What is RDD?
> 
> Q8. RDD vs DataFrame
> 
> Q9. What is Partition?
> 
> Q10. Parallel Processing
> 
> Q11. Transformation
> 
> Q12. Action
> 
> Q13. Lazy Evaluation
> 
> Q14. DAG
> 
> Q15. Catalyst Optimizer
> 
> Q16. Shuffle
> 
> Q17. Cache
> 
> Q18. Persist
> 
> Q19. Schema
> 
> Q20. ETL in PySpark
> 
> Reset progress
> 
> Suggested learning approach:
> 
> 1. Day 1 – Questions 1–5: PySpark fundamentals.
> 2. Day 2 – Questions 6–10: Data structures and architecture.
> 3. Day 3 – Questions 11–15: Execution and optimization.
> 4. Day 4 – Questions 16–20: Performance and ETL concepts.
> 5. Day 5 – Revise all 20 questions and practice coding.
> 
> Next: Part 2 can cover 20 more important topics, including Narrow vs Wide Transformations, Coalesce vs Repartition, Broadcast Join, Window Functions, UDF, Handling Nulls, Data Skew, AQE, Checkpointing, and more advanced PySpark concepts.