<h1 align="center">PySpark Scenario-Based Interview Questions</h1>
<h3 align="center">Set 2 (20 Questions)</h3>

### Q1. Create a DataFrame from a List of Tuples

You receive employee records from an API as a list of tuples. Each record contains `employee_id`, `employee_name`, `department`, and `salary`. How would you create a DataFrame with a predefined schema?

**Solution:**

```python
from pyspark.sql.types import (
    IntegerType, StringType, StructField, StructType
)

data = [
    (101, "Rahul", "IT", 50000),
    (102, "Priya", "HR", 60000),
    (103, "Amit", "Finance", 45000)
]

schema = StructType([
    StructField("employee_id", IntegerType()),
    StructField("employee_name", StringType()),
    StructField("department", StringType()),
    StructField("salary", IntegerType())
])

df = spark.createDataFrame(data, schema)
df.show()
```

---

### Q2. Create a DataFrame Using a List of Dictionaries

You receive employee records as a list of dictionaries. How would you convert them into a DataFrame?

**Solution:**

```python
data = [
    {"employee_id": 101, "name": "Rahul", "salary": 50000},
    {"employee_id": 102, "name": "Priya", "salary": 60000},
    {"employee_id": 103, "name": "Amit", "salary": 45000}
]

df = spark.createDataFrame(data)
df.show()
```

---

### Q3. Create a DataFrame with a Custom Schema

You need `employee_id` as `IntegerType`, `salary` as `DoubleType`, and `joining_date` as `DateType`. How would you create the DataFrame?

**Solution:**

```python
from pyspark.sql import functions as F
from pyspark.sql.types import (
    DoubleType, IntegerType, StringType,
    StructField, StructType
)

data = [
    (101, "Rahul", 50000.50, "2024-01-15"),
    (102, "Priya", 60000.75, "2024-02-20")
]

schema = StructType([
    StructField("employee_id", IntegerType()),
    StructField("employee_name", StringType()),
    StructField("salary", DoubleType()),
    StructField("joining_date", StringType())
])

df = spark.createDataFrame(data, schema)
df = df.withColumn(
    "joining_date",
    F.to_date("joining_date", "yyyy-MM-dd")
)
df.printSchema()
```

---

### Q4. Perform an Inner Join

Retrieve employee names with matching department names.

**Solution:**

```python
df_result = employee_df.join(
    department_df,
    "department_id",
    "inner"
)
df_result.show()
```

---

### Q5. Perform a Left Join

Retrieve all employees, including employees without department details.

**Solution:**

```python
df_result = employee_df.join(
    department_df,
    "department_id",
    "left"
)
df_result.show()
```

---

### Q6. Perform a Full Outer Join

Retrieve customer records that exist in either system.

**Solution:**

```python
df_result = customer_df1.join(
    customer_df2,
    "customer_id",
    "full_outer"
)
df_result.show()
```

---

### Q7. Find Records Using a Left Semi Join

Retrieve employees whose `department_id` exists in the department table.

**Solution:**

```python
df_result = employee_df.join(
    department_df,
    "department_id",
    "left_semi"
)
df_result.show()
```

---

### Q8. Find Records Using a Left Anti Join

Retrieve employees whose `department_id` does not exist in the department table.

**Solution:**

```python
df_result = employee_df.join(
    department_df,
    "department_id",
    "left_anti"
)
df_result.show()
```

---

### Q9. Join Using Multiple Conditions

Join employees only when both `employee_id` and `department_id` match.

**Solution:**

```python
from pyspark.sql import functions as F

df_result = employee_df.alias("e").join(
    department_employee_df.alias("d"),
    (F.col("e.employee_id") == F.col("d.employee_id"))
    & (F.col("e.department_id") == F.col("d.department_id")),
    "inner"
)
df_result.show()
```

---

### Q10. Perform a Self Join

Retrieve each employee's name and manager name.

**Solution:**

```python
from pyspark.sql import functions as F

emp = employee_df.alias("emp")
mgr = employee_df.alias("mgr")

df_result = emp.join(
    mgr,
    F.col("emp.manager_id") == F.col("mgr.employee_id"),
    "left"
).select(
    "emp.employee_id",
    "emp.employee_name",
    F.col("mgr.employee_name").alias("manager_name")
)
df_result.show()
```

---

### Q11. Calculate Department-Wise Total Salary

**Solution:**

```python
from pyspark.sql import functions as F

df_result = employee_df.groupBy("department_id").agg(
    F.sum("salary").alias("total_salary")
)
df_result.show()
```

---

### Q12. Calculate Multiple Department Aggregations

Calculate total, average, maximum, minimum salary and employee count.

**Solution:**

```python
from pyspark.sql import functions as F

df_result = employee_df.groupBy("department_id").agg(
    F.sum("salary").alias("total_salary"),
    F.avg("salary").alias("average_salary"),
    F.max("salary").alias("maximum_salary"),
    F.min("salary").alias("minimum_salary"),
    F.count("employee_id").alias("employee_count")
)
df_result.show()
```

---

### Q13. Filter Aggregated Records

Find departments where the average salary is greater than 50,000.

**Solution:**

```python
from pyspark.sql import functions as F

df_result = employee_df.groupBy("department_id").agg(
    F.avg("salary").alias("average_salary")
).filter(F.col("average_salary") > 50000)

df_result.show()
```

---

### Q14. Count Employees Department-Wise

**Solution:**

```python
from pyspark.sql import functions as F

df_result = employee_df.groupBy("department_id").agg(
    F.count("employee_id").alias("employee_count")
)
df_result.show()
```

---

### Q15. Sort Records

Sort by salary descending, then employee name ascending.

**Solution:**

```python
df_result = employee_df.orderBy(
    "salary",
    "employee_name"
)
df_result.show()
```

This sorts salary ascending. For descending salary:

```python
from pyspark.sql import functions as F

df_result = employee_df.orderBy(
    F.col("salary").desc(),
    F.col("employee_name").asc()
)
df_result.show()
```

---

### Q16. Find the Highest Salary in Each Department

**Solution:**

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = Window.partitionBy("department_id").orderBy(
    F.col("salary").desc()
)

df_result = employee_df.withColumn(
    "rank",
    F.row_number().over(window_spec)
).filter(
    F.col("rank") == 1
).drop("rank")

df_result.show()
```

---

### Q17. Calculate Department-Wise Average Without Grouping

**Solution:**

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

df_result = employee_df.withColumn(
    "department_avg_salary",
    F.avg("salary").over(
        Window.partitionBy("department_id")
    )
)
df_result.show()
```

---

### Q18. Calculate Previous and Next Transaction Amount

**Solution:**

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = Window.partitionBy("customer_id").orderBy(
    "transaction_date"
)

df_result = transaction_df.withColumn(
    "previous_amount",
    F.lag("amount").over(window_spec)
).withColumn(
    "next_amount",
    F.lead("amount").over(window_spec)
)
df_result.show()
```

---

### Q19. Combine Multiple DataFrames Using Union

**Solution:**

```python
df_result = (
    india_df
    .unionByName(usa_df)
    .unionByName(uk_df)
)
df_result.show()
```

---

### Q20. Combine DataFrames with Different Schemas

**Solution:**

```python
df_result = df1.unionByName(
    df2,
    allowMissingColumns=True
)
df_result.show()
```

End of Set 2 - 20 PySpark scenario-based interview questions
