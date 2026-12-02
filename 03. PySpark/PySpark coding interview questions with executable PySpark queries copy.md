# PySpark Coding Interview Questions and Solutions

*A practical, executable PySpark DataFrame API handbook*

**By Ashish Zope · The Data Engineer**  
Instagram: [@decode.dataengineer](https://www.instagram.com/decode.dataengineer/)  
LinkedIn: [Ashish Zope](https://www.linkedin.com/in/ashish-zope-627628169/)

> **Compatibility:** Examples target Apache Spark 3.x and the PySpark DataFrame API. They are written as Python code, use explicit imports in the shared setup, and avoid relying on implicit row ordering. The Delta Lake merge example requires a compatible Delta Lake installation and configuration.

## Table of Contents

- [How to use this guide](#how-to-use-this-guide)
- [Environment and shared sample data](#environment-and-shared-sample-data)
- [Section 1: Window functions](#section-1-window-functions)
- [Section 2: Data quality and duplicate handling](#section-2-data-quality-and-duplicate-handling)
- [Section 3: Joins](#section-3-joins)
- [Section 4: Aggregation and reshaping](#section-4-aggregation-and-reshaping)
- [Section 5: Advanced scenarios](#section-5-advanced-scenarios)
- [Interview preparation checklist](#interview-preparation-checklist)
- [PySpark syntax quick reference](#pyspark-syntax-quick-reference)
- [Final tips](#final-tips)

## How to use this guide

Each exercise states the problem, gives executable DataFrame API code, describes the result, and calls out a practical interview point. Run the shared setup once in a PySpark session, then run each exercise independently. `show()` is used only to display small interview examples; production pipelines should normally write results to a destination or inspect them with bounded actions.

Rows in a Spark DataFrame are unordered. Whenever an answer needs a stable order, the code explicitly sorts the result. Rankings also include deterministic tie-breakers when the question asks for a fixed number of rows.

## Environment and shared sample data

This setup creates one Spark session and reusable DataFrames for employee, department, customer, order, and sales questions. Supply your own session instead if you are working in a managed notebook.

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
    (4, "Sneha", 70000, "HR"),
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
        (4, "Sneha", 105),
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
```

### Sample model and grain

- `emp_df`: one row per employee. Salaries are nullable to make null-handling rules explicit; sample ranking queries filter null salaries where needed.
- `department_df`: one row per department. Department 104 intentionally has no employee.
- `employee_department_df`: a join exercise with employee department IDs 105 that has no matching department.
- `orders_df`: one row per order. Customer 4 has never ordered.
- `sales_df`: one row per product/month sales record.

## Section 1: Window functions


----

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

**Expected result:** Finance: John, 65000; HR: Sneha, 70000; IT: Ashish, 60000.

**Explanation:** `dense_rank` assigns one rank per distinct salary, with no gaps. Filtering rank 2 keeps every employee tied at the second salary level.

**Interview tip:** Clarify whether “second-highest” means the second distinct value or the second employee row. Use `row_number` for row positions.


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

**Expected result:** All employees are returned in this sample because each department has at most three employees.

**Explanation:** The window restarts its row number for each department. The stable `emp_id` tie-breaker ensures reproducible selection.

**Interview tip:** Use `rank` or `dense_rank` instead if ties must be included even when the result contains more than three rows.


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

**Expected result:** HR includes both Priya and Neha at 90000; IT includes Rahul at 80000; Finance includes Raj at 75000.

**Explanation:** Equal salaries are peers and both receive rank 1. The filter keeps every top-salary peer.

**Interview tip:** `rank` is not necessary to compute the maximum, but it naturally supports returning tied employee rows.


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

**Expected result:** HR: Priya and Neha; IT: Rahul; Finance: Raj.

**Explanation:** The windowed average is calculated per department without collapsing employee rows. The filter then compares each salary to that average.

**Interview tip:** Window functions preserve row grain; `groupBy` would collapse employee details unless you join the aggregate back.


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

**Expected result:** HR: Sneha, 70000; IT: Amit, 50000; Finance: John, 65000.

**Explanation:** Ascending order puts the minimum salary first within each department. `dense_rank` keeps ties.

**Interview tip:** Explicitly decide how null salaries should be treated. Filtering nulls here means “lowest known salary.”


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

**Expected result:** In IT, the running totals by employee ID are 60000, 140000, and 190000. Other departments accumulate similarly.

**Explanation:** The explicit `rowsBetween` frame starts at the first row in the partition and ends at the current row.

**Interview tip:** Always specify a stable ordering and a frame for running totals. Without an ordering, the cumulative sequence is undefined.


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

**Expected result:** The first employee in each department has null previous salary and difference. Finance: John follows Raj by ID, so the difference is `65000 - 75000 = -10000`.

**Explanation:** `lag` reads the value from the preceding row according to the window ordering. Arithmetic with a null previous salary yields null.

**Interview tip:** State the ordering rule. “Previous employee” is otherwise ambiguous and could mean hire date, salary rank, or event time.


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

**Expected result:** HR includes the two employees at 90000 and Sneha at 70000; IT includes Rahul at 80000 and Ashish at 60000; Finance includes Raj and John.

**Explanation:** `dense_rank` ranks distinct salary values without gaps. Filtering ranks 1 and 2 returns both levels and any ties.

**Interview tip:** `row_number() <= 2` would return at most two employees, which is a different requirement.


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

**Expected result:** HR employees Priya and Neha, each with salary 90000 and `salary_count = 2`.

**Explanation:** The window counts rows sharing both department and salary while retaining employee-level detail.

**Interview tip:** “Duplicate salary” and “duplicate employee record” are different conditions. Confirm the business key before deduplicating.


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

**Expected result:** Each department's employee percentages sum to approximately 100%; rounding can cause a small discrepancy.

**Explanation:** The partitioned sum provides payroll total on every employee row. The expression converts the ratio to a percentage.

**Interview tip:** Decide whether null salaries should be excluded, treated as zero, or reported separately.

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

**Expected result:** Employee 1 has salary 60000; employee 2 has salary 70000.

**Explanation:** The window orders each employee's updates from newest to oldest and selects one row. The source sequence resolves equal timestamps deterministically.

**Interview tip:** `dropDuplicates(["emp_id"])` does not define which duplicate survives. Use a window when “latest” or another survivor rule matters.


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

**Expected result:** ID 1 and ID 3 each have a count of 2.

**Explanation:** Grouping by the chosen key produces one row per employee ID; the aggregate count detects repeated keys.

**Interview tip:** Group by the actual business key. Grouping by every column only finds fully identical rows.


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

**Expected result:** Employee 1's name becomes `Unknown` and salary becomes `0`; employee 2's department becomes `Not assigned`.

**Explanation:** `fillna` applies type-compatible replacement values only to the named columns.

**Interview tip:** A missing salary is not always equivalent to zero. Choose defaults from the meaning of the field, not convenience.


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

**Expected result:** Two rows remain; only the all-null row is removed.

**Explanation:** `how="all"` drops a row only when every column is null. `how="any"` would drop any row containing at least one null.

**Interview tip:** If only certain columns determine whether a row is empty, pass them via `subset=[...]`.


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

**Expected result:** `60000` becomes an integer; `not-provided` and the blank string become null and are marked invalid.

**Explanation:** The regular expression validates a whole-number string before casting. Invalid strings do not cause the pipeline to fail.

**Interview tip:** For decimals, dates, and locale-specific numbers, validate using the correct format and preserve rejected source values for audit.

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

**Expected result:** Sneha, employee 4, with department ID 105.

**Explanation:** A left-anti join returns rows from the left side for which no right-side match exists.

**Interview tip:** Null keys do not equal other null keys in a normal join. Decide separately whether null department IDs should count as invalid.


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

**Expected result:** Department 104, Legal.

**Explanation:** Reversing the left and right sides of the anti join finds unmatched department rows.

**Interview tip:** Anti joins are often clearer than a left join followed by a null filter when the requirement is simply “no match.”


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

**Expected result:** Ashish–IT, Rahul–HR, and Priya–Finance. Sneha is excluded because department 105 is not present.

**Explanation:** The inner join retains matching key pairs. Explicit aliases and projection avoid ambiguous duplicate key columns.

**Interview tip:** Select the columns needed after a join; carrying duplicate or unused columns increases ambiguity and data movement.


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

**Expected result:** Three matched department/employee rows, Sneha as `employee_only`, and Legal as `department_only`.

**Explanation:** A full outer join preserves non-matching rows from both inputs. `coalesce` emits the available department key.

**Interview tip:** Check for null join keys and duplicate lookup keys; duplicate keys can multiply output rows.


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

**Expected result:** Ashish–IT and Rahul–HR.

**Explanation:** A join expression can compare differently named columns. The selected output omits both technical key columns.

**Interview tip:** Rename columns deliberately or qualify them with aliases; avoid ambiguous references after a join.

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

**Expected result:** Finance 140000; HR 250000; IT 190000.

**Explanation:** `groupBy` establishes one output row per department; `sum` computes payroll for that group.

**Interview tip:** Spark aggregate functions ignore null salary values. Decide whether all-null groups should produce null or be converted to zero.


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

**Expected result:** HR and IT, with three employees each.

**Explanation:** The aggregate creates a count per department, then the DataFrame filter keeps only qualifying groups.

**Interview tip:** `count("emp_id")` ignores null IDs; `count("*")` counts rows. Pick based on the data-quality rule.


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

**Expected result:** Finance min 65000/max 75000; HR min 70000/max 90000; IT min 50000/max 80000. Each department has two or three known salaries as appropriate.

**Explanation:** Multiple aggregates can be computed in a single grouped pass. `count("salary")` counts only non-null salaries.

**Interview tip:** Be precise whether employee count means all employees or employees with a non-null salary.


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

**Expected result:** Laptop: Jan 50000, Feb 60000. Mobile: Jan 30000, Feb 40000.

**Explanation:** `pivot` creates one output column per supplied month and aggregates the values. Explicit pivot values prevent Spark from first scanning the data to discover distinct values.

**Interview tip:** Pivoting can create a very wide schema. Keep the set of pivot values controlled and consider whether a long-format result is more appropriate.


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

**Expected result:** Northwind, customer 1, spends 600.00; Cedar, customer 3, spends 400.00.

**Explanation:** The orders are aggregated at customer grain before joining customer names. The filter applies to the aggregate.

**Interview tip:** In a larger dataset, consider filtering and projecting early, but inspect the physical plan rather than assuming a source-level operation always reduces work.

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

**Expected result:** Customer 1, transaction 11; customer 2, transaction 20.

**Explanation:** Each customer receives an independent newest-first row number. Rank 2 selects the second transaction.

**Interview tip:** If the requirement is the second distinct timestamp, use `dense_rank` and clarify how multiple transactions at that timestamp should be returned.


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

**Expected result:** Delta, customer 4.

**Explanation:** The left-anti join returns customers for whom no order key exists. `distinct` reduces the right side to the relevant membership keys.

**Interview tip:** `distinct` is not always required for anti-join correctness, but can reduce duplicate data on the right when the source has many orders per customer.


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

**Expected result:** Five rows: employee 1 has PySpark, Python, SQL; employee 2 has Java and Scala. Employee 3 produces no rows with `explode`.

**Explanation:** `explode` emits one output row per array element. Empty or null arrays emit no rows.

**Interview tip:** Use `explode_outer` if the original row must remain when its array is null or empty.


----

### Question 29: Find source records that are missing from or differ from the target.

**Problem:** Compare employee records by ID. Return source-only rows and rows whose name, salary, or department differs. This example assumes one row per employee ID on each side.

```python
source_df = spark.createDataFrame(
    [
        (1, "Ashish", 60000, "IT"),
        (2, "Rahul", 85000, "IT"),
        (4, "Sneha", 70000, "HR"),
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

**Expected result:** Employee 2 appears with salary 85000 versus 80000; employee 3 is target-only; employee 4 is source-only.

**Explanation:** A full outer join surfaces missing keys from either side. `eqNullSafe` compares values while treating two nulls as equal.

**Interview tip:** Validate uniqueness of the comparison key first. Duplicate keys on both sides create a many-to-many result.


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

**Expected result:** Employee 1 is updated if its salary or department differs; employee 2's latest source row (salary 86000) is used; source IDs absent from the target are inserted.

**Explanation:** The source is first reduced to one deterministic row per key. Delta `MERGE` then updates changed rows and inserts unmatched rows. The null-safe comparison `<=>` handles null values.

**Interview tip:** Deduplication must be deterministic before a merge. Delta Lake rejects ambiguous multiple source matches in many merge scenarios; do not rely on arbitrary `dropDuplicates`.

## Interview preparation checklist

- Confirm the input grain, join key uniqueness, null semantics, and tie-breaking rules.
- Use explicit imports and fully qualified functions such as `F.sum` to avoid name collisions.
- Prefer DataFrame transformations over collecting distributed data to the driver.
- Avoid `collect()` on unbounded data; use `show(n)`, aggregations, or bounded samples for inspection.
- Use `row_number`, `rank`, or `dense_rank` according to whether the task counts rows or distinct values.
- Specify ordering and a deterministic tie-breaker for “latest,” “previous,” and top-N problems.
- Use `left_anti` for anti-join logic and `eqNullSafe` when null-safe equality is required.
- Project only required columns after joins and watch for duplicate keys that multiply rows.
- Explain the difference between a transformation and an action; Spark evaluates lazily.
- Check the physical plan with `explain()` before asserting performance characteristics.
- For Delta Lake, verify runtime compatibility, table path, key uniqueness, and source determinism.

## PySpark syntax quick reference

```python
# Filter and project
filtered_df = df.filter(F.col("amount") > 100).select("id", "amount")

# Group and aggregate
summary_df = (
    df.groupBy("category")
    .agg(
        F.count("*").alias("row_count"),
        F.sum("amount").alias("total_amount"),
    )
)

# Window function
window_spec = Window.partitionBy("category").orderBy(F.col("amount").desc())
ranked_df = df.withColumn("rank", F.dense_rank().over(window_spec))

# Join
joined_df = left_df.alias("l").join(
    right_df.alias("r"),
    F.col("l.key") == F.col("r.key"),
    "left",
)

# Null-safe equality
same_value = F.col("left.value").eqNullSafe(F.col("right.value"))

# Inspect a plan (does not execute the full query)
result_df.explain("formatted")

# Display a bounded number of rows
result_df.show(20, truncate=False)
```

## Final tips

1. Start by stating assumptions and the expected output grain.
2. Make tie behavior and null handling explicit.
3. Keep examples executable: define every DataFrame, import every function, and use valid Python indentation.
4. Explain what each transformation returns and whether it shuffles or triggers an action when relevant.
5. Avoid claiming a particular join strategy or speedup without checking the plan and workload.
6. Test edge cases: empty input, null keys, duplicate keys, tied rankings, and missing reference rows.
7. Keep production concerns in view: schema evolution, idempotency, data quality, observability, and safe retries.

---

*End of PySpark coding interview practice guide.*
