# PySpark Coding Interview Queries

<!-- > PySpark 3.x DataFrame API. Run the shared setup once, then execute each question's code. Spark DataFrames are unordered; queries that require ordering specify it explicitly.

## Table of Contents

- [Environment and shared sample data](#environment-and-shared-sample-data)
- [Section 1: Window functions](#section-1-window-functions)
- [Section 2: Data quality and duplicate handling](#section-2-data-quality-and-duplicate-handling)
- [Section 3: Joins](#section-3-joins)
- [Section 4: Aggregation and reshaping](#section-4-aggregation-and-reshaping)
- [Section 5: Advanced scenarios](#section-5-advanced-scenarios) -->
<!-- 
## Environment and shared sample data

The shared setup creates the Spark session and DataFrames used by the examples. In a managed notebook, reuse its existing `spark` session.

```python
from datetime import date, datetime
from decimal import Decimal

from pyspark.sql import SparkSession, Window
from pyspark.sql import functions as F
from pyspark.sql import types as T

spark = (
    SparkSession.builder
    .appName("PySparkInterviewPractice")
    .getOrCreate()
)

employee_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), False),
        T.StructField("emp_name", T.StringType(), False),
        T.StructField("salary", T.IntegerType(), True),
        T.StructField("department", T.StringType(), True),
    ]
)

employee_data = [
    (1, "Ashish", 60000, "IT"),
    (2, "Rahul", 80000, "IT"),
    (3, "Priya", 90000, "HR"),
    (4, "Neha", 70000, "HR"),
    (5, "Amit", 50000, "IT"),
    (6, "Neha", 90000, "HR"),
    (7, "Raj", 75000, "Finance"),
    (8, "John", 65000, "Finance"),
]

emp_df = spark.createDataFrame(employee_data, employee_schema)

department_schema = T.StructType(
    [
        T.StructField("dept_id", T.IntegerType(), False),
        T.StructField("dept_name", T.StringType(), False),
    ]
)

department_df = spark.createDataFrame(
    [(101, "IT"), (102, "HR"), (103, "Finance"), (104, "Legal")],
    department_schema,
)

employee_department_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), False),
        T.StructField("emp_name", T.StringType(), False),
        T.StructField("dept_id", T.IntegerType(), True),
    ]
)

employee_department_df = spark.createDataFrame(
    [
        (1, "Ashish", 101),
        (2, "Rahul", 102),
        (3, "Priya", 103),
        (4, "Neha", 105),
    ],
    employee_department_schema,
)

customer_schema = T.StructType(
    [
        T.StructField("customer_id", T.IntegerType(), False),
        T.StructField("customer_name", T.StringType(), False),
    ]
)

customers_df = spark.createDataFrame(
    [(1, "Northwind"), (2, "Bluebird"), (3, "Cedar"), (4, "Delta")],
    customer_schema,
)

order_schema = T.StructType(
    [
        T.StructField("order_id", T.IntegerType(), False),
        T.StructField("customer_id", T.IntegerType(), False),
        T.StructField("order_date", T.DateType(), False),
        T.StructField("amount", T.DecimalType(10, 2), False),
    ]
)

orders_df = spark.createDataFrame(
    [
        (1001, 1, date(2025, 1, 5), Decimal("250.00")),
        (1002, 1, date(2025, 2, 10), Decimal("300.00")),
        (1003, 2, date(2025, 2, 12), Decimal("125.00")),
        (1004, 1, date(2025, 2, 20), Decimal("50.00")),
        (1005, 3, date(2025, 3, 1), Decimal("400.00")),
    ],
    order_schema,
)

sales_schema = T.StructType(
    [
        T.StructField("sale_id", T.IntegerType(), False),
        T.StructField("product", T.StringType(), False),
        T.StructField("month", T.StringType(), False),
        T.StructField("sales", T.IntegerType(), False),
    ]
)

sales_df = spark.createDataFrame(
    [
        (1, "Laptop", "Jan", 50000),
        (2, "Laptop", "Feb", 60000),
        (3, "Mobile", "Jan", 30000),
        (4, "Mobile", "Feb", 40000),
    ],
    sales_schema,
)
``` -->

## Section 1: Window functions

### Question 1: Find the second-highest distinct salary in each department.

**Problem:** Return employees earning the second distinct salary level in their department. Tied employees at that level should all be included.

```python
salary_window = Window.partitionBy("department").orderBy(F.col("salary").desc())

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("salary_rank", F.dense_rank().over(salary_window))
    .filter(F.col("salary_rank") == 2)
    .select("department", "emp_id", "emp_name", "salary")
    .orderBy("department", "emp_id")
)

result.show()
```

<!-- **Expected result:** Finance: John, 65000; HR: Neha, 70000; IT: Ashish, 60000. -->


----

### Question 2: Return the three highest-paid employees in each department.

**Problem:** Return at most three employee rows per department. Break salary ties by employee ID so the selection is deterministic.

```python
employee_window = Window.partitionBy("department").orderBy(
    F.col("salary").desc(),
    F.col("emp_id").asc(),
)

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("row_num", F.row_number().over(employee_window))
    .filter(F.col("row_num") <= 3)
    .select("department", "emp_id", "emp_name", "salary", "row_num")
    .orderBy("department", "row_num")
)

result.show()
```

<!-- **Expected result:** All employees are returned in this sample because each department has at most three employees. -->


----

### Question 3: Find every highest-paid employee in each department.

**Problem:** Return all employees tied for their department's maximum salary.

```python
salary_window = Window.partitionBy("department").orderBy(F.col("salary").desc())

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("salary_rank", F.rank().over(salary_window))
    .filter(F.col("salary_rank") == 1)
    .select("department", "emp_id", "emp_name", "salary")
    .orderBy("department", "emp_id")
)

result.show()
```

<!-- **Expected result:** HR includes both Priya and Neha at 90000; IT includes Rahul at 80000; Finance includes Raj at 75000. -->


----

### Question 4: Find employees earning more than their department average.

**Problem:** Keep employee detail while comparing each salary to the average in its department.

```python
department_window = Window.partitionBy("department")

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("department_avg", F.avg("salary").over(department_window))
    .filter(F.col("salary") > F.col("department_avg"))
    .select("department", "emp_id", "emp_name", "salary", "department_avg")
    .orderBy("department", "emp_id")
)

result.show()
```

<!-- **Expected result:** HR: Priya and Neha; IT: Rahul; Finance: Raj. -->


----

### Question 5: Find the lowest-paid employee or employees in each department.

**Problem:** Return all employees tied for the minimum non-null salary.

```python
salary_window = Window.partitionBy("department").orderBy(F.col("salary").asc())

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("salary_rank", F.dense_rank().over(salary_window))
    .filter(F.col("salary_rank") == 1)
    .select("department", "emp_id", "emp_name", "salary")
    .orderBy("department", "emp_id")
)

result.show()
```

<!-- **Expected result:** HR: Neha, 70000; IT: Amit, 50000; Finance: John, 65000. -->


----

### Question 6: Calculate a running salary total by department.

**Problem:** Accumulate salaries in employee ID order within each department.

```python
running_window = (
    Window.partitionBy("department")
    .orderBy("emp_id")
    .rowsBetween(Window.unboundedPreceding, Window.currentRow)
)

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("running_salary", F.sum("salary").over(running_window))
    .select("department", "emp_id", "emp_name", "salary", "running_salary")
    .orderBy("department", "emp_id")
)

result.show()
```

<!-- **Expected result:** In IT, the running totals by employee ID are 60000, 140000, and 190000. Other departments accumulate similarly. -->


----

### Question 7: Compare each employee's salary with the previous employee's salary in their department.

**Problem:** Define “previous” as the preceding employee ID in the same department.

```python
employee_window = Window.partitionBy("department").orderBy("emp_id")

result = (
    emp_df
    .withColumn("previous_salary", F.lag("salary").over(employee_window))
    .withColumn(
        "salary_difference",
        F.col("salary") - F.col("previous_salary"),
    )
    .select(
        "department",
        "emp_id",
        "emp_name",
        "salary",
        "previous_salary",
        "salary_difference",
    )
    .orderBy("department", "emp_id")
)

result.show()
```

<!-- **Expected result:** The first employee in each department has null previous salary and difference. Finance: John follows Raj by ID, so the difference is `65000 - 75000 = -10000`. -->


----

### Question 8: Return the two highest distinct salary levels in each department.

**Problem:** Include all employees tied at either of the top two distinct salary levels.

```python
salary_window = Window.partitionBy("department").orderBy(F.col("salary").desc())

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("salary_level", F.dense_rank().over(salary_window))
    .filter(F.col("salary_level") <= 2)
    .select("department", "emp_id", "emp_name", "salary", "salary_level")
    .orderBy("department", "salary_level", "emp_id")
)

result.show()
```

<!-- **Expected result:** HR includes the two employees at 90000 and Neha at 70000; IT includes Rahul at 80000 and Ashish at 60000; Finance includes Raj and John. -->


----

### Question 9: Identify salaries shared by multiple employees in the same department.

**Problem:** Return every employee whose department-and-salary combination occurs more than once.

```python
salary_group_window = Window.partitionBy("department", "salary")

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("salary_count", F.count("*").over(salary_group_window))
    .filter(F.col("salary_count") > 1)
    .select("department", "emp_id", "emp_name", "salary", "salary_count")
    .orderBy("department", "emp_id")
)

result.show()
```

<!-- **Expected result:** HR employees Priya and Neha, each with salary 90000 and `salary_count = 2`. -->


----

### Question 10: Calculate each employee's percentage of department payroll.

**Problem:** For each employee with a known salary, divide salary by the total known salary for their department.

```python
department_window = Window.partitionBy("department")

result = (
    emp_df
    .filter(F.col("salary").isNotNull())
    .withColumn("department_total", F.sum("salary").over(department_window))
    .withColumn(
        "salary_percent",
        F.round(F.col("salary") * F.lit(100.0) / F.col("department_total"), 2),
    )
    .select("department", "emp_id", "emp_name", "salary", "salary_percent")
    .orderBy("department", "emp_id")
)

result.show()
```

<!-- **Expected result:** Each department's employee percentages sum to approximately 100%; rounding can cause a small discrepancy. -->

## Section 2: Data quality and duplicate handling


----

### Question 11: Deduplicate employees and keep the latest complete record.

**Problem:** Given multiple updates per employee, retain the latest `updated_at` row. Use a deterministic tie-breaker for identical update times.

```python
update_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), False),
        T.StructField("emp_name", T.StringType(), False),
        T.StructField("salary", T.IntegerType(), True),
        T.StructField("updated_at", T.TimestampType(), False),
        T.StructField("source_sequence", T.IntegerType(), False),
    ]
)

updates_df = spark.createDataFrame(
    [
        (1, "Ashish", 50000, datetime(2025, 1, 1, 9, 0), 1),
        (1, "Ashish", 60000, datetime(2025, 2, 1, 9, 0), 2),
        (2, "Rahul", 70000, datetime(2025, 1, 15, 9, 0), 1),
    ],
    schema=update_schema,
)

update_window = Window.partitionBy("emp_id").orderBy(
    F.col("updated_at").desc(),
    F.col("source_sequence").desc(),
)

latest_df = (
    updates_df
    .withColumn("row_num", F.row_number().over(update_window))
    .filter(F.col("row_num") == 1)
    .drop("row_num", "source_sequence")
)

latest_df.show(truncate=False)
```

<!-- **Expected result:** Employee 1 has salary 60000; employee 2 has salary 70000. -->


----

### Question 12: Find duplicate employee IDs and their occurrence counts.

**Problem:** Return IDs that appear more than once in an input DataFrame.

```python
duplicate_input_df = spark.createDataFrame(
    [
        (1, "Ashish"),
        (1, "Ashish"),
        (2, "Rahul"),
        (3, "Priya"),
        (3, "Priya"),
    ],
    ["emp_id", "emp_name"],
)

duplicate_ids_df = (
    duplicate_input_df
    .groupBy("emp_id")
    .agg(F.count(F.lit(1)).alias("record_count"))
    .filter(F.col("record_count") > 1)
    .orderBy("emp_id")
)

duplicate_ids_df.show()
```

<!-- **Expected result:** ID 1 and ID 3 each have a count of 2. -->


----

### Question 13: Replace null values in selected columns.

**Problem:** Fill missing names and departments with explicit labels and missing salary with zero, without changing unrelated columns.

```python
nullable_employee_df = spark.createDataFrame(
    [
        (1, None, None, "IT"),
        (2, "Rahul", 80000, None),
        (3, "Priya", 90000, "HR"),
    ],
    ["emp_id", "emp_name", "salary", "department"],
)

filled_df = nullable_employee_df.fillna(
    {
        "emp_name": "Unknown",
        "salary": 0,
        "department": "Not assigned",
    }
)

filled_df.orderBy("emp_id").show()
```

<!-- **Expected result:** Employee 1's name becomes `Unknown` and salary becomes `0`; employee 2's department becomes `Not assigned`. -->


----

### Question 14: Remove rows that are entirely null.

**Problem:** Keep rows with at least one populated value. Do not remove rows merely because one optional field is null.

```python
partially_null_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), True),
        T.StructField("emp_name", T.StringType(), True),
        T.StructField("department", T.StringType(), True),
    ]
)

partially_null_df = spark.createDataFrame(
    [
        (1, "Ashish", None),
        (None, None, None),
        (2, None, "HR"),
    ],
    partially_null_schema,
)

nonempty_rows_df = partially_null_df.na.drop(how="all")
nonempty_rows_df.show()
```

<!-- **Expected result:** Two rows remain; only the all-null row is removed. -->


----

### Question 15: Cast string columns safely and separate invalid values.

**Problem:** Convert salary text to an integer, retaining invalid or blank values as null so they can be handled explicitly.

```python
raw_salary_df = spark.createDataFrame(
    [
        ("Ashish", "60000"),
        ("Rahul", "not-provided"),
        ("Priya", ""),
    ],
    ["emp_name", "salary_text"],
)

typed_salary_df = (
    raw_salary_df
    .withColumn(
        "salary_clean",
        F.when(
            F.trim(F.col("salary_text")).rlike(r"^[+-]?\d+$"),
            F.trim(F.col("salary_text")).cast("int"),
        ).otherwise(F.lit(None).cast("int")),
    )
    .withColumn(
        "is_valid_salary",
        F.col("salary_clean").isNotNull(),
    )
)

typed_salary_df.show()
```

<!-- **Expected result:** `60000` becomes an integer; `not-provided` and the blank string become null and are marked invalid. -->

## Section 3: Joins


----

### Question 16: Find employees whose department ID has no matching department.

**Problem:** Return employees with a non-null department ID absent from the department lookup.

```python
unmatched_employees_df = (
    employee_department_df
    .filter(F.col("dept_id").isNotNull())
    .join(department_df, on="dept_id", how="left_anti")
    .orderBy("emp_id")
)

unmatched_employees_df.show()
```

<!-- **Expected result:** Neha, employee 4, with department ID 105. -->


----

### Question 17: Find departments that have no employees.

**Problem:** Return every department lookup row with no matching employee.

```python
departments_without_employees_df = (
    department_df
    .join(employee_department_df, on="dept_id", how="left_anti")
    .orderBy("dept_id")
)

departments_without_employees_df.show()
```

<!-- **Expected result:** Department 104, Legal. -->


----

### Question 18: Join employees to their department names.

**Problem:** Return only employees with a matching department.

```python
employee_department_names_df = (
    employee_department_df.alias("e")
    .join(
        department_df.alias("d"),
        on=F.col("e.dept_id") == F.col("d.dept_id"),
        how="inner",
    )
    .select(
        F.col("e.emp_id"),
        F.col("e.emp_name"),
        F.col("d.dept_name"),
    )
    .orderBy("emp_id")
)

employee_department_names_df.show()
```

<!-- **Expected result:** Ashish–IT, Rahul–HR, and Priya–Finance. Neha is excluded because department 105 is not present. -->


----

### Question 19: Perform a full outer join and label unmatched rows.

**Problem:** Preserve unmatched employees and unmatched departments in one result.

```python
full_join_df = (
    employee_department_df.alias("e")
    .join(
        department_df.alias("d"),
        on=F.col("e.dept_id") == F.col("d.dept_id"),
        how="full_outer",
    )
    .select(
        F.col("e.emp_id"),
        F.col("e.emp_name"),
        F.coalesce(F.col("e.dept_id"), F.col("d.dept_id")).alias("dept_id"),
        F.col("d.dept_name"),
        F.when(F.col("e.emp_id").isNull(), F.lit("department_only"))
        .when(F.col("d.dept_id").isNull(), F.lit("employee_only"))
        .otherwise(F.lit("matched"))
        .alias("match_status"),
    )
    .orderBy("dept_id", "emp_id")
)

full_join_df.show()
```

<!-- **Expected result:** Three matched department/employee rows, Neha as `employee_only`, and Legal as `department_only`. -->


----

### Question 20: Join DataFrames when the key column names differ.

**Problem:** Match `employee_code` to `department_code`, then keep a clean projection.

```python
employees_by_code_df = spark.createDataFrame(
    [(1, "Ashish", 101), (2, "Rahul", 102)],
    ["emp_id", "emp_name", "employee_code"],
)

departments_by_code_df = spark.createDataFrame(
    [(101, "IT"), (102, "HR")],
    ["department_code", "dept_name"],
)

joined_by_different_names_df = (
    employees_by_code_df.alias("e")
    .join(
        departments_by_code_df.alias("d"),
        F.col("e.employee_code") == F.col("d.department_code"),
        "inner",
    )
    .select(
        F.col("e.emp_id"),
        F.col("e.emp_name"),
        F.col("d.dept_name"),
    )
    .orderBy("emp_id")
)

joined_by_different_names_df.show()
```

<!-- **Expected result:** Ashish–IT and Rahul–HR. -->

## Section 4: Aggregation and reshaping


----

### Question 21: Calculate total payroll by department.

**Problem:** Sum non-null salaries for each department.

```python
payroll_df = (
    emp_df
    .groupBy("department")
    .agg(F.sum("salary").alias("total_salary"))
    .orderBy("department")
)

payroll_df.show()
```

<!-- **Expected result:** Finance 140000; HR 250000; IT 190000. -->


----

### Question 22: Find departments with more than two employees.

**Problem:** Count employees per department and keep departments above the threshold.

```python
department_counts_df = (
    emp_df
    .groupBy("department")
    .agg(F.count("emp_id").alias("employee_count"))
    .filter(F.col("employee_count") > 2)
    .orderBy("department")
)

department_counts_df.show()
```

<!-- **Expected result:** HR and IT, with three employees each. -->


----

### Question 23: Calculate minimum, maximum, average, and employee count by department.

**Problem:** Produce a compact department-level salary summary.

```python
salary_summary_df = (
    emp_df
    .groupBy("department")
    .agg(
        F.count("salary").alias("employees_with_salary"),
        F.min("salary").alias("min_salary"),
        F.max("salary").alias("max_salary"),
        F.round(F.avg("salary"), 2).alias("avg_salary"),
    )
    .orderBy("department")
)

salary_summary_df.show()
```

<!-- **Expected result:** Finance min 65000/max 75000; HR min 70000/max 90000; IT min 50000/max 80000. Each department has two or three known salaries as appropriate. -->


----

### Question 24: Pivot product sales into month columns.

**Problem:** Convert the `month` values to columns and sum sales by product. The expected months are explicitly supplied.

```python
monthly_sales_pivot_df = (
    sales_df
    .groupBy("product")
    .pivot("month", ["Jan", "Feb"])
    .agg(F.sum("sales"))
    .na.fill(0, subset=["Jan", "Feb"])
    .orderBy("product")
)

monthly_sales_pivot_df.show()
```

<!-- **Expected result:** Laptop: Jan 50000, Feb 60000. Mobile: Jan 30000, Feb 40000. -->


----

### Question 25: Find customers whose total order amount exceeds 300.

**Problem:** Sum order amounts per customer and keep totals strictly greater than 300.

```python
customer_spend_df = (
    orders_df
    .groupBy("customer_id")
    .agg(F.sum("amount").alias("total_spend"))
    .filter(F.col("total_spend") > F.lit(300))
    .join(customers_df, on="customer_id", how="inner")
    .select("customer_id", "customer_name", "total_spend")
    .orderBy("customer_id")
)

customer_spend_df.show()
```

<!-- **Expected result:** Northwind, customer 1, spends 600.00; Cedar, customer 3, spends 400.00. -->

## Section 5: Advanced scenarios


----

### Question 26: Find the second-most-recent transaction for each customer.

**Problem:** Return the second transaction row ordered by timestamp descending. Break timestamp ties with transaction ID.

```python
transaction_schema = T.StructType(
    [
        T.StructField("customer_id", T.IntegerType(), False),
        T.StructField("transaction_id", T.IntegerType(), False),
        T.StructField("transaction_ts", T.TimestampType(), False),
    ]
)

transactions_df = spark.createDataFrame(
    [
        (1, 10, datetime(2025, 3, 1, 10, 0)),
        (1, 11, datetime(2025, 3, 3, 10, 0)),
        (1, 12, datetime(2025, 3, 5, 10, 0)),
        (2, 20, datetime(2025, 3, 2, 10, 0)),
        (2, 21, datetime(2025, 3, 4, 10, 0)),
    ],
    transaction_schema,
)

transaction_window = Window.partitionBy("customer_id").orderBy(
    F.col("transaction_ts").desc(),
    F.col("transaction_id").desc(),
)

second_latest_transaction_df = (
    transactions_df
    .withColumn("row_num", F.row_number().over(transaction_window))
    .filter(F.col("row_num") == 2)
    .drop("row_num")
    .orderBy("customer_id")
)

second_latest_transaction_df.show(truncate=False)
```

<!-- **Expected result:** Customer 1, transaction 11; customer 2, transaction 20. -->


----

### Question 27: Find customers who have never placed an order.

**Problem:** Return customer details for customers absent from the orders table.

```python
customers_without_orders_df = (
    customers_df
    .join(orders_df.select("customer_id").distinct(), on="customer_id", how="left_anti")
    .orderBy("customer_id")
)

customers_without_orders_df.show()
```

<!-- **Expected result:** Delta, customer 4. -->


----

### Question 28: Explode an array of skills into one row per skill.

**Problem:** Convert each employee's array of skills into a row per skill while retaining the employee ID.

```python
skills_df = spark.createDataFrame(
    [
        (1, ["SQL", "Python", "PySpark"]),
        (2, ["Java", "Scala"]),
        (3, []),
    ],
    ["emp_id", "skills"],
)

employee_skills_df = (
    skills_df
    .select("emp_id", F.explode("skills").alias("skill"))
    .orderBy("emp_id", "skill")
)

employee_skills_df.show()
```

<!-- **Expected result:** Five rows: employee 1 has PySpark, Python, SQL; employee 2 has Java and Scala. Employee 3 produces no rows with `explode`. -->


----

### Question 29: Find source records that are missing from or differ from the target.

**Problem:** Compare employee records by ID. Return source-only rows and rows whose name, salary, or department differs. This example assumes one row per employee ID on each side.

```python
source_df = spark.createDataFrame(
    [
        (1, "Ashish", 60000, "IT"),
        (2, "Rahul", 85000, "IT"),
        (4, "Neha", 70000, "HR"),
    ],
    ["emp_id", "emp_name", "salary", "department"],
)

target_df = spark.createDataFrame(
    [
        (1, "Ashish", 60000, "IT"),
        (2, "Rahul", 80000, "IT"),
        (3, "Priya", 90000, "HR"),
    ],
    ["emp_id", "emp_name", "salary", "department"],
)

source_alias = source_df.alias("s")
target_alias = target_df.alias("t")

comparison_df = (
    source_alias
    .join(
        target_alias,
        on=F.col("s.emp_id") == F.col("t.emp_id"),
        how="full_outer",
    )
    .filter(
        F.col("t.emp_id").isNull()
        | F.col("s.emp_id").isNull()
        | (~F.col("s.emp_name").eqNullSafe(F.col("t.emp_name")))
        | (~F.col("s.salary").eqNullSafe(F.col("t.salary")))
        | (~F.col("s.department").eqNullSafe(F.col("t.department")))
    )
    .select(
        F.coalesce(F.col("s.emp_id"), F.col("t.emp_id")).alias("emp_id"),
        F.col("s.emp_name").alias("source_name"),
        F.col("t.emp_name").alias("target_name"),
        F.col("s.salary").alias("source_salary"),
        F.col("t.salary").alias("target_salary"),
        F.col("s.department").alias("source_department"),
        F.col("t.department").alias("target_department"),
    )
    .orderBy("emp_id")
)

comparison_df.show()
```

<!-- **Expected result:** Employee 2 appears with salary 85000 versus 80000; employee 3 is target-only; employee 4 is source-only. -->


----

### Question 30: Upsert a deduplicated batch into a Delta Lake employee table.

**Problem:** Insert new employees and update existing employees only when salary or department changes. The target Delta table must already exist, and the source must have a deterministic latest record per employee.

**Prerequisites:** Install a Delta Lake version compatible with the Spark runtime, configure the Delta Spark extension/catalog as required by that version, and ensure the target path is correct.

```python
from delta.tables import DeltaTable

delta_path = "/mnt/delta/employee"

incoming_schema = T.StructType(
    [
        T.StructField("emp_id", T.IntegerType(), False),
        T.StructField("emp_name", T.StringType(), False),
        T.StructField("salary", T.IntegerType(), True),
        T.StructField("department", T.StringType(), True),
        T.StructField("updated_at", T.TimestampType(), False),
        T.StructField("source_sequence", T.IntegerType(), False),
    ]
)

incoming_df = spark.createDataFrame(
    [
        (1, "Ashish", 61000, "IT", datetime(2025, 3, 1, 10, 0), 1),
        (2, "Rahul", 85000, "IT", datetime(2025, 3, 1, 10, 5), 1),
        (2, "Rahul", 86000, "IT", datetime(2025, 3, 1, 10, 5), 2),
    ],
    incoming_schema,
)

source_window = Window.partitionBy("emp_id").orderBy(
    F.col("updated_at").desc(),
    F.col("source_sequence").desc(),
)

merge_source_df = (
    incoming_df
    .withColumn("row_num", F.row_number().over(source_window))
    .filter(F.col("row_num") == 1)
    .drop("row_num", "source_sequence")
)

target_table = DeltaTable.forPath(spark, delta_path)

(
    target_table.alias("target")
    .merge(
        merge_source_df.alias("source"),
        "target.emp_id = source.emp_id",
    )
    .whenMatchedUpdate(
        condition=(
            "NOT (target.salary <=> source.salary) "
            "OR NOT (target.department <=> source.department)"
        ),
        set={
            "emp_name": "source.emp_name",
            "salary": "source.salary",
            "department": "source.department",
            "updated_at": "source.updated_at",
        },
    )
    .whenNotMatchedInsert(
        values={
            "emp_id": "source.emp_id",
            "emp_name": "source.emp_name",
            "salary": "source.salary",
            "department": "source.department",
            "updated_at": "source.updated_at",
        }
    )
    .execute()
)
```

<!-- **Expected result:** Employee 1 is updated if its salary or department differs; employee 2's latest source row (salary 86000) is used; source IDs absent from the target are inserted. -->

