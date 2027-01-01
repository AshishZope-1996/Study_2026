# PySpark Interview Questions and Answers – Complete Guide

Below is a comprehensive collection of frequently asked PySpark interview questions, covering Fresher, Intermediate, and Experienced Data Engineer levels.

Since PySpark is heavily used in Data Engineering roles, I've included conceptual, scenario-based, coding, SQL, optimization, and real-world production questions.

## 1. PySpark Basic Interview Questions

### 1. What is Apache Spark?
### 2. What is PySpark?
### 3. What are the advantages of PySpark over Pandas?
### 4. What is the difference between Spark and Hadoop?
### 5. Explain Spark architecture.
### 6. What are Driver and Executor in Spark?
### 7. What is SparkSession?
### 8. What is SparkContext?
### 9. What is the difference between SparkSession and SparkContext?
### 10. What are transformations and actions in PySpark?
### 11. What is lazy evaluation?
### 12. What is DAG in Spark?
### 13. What is the difference between narrow and wide transformations?
### 14. What is RDD?
### 15. What is DataFrame in PySpark?
### 16. What is the difference between RDD and DataFrame?
### 17. What is Catalyst Optimizer?
### 18. What is Tungsten Execution Engine?
### 19. What is partitioning in Spark?
### 20. What is the difference between `repartition()` and `coalesce()`?

## 2. PySpark DataFrame Interview Questions

1. How do you create a DataFrame in PySpark?
2. How do you define a custom schema?
3. How do you read CSV, JSON, Parquet and ORC files?
4. How do you write a DataFrame into Parquet?
5. What is the difference between `select()` and `selectExpr()`?
6. What is the difference between `withColumn()` and `withColumnRenamed()`?
7. How do you drop duplicate records?
8. What is the difference between `distinct()` and `dropDuplicates()`?
9. How do you handle NULL values?
10. What is the difference between `isNull()` and `isNotNull()`?
11. How do you filter records using multiple conditions?
12. What is the difference between `filter()` and `where()`?
13. How do you add a new column?
14. How do you cast a column into another datatype?
15. How do you sort data in ascending and descending order?
16. How do you perform groupBy and aggregation?
17. How do you rename multiple columns?
18. How do you union two DataFrames?
19. Difference between `union()` and `unionByName()`?
20. How do you explode an array column?

## 3. PySpark Joins Interview Questions

Frequently asked

1. What are different types of joins in PySpark?
2. Explain Inner Join, Left Join, Right Join and Full Outer Join.
3. What is Left Anti Join?
4. What is Left Semi Join?
5. What is Cross Join?
6. What is Broadcast Join?
7. What is Sort Merge Join?
8. What is Shuffle Hash Join?
9. What is the difference between Broadcast Join and Sort Merge Join?
10. How do you handle duplicate column names after joining?
11. How do you join two DataFrames using multiple conditions?
12. How do you identify records present in one DataFrame but missing in another?
13. How do you optimize joins when one DataFrame is very large and another is small?
14. What is a Skewed Join?
15. How do you handle data skew during joins?

## 4. PySpark Scenario-Based Interview Questions

Important for experienced candidates

These questions test your actual project experience.

Q1. Find the second-highest salary from an employee DataFrame.

Q2. Find the highest salary department-wise.

Q3. Find duplicate records based on employee ID.

Q4. Remove duplicate records while retaining the latest record based on updated timestamp.

Q5. Find employees whose salary is greater than their department's average salary.

Q6. Find the top 3 highest-paid employees in each department.

Q7. Find customers who placed orders but never made payments.

Q8. Find missing IDs between two DataFrames.

Q9. Find the running total of sales for each customer.

Q10. Find the first and last transaction for each customer.

Q11. How would you process a 500 GB CSV file efficiently?

Q12. Your Spark job is running very slowly. How would you troubleshoot it?

Q13. One partition contains 80% of your data. How would you solve this problem?

Q14. Your Spark application is failing with an OutOfMemoryError. How would you debug it?

Q15. You have 100 small files. How would you optimize reading them?

Q16. How would you implement incremental data loading using PySpark?

Q17. How would you implement SCD Type 1 and Type 2 using PySpark?

Q18. How would you handle late-arriving data?

Q19. How would you handle schema evolution in a data pipeline?

Q20. How would you implement an idempotent PySpark pipeline?

## 5. PySpark Coding Interview Questions

Here are practical coding problems you should be able to solve without assistance.

### Question 1: Remove duplicates and retain the latest record

Input:

| emp_id | name | salary | updated_date |
| ------ | ---- | ------ | ------------ |
| 101    | Amit | 30000  | 2025-01-01   |
| 101    | Amit | 40000  | 2025-02-01   |
| 102    | Raj  | 50000  | 2025-01-05   |
| 102    | Raj  | 55000  | 2025-03-01   |

Expected output:

| emp_id | name | salary | updated_date |
| ------ | ---- | ------ | ------------ |
| 101    | Amit | 40000  | 2025-02-01   |
| 102    | Raj  | 55000  | 2025-03-01   |

