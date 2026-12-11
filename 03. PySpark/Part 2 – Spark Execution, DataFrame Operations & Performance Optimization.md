<h1 align="center">PySpark Fundamentals</h1>
<h3 align="center">PySpark Learning + Revision Roadmap – Part 2</h3>

## Q21. What is a Spark Job?

> **Explanation**
>
> A Spark Job is created when an action is executed on a DataFrame or RDD.
> Actions such as `count()`, `collect()`, and `show()` trigger Spark execution.
>
> **Example**
>
> ```python
> df.count()
> ```
>
> When this action runs, Spark creates a job to process the required data.
>
> **Main Idea**
>
> An action triggers the execution of a Spark Job.

---

## Q22. What is a Stage in Spark?

> **Explanation**
>
> A Stage is a group of tasks that Spark executes together.
> Spark divides a job into multiple stages based on shuffle boundaries.


> **Example**
>
> ```python
> df.groupBy("department").count().show()
> ```
>
> Spark may create multiple stages because `groupBy()` requires data to be shuffled.
>
> **Main Idea**
>
> A Spark Job can contain multiple stages.

---

## Q23. What is a Task in Spark?

> **Explanation**
>
> A Task is the smallest unit of work in Spark execution.
> Each task processes one partition of data.
>
> **Example**
>
> If a stage has four partitions, Spark generally creates four tasks for that stage.
>
> **Main Idea**
>
> One task processes one partition within a stage.

---

## Q24. What is the difference between Job, Stage, and Task?

> **Explanation**
>
> Spark uses three important execution concepts:
>
> - **Job:** Created when an action is executed.
> - **Stage:** A group of tasks separated by shuffle boundaries.
> - **Task:** Processes one partition of data.
>
> **Example**
>
> ```python
> df.groupBy("department").count().show()
> ```
>
> This action triggers a job. Spark divides the work into stages, and each stage contains tasks.
>
> **Main Idea**
>
> Job to Stage to Task is the basic Spark execution hierarchy.

---

## Q25. What is a Driver in Spark?

> **Explanation**
>
> The Driver is the main process responsible for managing Spark application execution.
>
> Its responsibilities include:
>
> - Creating the `SparkSession`.
> - Building the execution plan.
> - Scheduling jobs and tasks.
> - Coordinating executors.


> **Example**
>
> ```python
> spark = (
>     SparkSession.builder
>     .appName("AshishApplication")
>     .getOrCreate()
> )
> ```
>
> The application uses the Spark Driver to coordinate execution.
>
> **Main Idea**
>
> The Driver coordinates the Spark application.

---

## Q26. What is an Executor in Spark?

> **Explanation**
>
> Executors are processes that run on worker nodes.
>
> Their responsibilities include:
>
> - Executing assigned tasks.
> - Processing data partitions.
> - Storing cached data.
> - Returning task results to the Driver.
>
> **Example**
>
> If Spark assigns four tasks to available executor resources, those tasks process their assigned partitions.


---

## Q27. What is a Cluster Manager?

> **Explanation**
>
> A Cluster Manager manages and allocates resources across a Spark cluster.
> It helps Spark obtain resources such as CPU and memory.
>
> Common cluster managers include:
>
> - Standalone
> - YARN
> - Kubernetes
>
> **Example**
>
> A Spark application running on YARN requests resources through the YARN cluster manager.
>
> **Main Idea**
>
> The Cluster Manager manages cluster resources for Spark applications.

---

## Q28. What are Narrow and Wide Transformations?

> **Explanation**
>
> Spark transformations are broadly classified into two types.
>
> **Narrow Transformation**
>
> Each output partition depends on a limited number of input partitions.


> Examples:
>
> - `filter()`
> - `select()`
> - `map()`
>
> **Wide Transformation**
>
> An output partition may depend on data from multiple input partitions. This often requires a shuffle.
>
> Examples:
>
> - `groupBy()`
> - `distinct()`
> - `repartition()`
>
> **Example**
>
> Narrow transformation:
>
> ```python
> df.filter(df.salary > 30000)
> ```
>
> Wide transformation:
>
> ```python
> df.groupBy("department").count()
> ```
>
> **Main Idea**
>
> Narrow transformations avoid shuffle between partitions, while wide transformations generally require shuffle.

