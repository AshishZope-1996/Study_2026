<div align="center">

# PySpark Interview Questions with Answers

<!-- <p style="font-size: 11px; color: rgb(119, 119, 119);">
Practical Coding Scenarios & Interview Preparation with PySpark for Data Ingestion, Data Export, and Data Processing.
</p> -->

</div>




### Q1. How do you read a CSV file into a PySpark DataFrame?

```python
df = spark.read \
    .format("csv") \
    .option("header", "true") \
    .option("inferSchema", "true") \
    .load("/data/employee.csv")

df.show()
df.printSchema()
```


---

### Q2. How do you read a CSV file with a custom delimiter?

```python
df = spark.read \
    .format("csv") \
    .option("header", "true") \
    .option("delimiter", "|") \
    .option("inferSchema", "true") \
    .load("/data/employee.txt")

df.show()
```


---

### Q3. How do you read multiple CSV files from a folder?

```python
df = spark.read \
    .option("header", "true") \
    .option("inferSchema", "true") \
    .csv("/data/employee/")

df.show()
```


---

### Q4. How do you read all CSV files using a wildcard path?

```python
df = spark.read \
    .option("header", "true") \
    .csv("/data/employee/*.csv")

df.show()
```


---

### Q5. How do you read a JSON file?

```python
df = spark.read \
    .format("json") \
    .option("multiline", "true") \
    .load("/data/employee.json")

df.show()
```


---

### Q6. How do you read a Parquet file?

```python
df = spark.read \
    .format("parquet") \
    .load("/data/employee.parquet")

df.show()
```


---

### Q7. How do you read an ORC file?

```python
df = spark.read \
    .format("orc") \
    .load("/data/employee.orc")

df.show()
```


---

### Q8. How do you read data from a specific date partition?

```python
df = spark.read \
    .parquet("/data/sales/year=2026/month=12")

df.show()
```


---

### Q9. How do you read a CSV file using a predefined schema?

```python
from pyspark.sql.types import *

schema = StructType([
    StructField("emp_id", IntegerType(), True),
    StructField("emp_name", StringType(), True),
    StructField("salary", DoubleType(), True),
    StructField("department", StringType(), True)
])

df = spark.read \
    .schema(schema) \
    .option("header", "true") \
    .csv("/data/employee.csv")

df.printSchema()
```


---

### Q10. How do you read a CSV file containing invalid records?

```python
from pyspark.sql import types as T

corrupt_schema = T.StructType([
    T.StructField("emp_id", T.IntegerType(), True),
    T.StructField("emp_name", T.StringType(), True),
    T.StructField("salary", T.DoubleType(), True),
    T.StructField("department", T.StringType(), True),
    T.StructField("_corrupt_record", T.StringType(), True),
])

df = (
    spark.read
    .schema(corrupt_schema)
    .option("header", True)
    .option("mode", "PERMISSIVE")
    .option("columnNameOfCorruptRecord", "_corrupt_record")
    .csv("/data/employee.csv")
)
df.show(truncate=False)
```


---

### Q11. How do you write a DataFrame into a CSV file?

```python
df.write \
    .format("csv") \
    .option("header", "true") \
    .mode("overwrite") \
    .save("/output/employee_csv")
```


---

### Q12. How do you write a DataFrame into a Parquet file?

```python
df.write \
    .format("parquet") \
    .mode("overwrite") \
    .save("/output/employee_parquet")
```


---

### Q13. How do you write a DataFrame into a JSON file?

```python
df.write \
    .format("json") \
    .mode("overwrite") \
    .save("/output/employee_json")
```


---

### Q14. How do you write data into an ORC file?

```python
df.write \
    .format("orc") \
    .mode("overwrite") \
    .save("/output/employee_orc")
```


---

### Q15. What are the different write modes in PySpark?

```python
# Choose one mode: overwrite, append, ignore, or errorifexists.
write_mode = "overwrite"
df.write.mode(write_mode).parquet("/output/employee")
```


