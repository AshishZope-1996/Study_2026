
<h1 align="center">PySpark Scenario-Based Interview Questions</h1>
<h3 align="center">Set 2 (20 Questions)</h3>

### Q1. Create a DataFrame from a List of Tuples

You receive employee records from an API in the form of a Python list of tuples. Each record contains `employee_id`, `employee_name`, `department`, and `salary`. How would you create a PySpark DataFrame with a predefined schema?

**Solution:** Use `createDataFrame()` with a list of tuples and an explicitly defined schema.

```python
from pyspark.sql import SparkSession
from pyspark.sql.types import (
    IntegerType,
    StringType,
    StructField,
    StructType
)

spark = (
    SparkSession.builder
    .appName("EmployeeApplication")
    .getOrCreate()
)

data = [
    (101, "Rahul", "IT", 50000),
    (102, "Priya", "HR", 60000),
    (103, "Amit", "Finance", 45000)
]

schema = StructType([
    StructField("employee_id", IntegerType(), True),
    StructField("employee_name", StringType(), True),
    StructField("department", StringType(), True),
    StructField("salary", IntegerType(), True)
])

df = spark.createDataFrame(data, schema)
df.show()
```

---

### Q2. Create a DataFrame Using a List of Dictionaries

You receive JSON-like employee records in Python as a list of dictionaries. How would you convert this data into a PySpark DataFrame?

**Solution:** Use `createDataFrame()` directly with a list of dictionaries.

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

You receive employee data where salary must be `DoubleType`, joining_date must be `DateType`, and employee_id must be `IntegerType`. How would you create a DataFrame with the required data types?

**Solution:** Use `StructType` and `StructField` to define the schema explicitly.

```python
from pyspark.sql import functions as F
from pyspark.sql.types import (
    DoubleType,
    IntegerType,
    StringType,
    StructField,
    StructType
)

data = [
    (101, "Rahul", 50000.50, "2024-01-15"),
    (102, "Priya", 60000.75, "2024-02-20")
]

schema = StructType([
    StructField("employee_id", IntegerType(), True),
    StructField("employee_name", StringType(), True),
    StructField("salary", DoubleType(), True),
    StructField("joining_date", StringType(), True)
])

df = spark.createDataFrame(data, schema)
df = df.withColumn(
    "joining_date",
    F.to_date("joining_date", "yyyy-MM-dd")
)
df.printSchema()
```

---

### Q4. Perform Inner Join Between Two DataFrames

You have two DataFrames: `employee_df` containing employee details and `department_df` containing department details. Both contain `department_id`. How would you retrieve employee names along with their department names, including only matching records?

**Solution:** Use an `inner` join on `department_id`.

```python
df_result = employee_df.join(
    department_df,
    on="department_id",
    how="inner"
)

df_result.show()
```

---

### Q5. Perform Left Join Between Two DataFrames

You have employee and department DataFrames. Some employees are not assigned to any department. How would you retrieve all employees along with their department details, even when department information is missing?

**Solution:** Use a `left` join to retain all records from the employee DataFrame.

```python
df_result = employee_df.join(
    department_df,
    on="department_id",
    how="left"
)

df_result.show()
```

---

### Q6. Perform Full Outer Join Between Two DataFrames

You have two DataFrames containing customer information from different systems. Some customers exist only in the first system, while others exist only in the second system. How would you retrieve all customer records from both DataFrames?

**Solution:** Use a `full_outer` join to retrieve matching and non-matching records from both DataFrames.

```python
df_result = customer_df1.join(
    customer_df2,
    on="customer_id",
    how="full_outer"
)

df_result.show()
```

---

### Q7. Find Records Using Left Semi Join

You have an employee DataFrame and a department DataFrame. You need to retrieve only employees whose `department_id` exists in the department DataFrame, without selecting any department columns. How would you achieve this?

**Solution:** Use `left_semi` join to retrieve matching records only from the left DataFrame.

```python
df_result = employee_df.join(
    department_df,
    on="department_id",
    how="left_semi"
)

df_result.show()
```

---

### Q8. Find Records Using Left Anti Join

You have an employee DataFrame and a department DataFrame. You need to identify employees whose `department_id` does not exist in the department DataFrame. How would you retrieve these records?

**Solution:** Use `left_anti` join to retrieve non-matching records from the left DataFrame.

```python
df_result = employee_df.join(
    department_df,
    on="department_id",
    how="left_anti"
)

df_result.show()
```

---

### Q9. Join Two DataFrames Using Multiple Conditions

You have two employee DataFrames containing `employee_id` and `department_id`. You need to join them only when both employee ID and department ID match. How would you perform this join?

**Solution:** Use multiple join conditions with the `&` operator.

```python
from pyspark.sql import functions as F

df_result = (
    transaction_df
    .alias("e")
    .join(
        department_employee_df.alias("d"),
        (
            (F.col("e.employee_id") == F.col("d.employee_id"))
            & (F.col("e.department_id") == F.col("d.department_id"))
        ),
        "inner"
    )
)

df_result.show()
```

---

### Q10. Perform Self Join on an Employee DataFrame

You have an employee DataFrame containing `employee_id`, `employee_name`, and `manager_id`. You need to retrieve each employee's name along with their manager's name. How would you perform a self join?

