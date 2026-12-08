# PySpark DataFrame Syntaxes – Beginner Guide

## 1. SparkSession Creation

```
spark = SparkSession.builder \    .appName("AshishApplication") \    .getOrCreate()
```

## 2. Create DataFrame

```
data = [    (1, "Ashish", "IT", 50000),    (2, "Rahul", "HR", 40000),    (3, "Priya", "IT", 60000),    (4, "Amit", "Finance", 45000),    (5, "Neha", "HR", 55000)]columns = ["id", "name", "department", "salary"]df = spark.createDataFrame(data, columns)
df = spark.createDataFrame(data, columns)
```

## 3. Filter DataFrame

```
# Filter using conditiondf.filter(df.salary > 40000)# Using wheredf.where(df.department == "IT")# Multiple conditionsdf.filter((df.salary > 40000) & (df.department == "IT"))# OR conditiondf.filter((df.department == "IT") | (df.department == "HR"))
```

## 4. GroupBy DataFrame

```
# Group by single columndf.groupBy("department").count()# Group by multiple columnsdf.groupBy("department", "name").count()# Group by with aggregationdf.groupBy("department").sum("salary")# Group by with multiple aggregationsdf.groupBy("department").agg(    sum("salary"),    avg("salary"),    count("id"))
```

## 5. Join DataFrame

```
# Inner Joindf1.join(df2, df1.id == df2.id, "inner")# Left Joindf1.join(df2, df1.id == df2.id, "left")# Right Joindf1.join(df2, df1.id == df2.id, "right")# Full Outer Joindf1.join(df2, df1.id == df2.id, "full")# Left Semi Joindf1.join(df2, df1.id == df2.id, "left_semi")# Left Anti Joindf1.join(df2, df1.id == df2.id, "left_anti")# Cross Joindf1.crossJoin(df2)
```

## 6. Select Columns from DataFrame

```
# Select single columndf.select("name")# Select multiple columnsdf.select("id", "name", "salary")# Select all columnsdf.select("")# Select using column expressionsdf.select(df.name, df.salary)
```

## 7. Sort DataFrame

```
# Ascending orderdf.sort("salary")# Descending orderdf.sort(df.salary.desc())# Order by ascendingdf.orderBy("salary")# Order by descendingdf.orderBy(df.salary.desc())# Sort by multiple columnsdf.orderBy("department", "salary")# Multiple sorting directionsdf.orderBy(df.department.asc(), df.salary.desc())
```

## 8. Aggregate Functions

```
# Sumdf.agg(sum("salary"))# Averagedf.agg(avg("salary"))# Minimumdf.agg(min("salary"))# Maximumdf.agg(max("salary"))# Countdf.agg(count("id"))# Multiple aggregationsdf.agg(    sum("salary"),    avg("salary"),    min("salary"),    max("salary"),    count("id"))
```

## 9. Add Columns to DataFrame

```
# Add new columndf.withColumn("bonus", lit(5000))# Add column using existing columndf.withColumn("new_salary", df.salary + 5000)# Add column with conditiondf.withColumn(    "salary_status",    when(df.salary > 50000, "High").otherwise("Low"))# Add constant valuedf.withColumn("country", lit("India"))
```

## 10. Drop Columns from DataFrame

```
# Drop single columndf.drop("salary")# Drop multiple columnsdf.drop("salary", "department")
```

## 11. Show DataFrame

```
# Show first 20 recordsdf.show()# Show first 5 recordsdf.show(5)# Show all columns without truncationdf.show(truncate=False)# Show records verticallydf.show(vertical=True)
```

## 12. Union DataFrame

```
# Combine two DataFramesdf1.union(df2)# Union by column namesdf1.unionByName(df2)
```

## 13. UnionAll DataFrame

```
# UnionAll keeps duplicate recordsdf1.unionAll(df2)
```

Note: `union()` and `unionAll()` both keep duplicate records in PySpark.

## 14. Distinct DataFrame

```
# Get unique recordsdf.distinct()# Get unique values from one columndf.select("department").distinct()# Get unique values from multiple columnsdf.select("department", "salary").distinct()
```

## 15. Count Distinct Values in DataFrame

```
# Count distinct values in one columndf.select("department").distinct().count()# Count distinct values using countDistinctdf.agg(countDistinct("department"))# Count distinct combinations of columnsdf.select("department", "salary").distinct().count()
```

## 16. Drop Duplicates from DataFrame