---

### Q16. How do you append daily data into an existing Parquet location?

```python
df.write \
    .format("parquet") \
    .mode("append") \
    .save("/output/employee")
```


---

### Q17. How do you write data into partitioned folders?

```python
df.write \
    .format("parquet") \
    .mode("overwrite") \
    .partitionBy("department") \
    .save("/output/employee")
```


---

### Q18. How do you write data partition-wise using multiple columns?

```python
df.write \
    .format("parquet") \
    .mode("overwrite") \
    .partitionBy("year", "month") \
    .save("/output/sales")
```


---

### Q19. How do you write a DataFrame into a single CSV output file?

```python
df.coalesce(1) \
    .write \
    .option("header", "true") \
    .mode("overwrite") \
    .csv("/output/employee_single")
```


---

### Q20. How do you control the number of output files?

```python
df.coalesce(5) \
    .write \
    .mode("overwrite") \
    .parquet("/output/employee")
```


---

### Q21. How do you read and combine CSV and Parquet data?

```python
csv_df = spark.read \
    .option("header", "true") \
    .csv("/data/employee.csv")

parquet_df = spark.read \
    .parquet("/data/employee_parquet")

result = csv_df.unionByName(
    parquet_df,
    allowMissingColumns=True
)

result.show()
```


---

### Q22. How do you read compressed CSV files?

```python
df = spark.read \
    .option("header", "true") \
    .csv("/data/employee.csv.gz")

df.show()
```


---

### Q23. How do you read a text file line by line?

```python
df = spark.read.text("/data/employee.txt")

df.show(truncate=False)
```


---

### Q24. How do you read data from a folder and identify the source filename?

```python
from pyspark.sql.functions import input_file_name

df = spark.read \
    .option("header", "true") \
    .csv("/data/employee/")

result = df.withColumn(
    "source_file",
    input_file_name()
)

result.show(truncate=False)
```


---

### Q25. How do you handle schema evolution while reading Parquet files?

```python
df = spark.read \
    .option("mergeSchema", "true") \
    .parquet("/data/employee/")

df.printSchema()
```


---

### Q26. How do you read data from PostgreSQL using PySpark JDBC?

```python
import os

df = spark.read \
    .format("jdbc") \
    .option("url", os.environ["PG_JDBC_URL"]) \
    .option("dbtable", "employee") \
    .option("user", os.environ["PG_USER"]) \
    .option("password", os.environ["PG_PASSWORD"]) \
    .option("driver", "org.postgresql.Driver") \
    .load()

df.show()
```


---

### Q27. How do you write a DataFrame into PostgreSQL?

```python
import os

df.write \
    .format("jdbc") \
    .option("url", os.environ["PG_JDBC_URL"]) \
    .option("dbtable", "employee_target") \
    .option("user", os.environ["PG_USER"]) \
    .option("password", os.environ["PG_PASSWORD"]) \
    .option("driver", "org.postgresql.Driver") \
    .mode("append") \
    .save()
```


---

### Q28. How do you read data from a Delta table?

```python
df = spark.read \
    .format("delta") \
    .load("/mnt/delta/employee")

df.show()
```


---

### Q29. How do you write data into a Delta table?

```python
df.write \
    .format("delta") \
    .mode("overwrite") \
    .save("/mnt/delta/employee")
```


---

### Q30. How do you perform an incremental load into a Delta table using MERGE?

```python
from delta.tables import DeltaTable

target = DeltaTable.forPath(
    spark, "/mnt/delta/employee"
)

source_df = source_df.dropDuplicates(["emp_id"])

target.alias("t").merge(
    source_df.alias("s"),
    "t.emp_id = s.emp_id"
).whenMatchedUpdate(
    condition="""
        NOT (t.salary <=> s.salary)
        OR NOT (t.department <=> s.department)
    """,
    set={
        "salary": "s.salary",
        "department": "s.department"
    }
).whenNotMatchedInsertAll().execute()
```
