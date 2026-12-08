<!-- # PySpark DataFrame Syntaxes - Beginner Guide -->

<h1 align="center">PySpark DataFrame Syntaxes</h1>
<h3 align="center">Beginner Guide</h3>

### 1. SparkSession Creation
Create and configure a SparkSession to start working with PySpark.

```Python
spark = (
    SparkSession.builder
    .appName("AshishApplication")
    .getOrCreate()
)
```

### 2. Create DataFrame
Build a DataFrame from Python data and column names.

```Python
data = [
    (1, "Ashish", "IT", 50000),
    (2, "Rahul", "HR", 40000),
    (3, "Priya", "IT", 60000),
    (4, "Amit", "Finance", 45000),
    (5, "Neha", "HR", 55000)
]

columns = ["id", "name", "department", "salary"]

df = spark.createDataFrame(data, columns)
df.show()
```

### 3. Filter DataFrame
Use conditions to select only the rows you need.

```Python
# Filter using a condition
df.filter(df.salary > 40000)

# Using where
df.where(df.department == "IT")

# Multiple conditions
df.filter(
    (df.salary > 40000)
    & (df.department == "IT")
)

# OR condition
df.filter(
    (df.department == "IT")
    | (df.department == "HR")
)
```

### 4. GroupBy DataFrame
Group records by one or more columns and apply aggregate functions.

```Python
# Group by one column
df.groupBy("department").count()

# Group by multiple columns
df.groupBy("department", "name").count()

# Group by with aggregation
df.groupBy("department").sum("salary")

# Group by with multiple aggregations
df.groupBy("department").agg(
    F.sum("salary"),
    F.avg("salary"),
    F.count("id")
)
```

### 5. Join DataFrames
Combine two DataFrames using matching column values.

```Python
# Inner join
df1.join(df2, df1.id == df2.id, "inner")

# Left join
df1.join(df2, df1.id == df2.id, "left")

# Right join
df1.join(df2, df1.id == df2.id, "right")

# Full outer join
df1.join(df2, df1.id == df2.id, "full")

# Left semi join
df1.join(df2, df1.id == df2.id, "left_semi")

# Left anti join
df1.join(df2, df1.id == df2.id, "left_anti")

# Cross join
df1.crossJoin(df2)
```

### 6. Select Columns
Choose specific columns or column expressions from a DataFrame.

```Python
# Select one column
df.select("name")

# Select multiple columns
df.select("id", "name", "salary")

# Select all columns
df.select("*")

# Select using column expressions
df.select(df.name, df.salary)
```

### 7. Sort DataFrame
Sort records by one or more columns in ascending or descending order.

```Python
# Ascending order
df.sort("salary")

# Descending order
df.sort(df.salary.desc())

# Order by ascending
df.orderBy("salary")

# Order by descending
df.orderBy(df.salary.desc())

# Sort by multiple columns
df.orderBy("department", "salary")

# Multiple sorting directions
df.orderBy(
    df.department.asc(),
    df.salary.desc()
)
```

### 8. Aggregate Functions
Calculate summary values such as sum, average, minimum, maximum, and count.

```Python
# Sum
df.agg(F.sum("salary"))

# Average
df.agg(F.avg("salary"))

# Minimum
df.agg(F.min("salary"))

# Maximum
df.agg(F.max("salary"))

# Count
df.agg(F.count("id"))

# Multiple aggregations
df.agg(
    F.sum("salary"),
    F.avg("salary"),
    F.min("salary"),
    F.max("salary"),
    F.count("id")
)
```

### 9. Add Columns
Create or update a DataFrame column using values, expressions, or conditions.

```Python
# Add a new column
df.withColumn("bonus", F.lit(5000))

# Add a column using an existing column
df.withColumn("new_salary", df.salary + 5000)

# Add a column with a condition
df.withColumn(
    "salary_status",
    F.when(df.salary > 50000, "High").otherwise("Low")
)

# Add a constant value
df.withColumn("country", F.lit("India"))
```

### 10. Drop Columns
Remove one or more columns from a DataFrame.

```Python
# Drop one column
df.drop("salary")

# Drop multiple columns
df.drop("salary", "department")
```

### 11. Show DataFrame
Display DataFrame records in a readable table format.

```Python
# Show the first 20 records
df.show()

# Show the first 5 records
df.show(5)

# Show all columns without truncation
df.show(truncate=False)

# Show records vertically
df.show(vertical=True)
```

### 12. Union DataFrames
Combine rows from DataFrames that have the same columns.

```Python
# Combine two DataFrames
df1.union(df2)

# Union by column names
df1.unionByName(df2)
```

### 13. UnionAll DataFrame
Combine rows while keeping duplicate records.

```Python
# UnionAll keeps duplicate records
df1.unionAll(df2)
```

Note: In current PySpark, use `union()`; `unionAll()` is an alias for `union()`.