Solution:

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = Window.partitionBy("emp_id") \
    .orderBy(F.col("updated_date").desc())

result = (
    df.withColumn("rn", F.row_number().over(window_spec))
      .filter(F.col("rn") == 1)
      .drop("rn")
)
```

### Question 2: Find the second-highest salary

```python
from pyspark.sql import functions as F

result = (
    df.select("salary")
      .distinct()
      .orderBy(F.col("salary").desc())
      .limit(2)
)

result.show()
```

For exactly the second-highest salary, select the second row using `row_number()` or `dense_rank()`.

### Question 3: Department-wise highest salary

```python
from pyspark.sql import functions as F

result = (
    df.groupBy("department")
      .agg(F.max("salary").alias("max_salary"))
)

result.show()
```

### Question 4: Find duplicate records

```python
from pyspark.sql import functions as F

result = (
    df.groupBy("emp_id")
      .count()
      .filter(F.col("count") > 1)
)

result.show()
```

### Question 5: Find top 3 salaries in each department

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = Window.partitionBy("department") \
    .orderBy(F.col("salary").desc())

result = (
    df.withColumn("rank", F.dense_rank().over(window_spec))
      .filter(F.col("rank") <= 3)
)

result.show()
```

## 6. PySpark Performance Optimization Questions

Very important

1. How do you optimize PySpark jobs?
2. What is caching in Spark?
3. Difference between `cache()` and `persist()`?
4. What are different storage levels?
5. What is data shuffling?
6. Why is shuffling expensive?
7. How do you reduce shuffle operations?
8. What is Adaptive Query Execution (AQE)?
9. What is Predicate Pushdown?
10. What is Partition Pruning?
11. What is Broadcast Hash Join?
12. What is data skewness?
13. What is salting in Spark?
14. How do you optimize Spark SQL queries?
15. How do you identify expensive stages in Spark UI?
16. What is the difference between `repartition()` and `coalesce()`?
17. What is the small file problem?
18. How do you optimize Parquet file sizes?
19. What is dynamic partition pruning?
20. How do you tune executor memory and cores?

## 7. Advanced PySpark Questions

1. Explain Window Functions in PySpark.
2. Difference between `row_number()`, `rank()` and `dense_rank()`.
3. What is `collect_list()`?
4. Difference between `collect_list()` and `collect_set()`?
5. What is `explode()`?
6. Difference between `explode()` and `explode_outer()`?
7. What is `posexplode()`?
8. What are UDFs?
9. Difference between Python UDF and Pandas UDF?
10. Why should we avoid Python UDFs when possible?
11. What is `mapPartitions()`?
12. What is checkpointing?
13. Difference between cache and checkpoint?
14. What is Structured Streaming?
15. What is watermarking?
16. What is the difference between Append, Update and Complete output modes?
17. What is a trigger in Structured Streaming?
18. What is the difference between batch and streaming?
19. What is foreachBatch?
20. How do you handle failures in Structured Streaming?

## 8. Real-World Data Engineering Questions

These are particularly important for Senior Data Engineer interviews.

| Scenario            | Interview question                                |
| ------------------- | ------------------------------------------------- |
| Incremental load    | How do you process only new and modified records? |
| Data quality        | How do you identify invalid records?              |
| SCD Type 2          | How do you maintain historical records?           |
| Schema evolution    | What happens when a new column is added?          |
| Late data           | How do you handle records arriving late?          |
| Data skew           | How do you handle uneven data distribution?       |
| Job failure         | How do you restart a failed pipeline safely?      |
| Performance         | How do you optimize a 1 TB data pipeline?         |
| File optimization   | How do you compact small Parquet files?           |
| Data reconciliation | How do you validate source and target counts?     |

## 9. Important PySpark topics to prepare

Recommended preparation roadmap

0 of 7 completed

# 0%

PySpark fundamentals

Spark architecture, RDD, DataFrame, lazy evaluation

DataFrame operations

Select, filter, groupBy, aggregation, null handling

Joins and windows

All join types, ranking, analytical functions

Scenario-based coding

Deduplication, top N, running totals, missing records

Performance tuning

Shuffle, partitioning, caching, AQE, skew handling

Advanced concepts

UDF, streaming, checkpointing, watermarking

Production pipelines

Incremental loads, SCD, data quality, recovery

## 10. Let's practice a real PySpark interview

I can conduct a mock interview with you, one question at a time, just like a real Data Engineering interview.

Configure your interview

Experience level

Fresher

2–4 Years

5–8 Years

8–12 Years

Interview type

Theoretical

Scenario-based + Coding

Advanced Performance Optimization

Complete Data Engineer Interview

Number of questions

15

30

50

100

Start PySpark Mock Interview&#x20;

My recommendation: Focus especially on scenario-based coding, joins, window functions, data skew, shuffle optimization, incremental loading and SCD Type 2. These topics are essential for experienced Data Engineer interviews.