---

## Q29. What is Repartition in PySpark?

> **Explanation**
>
> `repartition()` is used to increase or decrease the number of partitions.
> It performs a shuffle to redistribute data across partitions.
>
> **Example**
>
> ```python
> df = df.repartition(10)
> ```
>
> This redistributes the DataFrame into ten partitions.
>
> **Main Idea**
>
> Use `repartition()` when you need to redistribute data or change the partition count with full redistribution.

---

## Q30. What is Coalesce in PySpark?

> **Explanation**
>
> `coalesce()` is commonly used to reduce the number of partitions with less data movement than a full repartition.
> It generally avoids a full shuffle when reducing partitions.



> **Example**
>
> ```python
> df = df.coalesce(2)
> ```
>
> This reduces the DataFrame to two partitions.
>
> **Main Idea**
>
> Use `coalesce()` when reducing partitions without requiring a full redistribution.

---

## Q31. What is a Broadcast Join?

> **Explanation**
>
> A Broadcast Join is an optimization used when one DataFrame is small enough to be sent to all relevant executors.
> Instead of shuffling both DataFrames, Spark broadcasts the smaller DataFrame.
>
> **Example**
>
> ```python
> from pyspark.sql.functions import broadcast
>
> result = large_df.join(
>     broadcast(small_df),
>     "department_id",
>     "inner"
> )
> ```


> **Main Idea**
>
> A Broadcast Join can reduce shuffle when joining a large DataFrame with a suitably small DataFrame.

---

## Q32. What are the different types of Joins in PySpark?

> **Explanation**
>
> Joins combine data from two DataFrames based on a common column or condition.
>
> Common join types include:
>
> - Inner Join
> - Left Join
> - Right Join
> - Full Outer Join
> - Left Semi Join
> - Left Anti Join
> - Cross Join
>
> **Example**
>
> ```python
> result = employee_df.join(
>     department_df,
>     "department_id",
>     "inner"
> )
> ```
>
> **Main Idea**
>
> Choose a join type based on which records you need from both DataFrames.

---

## Q33. What is a Window Function in PySpark?

> **Explanation**
>
> Window Functions perform calculations across a group of related rows without combining those rows into a single result.
>
> Common use cases include:
>
> - Ranking records.
> - Finding the latest record.
> - Calculating running totals.
> - Identifying duplicates.
>
> **Example**
>
> ```python
> from pyspark.sql.functions import row_number
> from pyspark.sql.window import Window
>
> window_spec = (
>     Window
>     .partitionBy("department")
>     .orderBy("salary")
> )
>
> result = df.withColumn(
>     "row_num",
>     row_number().over(window_spec)
> )
> ```
>
> **Main Idea**
>
> Window Functions perform calculations across related rows while preserving individual rows.

---

## Q34. How do you remove duplicate records in PySpark?

> **Explanation**
>
> PySpark provides `dropDuplicates()` to remove duplicate records.
> You can specify the columns used to identify duplicates.
>
> **Example**
>
> ```python
> result = df.dropDuplicates(["employee_id"])
> ```
>
> This keeps one record for each `employee_id`.
>
> **Main Idea**
>
> Use `dropDuplicates()` when you need to remove duplicate records based on selected columns.

---

## Q35. How do you handle NULL values in PySpark?

> **Explanation**
>
> PySpark provides functions to identify, replace, and remove NULL values.
>
> Common methods include:
>
> - `isNull()`
> - `isNotNull()`
> - `fillna()`
> - `dropna()`
>
> **Example**
>
> Replace NULL values:
>
> ```python
> result = df.fillna({
>     "salary": 0,
>     "department": "Unknown"
> })
> ```
>
> Remove records containing NULL values:
>
> ```python
> result = df.dropna()
> ```
>
> **Main Idea**
>
> Use `fillna()` to replace NULL values and `dropna()` to remove rows containing NULL values.

---