**Solution:** Use aliases to join the same DataFrame with itself.

```python
from pyspark.sql import functions as F

emp = employee_df.alias("emp")
mgr = employee_df.alias("mgr")

df_result = (
    emp.join(
        mgr,
        F.col("emp.manager_id") == F.col("mgr.employee_id"),
        "left"
    )
    .select(
        F.col("emp.employee_id"),
        F.col("emp.employee_name"),
        F.col("mgr.employee_name").alias("manager_name")
    )
)

df_result.show()
```

---

### Q11. Calculate Department-Wise Total Salary

You have an employee DataFrame containing `employee_id`, `department_id`, and `salary`. How would you calculate the total salary paid by each department?

**Solution:** Use `groupBy()` and `sum()` to calculate department-wise total salary.

```python
from pyspark.sql import functions as F

df_result = employee_df.groupBy("department_id").agg(
    F.sum("salary").alias("total_salary")
)

df_result.show()
```

---

### Q12. Calculate Multiple Aggregations at Once

You have an employee DataFrame containing `employee_id`, `department_id`, and `salary`. How would you calculate the total salary, average salary, maximum salary, minimum salary, and employee count for each department?

**Solution:** Use `groupBy()` with multiple aggregation functions inside `agg()`.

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

### Q13. Filter Aggregated Records Using HAVING Condition

You have an employee DataFrame containing `department_id` and `salary`. You need to identify departments where the average salary is greater than 50,000. How would you implement this requirement?

**Solution:** Use `groupBy()`, `avg()`, and `filter()` to apply the condition after aggregation.

```python
from pyspark.sql import functions as F

df_result = (
    employee_df
    .groupBy("department_id")
    .agg(
        F.avg("salary").alias("average_salary")
    )
    .filter(F.col("average_salary") > 50000)
)

df_result.show()
```

---

### Q14. Count Employees Department-Wise

You have an employee DataFrame containing `employee_id`, `employee_name`, and `department_id`. How would you calculate the number of employees working in each department?

**Solution:** Use `groupBy()` and `count()` to calculate department-wise employee counts.

```python
from pyspark.sql import functions as F

df_result = employee_df.groupBy("department_id").agg(
    F.count("employee_id").alias("employee_count")
)

df_result.show()
```

---

### Q15. Sort Records in Ascending and Descending Order

You have an employee DataFrame containing `employee_id`, `employee_name`, and `salary`. How would you sort employees by salary in descending order and employee name in ascending order?

**Solution:** Use `orderBy()` with multiple columns and specify the sorting direction.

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

You have an employee DataFrame containing `employee_id`, `employee_name`, `department_id`, and `salary`. How would you retrieve the employee earning the highest salary in each department?

**Solution:** Use `row_number()` with a partitioned window to identify the highest-paid employee in each department. Add `employee_id` as a tie-breaker for deterministic results.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = (
    Window
    .partitionBy("department_id")
    .orderBy(
        F.col("salary").desc(),
        F.col("employee_id").asc()
    )
)

df_result = (
    employee_df
    .withColumn(
        "rn",
        F.row_number().over(window_spec)
    )
    .filter(F.col("rn") == 1)
    .drop("rn")
)

df_result.show()
```

---

### Q17. Calculate Department-Wise Average Salary Without Grouping Rows

You have an employee DataFrame containing `employee_id`, `department_id`, and `salary`. You need to calculate the average salary for each department while retaining all individual employee records. How would you achieve this?

**Solution:** Use `avg()` with a window function instead of `groupBy()`.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = Window.partitionBy("department_id")

df_result = employee_df.withColumn(
    "department_avg_salary",
    F.avg("salary").over(window_spec)
)

df_result.show()
```

---

### Q18. Calculate Previous and Next Transaction Amount

You have a transaction DataFrame containing `customer_id`, `transaction_date`, and `amount`. How would you retrieve the previous and next transaction amount for each customer?

**Solution:** Use `lag()` and `lead()` window functions to access previous and next transaction values.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = (
    Window
    .partitionBy("customer_id")
    .orderBy("transaction_date")
)

df_result = (
    employee_df
    .withColumn(
        "previous_amount",
        F.lag("amount", 1).over(window_spec)
    )
    .withColumn(
        "next_amount",
        F.lead("amount", 1).over(window_spec)
    )
)

df_result.show()
```

---

### Q19. Combine Multiple DataFrames Using Union

You receive employee records from three different regional systems: `india_df`, `usa_df`, and `uk_df`. All three DataFrames have the same columns, but their column order may differ. How would you combine all records into a single DataFrame correctly?

**Solution:** Use `unionByName()` to combine DataFrames based on column names rather than column positions.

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

You receive employee data from two source systems. The first DataFrame contains `employee_id`, `employee_name`, and `salary`, while the second contains `employee_id`, `employee_name`, `salary`, and `department`. How would you combine both DataFrames while handling missing columns?

**Solution:** Use `unionByName()` with `allowMissingColumns=True` to automatically fill missing columns with NULL values.

```python
df_result = df1.unionByName(
    df2,
    allowMissingColumns=True
)

df_result.show()
```

End of Set 2 - 20 PySpark scenario-based interview questions