```
# Remove duplicate rowsdf.dropDuplicates()# Remove duplicates based on one columndf.dropDuplicates(["department"])# Remove duplicates based on multiple columnsdf.dropDuplicates(["name", "department"])
```

## 17. Rename Columns in DataFrame

```
# Rename single columndf.withColumnRenamed("name", "employee_name")# Rename multiple columnsdf.withColumnRenamed("name", "employee_name") \  .withColumnRenamed("salary", "employee_salary")
```

## 18. Fill Null Values in DataFrame

```
# Fill all null valuesdf.fillna(0)# Fill null values in a specific columndf.fillna(0, subset=["salary"])# Fill null values with different valuesdf.fillna({    "name": "Unknown",    "department": "Not Assigned",    "salary": 0})
```

## 19. Replace Null Values in DataFrame

```
# Replace null values in a columndf.na.fill("Unknown", subset=["name"])# Replace null values in multiple columnsdf.na.fill(0, subset=["salary", "id"])# Replace null values using dictionarydf.na.fill({    "name": "Unknown",    "department": "Not Assigned"})
```

## 20. Drop Null Values from DataFrame

```
# Drop rows containing any null valuedf.dropna()# Drop rows where all values are nulldf.dropna(how="all")# Drop rows based on a specific columndf.dropna(subset=["salary"])# Drop rows with fewer than 2 non-null valuesdf.dropna(thresh=2)
```

## 21. Write DataFrame to File

```
# Write as CSVdf.write.csv("output/employees")# Write as CSV with headerdf.write.option("header", True).csv("output/employees")# Write as Parquetdf.write.parquet("output/employees")# Write as JSONdf.write.json("output/employees")# Write as CSV in overwrite modedf.write.mode("overwrite").option("header", True).csv("output/employees")# Write in append modedf.write.mode("append").parquet("output/employees")
```

## 22. Read DataFrame from File

```
# Read CSVdf = spark.read.csv("input/employees.csv")# Read CSV with headerdf = spark.read.option("header", True).csv("input/employees.csv")# Read CSV with automatic schema detectiondf = spark.read.option("header", True) \    .option("inferSchema", True) \    .csv("input/employees.csv")# Read Parquetdf = spark.read.parquet("input/employees.parquet")# Read JSONdf = spark.read.json("input/employees.json")
```

## 23. Create Temporary View from DataFrame

```
# Create temporary viewdf.createOrReplaceTempView("employees")# Query temporary viewspark.sql("SELECT  FROM employees")
```

## 24. Create Global Temporary View from DataFrame

```
# Create global temporary viewdf.createOrReplaceGlobalTempView("employees")# Access global temporary viewspark.sql("SELECT  FROM global_temp.employees")
```

## 25. Create SQL Query from DataFrame

```
# Create temporary viewdf.createOrReplaceTempView("employees")# Select all recordsspark.sql("SELECT  FROM employees")# Select specific columnsspark.sql("SELECT name, salary FROM employees")# Filter recordsspark.sql("SELECT  FROM employees WHERE salary > 40000")# Group Byspark.sql("""    SELECT department, SUM(salary)    FROM employees    GROUP BY department""")# Order Byspark.sql("""    SELECT  FROM employees    ORDER BY salary DESC""")# Count recordsspark.sql("SELECT COUNT() FROM employees")# Join tablesspark.sql("""    SELECT     FROM employees e    INNER JOIN departments d    ON e.department = d.department""")
```

## Important PySpark Syntax Summary

| Operation        | Syntax                         |
| ---------------- | ------------------------------ |
| Create DataFrame | `spark.createDataFrame()`      |
| Filter           | `df.filter()`                  |
| Group By         | `df.groupBy()`                 |
| Join             | `df.join()`                    |
| Select           | `df.select()`                  |
| Sort             | `df.orderBy()`                 |
| Add Column       | `df.withColumn()`              |
| Drop Column      | `df.drop()`                    |
| Show             | `df.show()`                    |
| Union            | `df.union()`                   |
| Distinct         | `df.distinct()`                |
| Count            | `df.count()`                   |
| Rename           | `df.withColumnRenamed()`       |
| Fill Null        | `df.fillna()`                  |
| Drop Null        | `df.dropna()`                  |
| Read File        | `spark.read`                   |
| Write File       | `df.write`                     |
| Temporary View   | `df.createOrReplaceTempView()` |
| SQL Query        | `spark.sql()`                  |

Beginner Tip: Practise these 25 operations using one employee DataFrame. Once you understand these syntaxes, you will be able to perform most basic DataFrame transformations used in PySpark ETL pipelines.