## Q36. What is the difference between Built-in Functions and UDFs?

> **Explanation**
>
> **Built-in Functions**
>
> Functions are already available in PySpark.
>
> Examples:
>
> - `upper()`
> - `lower()`
> - `substring()`
> - `concat()`
> - `when()`
>
> **UDF (User Defined Function)**
>
> A UDF is a custom function created by a developer to implement logic that is not conveniently available through built-in functions.
>
> **Example**
>
> ```python
> from pyspark.sql.functions import upper
>
> result = df.withColumn(
>     "name_upper",
>     upper(df.name)
> )
> ```
>
> **Main Idea**
>
> Prefer built-in functions when possible because Spark can optimize them more effectively than regular Python UDFs.

---

## Q37. What is the Explode Function in PySpark?

> **Explanation**
>
> `explode()` converts elements of an array or map column into separate rows.
> It is useful when working with nested or complex data.
>
> **Example**
>
> ```python
> from pyspark.sql.functions import explode
>
> result = df.select(
>     "employee_id",
>     explode("skills").alias("skill")
> )
> ```
>
> If one employee has three skills, the output contains three rows for that employee.
>
> **Main Idea**
>
> Use `explode()` to convert array or map elements into rows.

---

## Q38. What is the Explain Plan in PySpark?

> **Explanation**
>
> `explain()` displays the execution plan of a DataFrame.
> It helps developers understand how Spark plans to execute operations.
>
> **Example**
>
> ```python
> df.groupBy("department").count().explain()
> ```
>
> You can use `explain()` to inspect:
>
> - The logical plan.
> - The optimized logical plan.
> - The physical execution plan.
>
> **Main Idea**
>
> Use `explain()` to understand and troubleshoot Spark execution plans.

---

## Q39. What are the common File Formats supported by PySpark?

> **Explanation**
>
> PySpark supports several file formats for reading and writing data.
>
> Common formats include:
>
> - CSV
> - JSON
> - Parquet
> - ORC
> - Avro
> - Text
>
> **Example**
>
> Read a CSV file:
>
> ```python
> df = spark.read.csv(
>     "employees.csv",
>     header=True,
>     inferSchema=True
> )
> ```
>
> Read a Parquet file:
>
> ```python
> df = spark.read.parquet("employees.parquet")
> ```
>
> **Main Idea**
>
> Choose a file format based on data structure, storage requirements, and processing needs.
> Parquet is commonly used for analytical workloads because it is columnar.

---

## Q40. What are the different Write Modes in PySpark?

> **Explanation**
>
> Write modes define what happens when the output path already contains data.
>
> Common write modes:
>
> - `overwrite`: Replaces existing data.
> - `append`: Adds data to existing data.
> - `ignore`: Does nothing if the destination already exists.
> - `error`: Raises an error if the destination already exists.
>
> **Example**
>
> Overwrite existing data:
>
> ```python
> df.write.mode("overwrite").parquet(
>     "output/employees"
> )
> ```
>
> Append data:
>
> ```python
> df.write.mode("append").parquet(
>     "output/employees"
> )
> ```
>
> **Main Idea**
>
> Choose the correct write mode to control how existing data is handled.

---

# Part 2 - Quick Revision Checklist

- [ ] Spark Job
- [ ] Spark Stage
- [ ] Spark Task
- [ ] Job vs Stage vs Task
- [ ] Driver
- [ ] Executor
- [ ] Cluster Manager
- [ ] Narrow vs Wide Transformations
- [ ] Repartition
- [ ] Coalesce
- [ ] Broadcast Join
- [ ] Join Types
- [ ] Window Functions
- [ ] Remove Duplicates
- [ ] NULL Handling
- [ ] Built-in Functions vs UDF
- [ ] Explode
- [ ] Explain Plan
- [ ] File Formats
- [ ] Write Modes

---

> **Learning Tip**
>
> Do not just memorize these concepts. Practice each topic using a small employee dataset.
> Try to understand what Spark does internally when you execute each operation.

**Next:** Part 3 - Advanced PySpark, Performance Tuning, Optimization Techniques and Real-World ETL Scenarios.