### 14. Distinct DataFrame
Remove duplicate rows or find unique column values.

```Python
# Get unique records
df.distinct()

# Get unique values from one column
df.select("department").distinct()

# Get unique values from multiple columns
df.select("department", "salary").distinct()
```

### 15. Count Distinct Values
Count unique values or unique combinations of columns.

```Python
# Count distinct values in one column
df.select("department").distinct().count()

# Count distinct values using countDistinct
df.agg(F.countDistinct("department"))

# Count distinct combinations
df.select("department", "salary").distinct().count()
```

### 16. Drop Duplicates
Remove duplicate records based on the entire row or selected columns.

```Python
# Remove duplicate rows
df.dropDuplicates()

# Remove duplicates based on one column
df.dropDuplicates(["department"])

# Remove duplicates based on multiple columns
df.dropDuplicates(["name", "department"])
```

### 17. Rename Columns
Change the name of one or more DataFrame columns.

```Python
# Rename one column
df.withColumnRenamed("name", "employee_name")

# Rename multiple columns
df.withColumnRenamed("name", "employee_name") \
    .withColumnRenamed("salary", "employee_salary")
```

### 18. Fill Null Values
Replace null values with a constant or column-specific values.

```Python
# Fill all null values
df.fillna(0)

# Fill null values in a specific column
df.fillna(0, subset=["salary"])

# Fill null values with different values
df.fillna({
    "name": "Unknown",
    "department": "Not Assigned",
    "salary": 0
})
```

### 19. Replace Null Values
Use the null-handling API to fill missing values in selected columns.

```Python
# Replace null values in a column
df.na.fill("Unknown", subset=["name"])

# Replace null values in multiple columns
df.na.fill(0, subset=["salary", "id"])

# Replace null values using a dictionary
df.na.fill({
    "name": "Unknown",
    "department": "Not Assigned"
})
```

### 20. Drop Null Values
Remove rows that contain null values in any or selected columns.

```Python
# Drop rows containing any null value
df.dropna()

# Drop rows where all values are null
df.dropna(how="all")

# Drop rows based on a specific column
df.dropna(subset=["salary"])

# Drop rows with fewer than 2 non-null values
df.dropna(thresh=2)
```

### 21. Write DataFrame to File
Save a DataFrame to CSV, Parquet, or JSON storage.

```Python
# Write as CSV
df.write.csv("output/employees")

# Write as CSV with a header
df.write.option("header", True).csv("output/employees")

# Write as Parquet
df.write.parquet("output/employees")

# Write as JSON
df.write.json("output/employees")

# Write as CSV in overwrite mode
df.write.mode("overwrite") \
    .option("header", True) \
    .csv("output/employees")

# Write in append mode
df.write.mode("append").parquet("output/employees")
```

### 22. Read DataFrame from File
Load data from CSV, Parquet, or JSON files into a DataFrame.

```Python
# Read CSV
df = spark.read.csv("input/employees.csv")

# Read CSV with a header
df = spark.read.option("header", True).csv("input/employees.csv")

# Read CSV with automatic schema detection
df = spark.read.option("header", True) \
    .option("inferSchema", True) \
    .csv("input/employees.csv")

# Read Parquet
df = spark.read.parquet("input/employees.parquet")

# Read JSON
df = spark.read.json("input/employees.json")
```

### 23. Create Temporary View
Register a DataFrame for SQL queries during the SparkSession.

```Python
# Create temporary view
df.createOrReplaceTempView("employees")

# Query the temporary view
spark.sql("SELECT * FROM employees")
```

### 24. Create Global Temporary View
Create a temporary view that can be shared across SparkSessions.

```Python
# Create global temporary view
df.createOrReplaceGlobalTempView("employees")

# Access the global temporary view
spark.sql("SELECT * FROM global_temp.employees")
```

### 25. Create SQL Queries
Run SQL statements after registering a DataFrame as a temporary view.

```Python
# Create a temporary view
df.createOrReplaceTempView("employees")

# Select all records
spark.sql("SELECT * FROM employees")

# Select specific columns
spark.sql("SELECT name, salary FROM employees")

# Filter records
spark.sql("SELECT * FROM employees WHERE salary > 40000")

# Group by department
spark.sql("""
    SELECT department, SUM(salary)
    FROM employees
    GROUP BY department
""")

# Order records
spark.sql("SELECT * FROM employees ORDER BY salary DESC")

# Count records
spark.sql("SELECT COUNT(*) FROM employees")

# Join tables
spark.sql("""
    SELECT *
    FROM employees e
    INNER JOIN departments d
    ON e.department = d.department
""")
```

### Important PySpark Syntax Summary
Use this table as a quick reference for the main PySpark operations.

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

**Beginner Tip:** Practise these 25 operations using one employee DataFrame. Once you understand these syntax patterns, you can perform most basic DataFrame transformations used in PySpark ETL pipelines.
