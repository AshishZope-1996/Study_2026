# 20 Real-Time PySpark Scenarios Asked in Interviews

## SECTION 1: Window Functions

### 1. Find the Second-Highest Salary in Each Department

**Question:** How do you find the employee with the second-highest salary in each department?

**Scenario:**

An employee dataset contains employee_id, employee_name, department and salary. You need to identify employees earning the second-highest salary in each department.

**Solution:**

- Partition records by department.
- Apply DENSE_RANK() based on salary in descending order.
- Filter records where rank = 2.

**PySpark Code:**

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import dense_rank, col

window_spec = Window.partitionBy("department") \
                     .orderBy(col("salary").desc())

df_result = df.withColumn(
    "salary_rank",
    dense_rank().over(window_spec)
).filter(col("salary_rank") == 2)

df_result.show()
```

---

### 2. Find the Latest Record for Each Employee

**Question:** How do you fetch the latest employee record based on updated_date?

**Scenario:**

An employee table contains multiple records for the same employee. You need to retain only the latest updated record.

**Solution:**

Use ROW_NUMBER() with employee_id as the partition column and updated_date in descending order.

**PySpark Code:**

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import row_number, col

window_spec = Window.partitionBy("employee_id") \
                     .orderBy(col("updated_date").desc())

df_result = df.withColumn(
    "rn",
    row_number().over(window_spec)
).filter(col("rn") == 1)

df_result = df_result.drop("rn")

df_result.show()
```

---

### 3. Calculate Running Total of Sales

**Question:** How do you calculate a running total of sales for each customer?

**Scenario:**

A sales dataset contains customer_id, order_date and sales_amount. You need to calculate cumulative sales for each customer.

**Solution:**

Use SUM() as a window function ordered by order_date.

**PySpark Code:**

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import sum, col

window_spec = Window.partitionBy("customer_id") \
                     .orderBy("order_date") \
                     .rowsBetween(
                         Window.unboundedPreceding,
                         Window.currentRow
                     )

df_result = df.withColumn(
    "running_total",
    sum("sales_amount").over(window_spec)
)

df_result.show()
```

---

### 4. Find Top 3 Highest-Paid Employees in Each Department

**Question:** How do you find the top 3 employees based on salary in every department?

**Scenario:**

HR wants to identify the three highest-paid employees from each department.

**Solution:**

Use ROW_NUMBER() or DENSE_RANK(), depending on whether ties should receive the same ranking.

**PySpark Code:**

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import dense_rank, col

window_spec = Window.partitionBy("department") \
                     .orderBy(col("salary").desc())

df_result = df.withColumn(
    "rank",
    dense_rank().over(window_spec)
).filter(col("rank") <= 3)

df_result.show()
```

---

### 5. Compare Current Salary with Previous Salary

**Question:** How do you compare an employee's current salary with their previous salary?

**Scenario:**

An employee salary history table contains multiple salary changes. You need to identify the previous salary and salary difference.

**Solution:**

Use the LAG() function to retrieve the previous salary.

**PySpark Code:**

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import lag, col

window_spec = Window.partitionBy("employee_id") \
                     .orderBy("updated_date")

df_result = df.withColumn(
    "previous_salary",
    lag("salary", 1).over(window_spec)
)

df_result = df_result.withColumn(
    "salary_difference",
    col("salary") - col("previous_salary")
)

df_result.show()
```

---

## SECTION 2: Duplicate Records

---

### 6. Remove Duplicate Records and Keep the Latest Record

**Question:** How do you remove duplicates based on employee_id while keeping the latest record?

**Scenario:**

An employee staging table contains duplicate employee records with different updated_date values.

**Solution:**

Use ROW_NUMBER() and retain the latest record for each employee.

**PySpark Code:**

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import row_number, col

window_spec = Window.partitionBy("employee_id") \
                     .orderBy(col("updated_date").desc())

df_result = df.withColumn(
    "rn",
    row_number().over(window_spec)
).filter(col("rn") == 1).drop("rn")

df_result.show()
```

---

### 7. Identify Duplicate Records

**Question:** How do you identify duplicate employee records?

**Scenario:**

You receive employee data from multiple source systems. You need to identify employee_ids appearing more than once.

**Solution:**

Group the data by employee_id and filter counts greater than one.

**PySpark Code:**

```python
from pyspark.sql.functions import count, col

df_result = df.groupBy("employee_id") \
              .agg(count("*").alias("record_count")) \
              .filter(col("record_count") > 1)

df_result.show()
```

---

### 8. Remove Exact Duplicate Rows

**Question:** How do you remove completely identical rows from a DataFrame?

**Scenario:**

A source file contains repeated records because of an upstream ingestion issue.

**Solution:**

Use distinct() or dropDuplicates().

**PySpark Code:**

```python
df_result = df.distinct()

df_result.show()
```

Alternatively:

```python
df_result = df.dropDuplicates()
```

---

### 9. Remove Duplicates Based on Multiple Columns

**Question:** How do you remove duplicate records based on employee_id and department?

**Scenario:**

An employee can have multiple records, but only one record should exist for each employee_id and department combination.

**Solution:**

Use dropDuplicates() with the required business key columns.

**PySpark Code:**

```python
df_result = df.dropDuplicates(
    ["employee_id", "department"]
)

df_result.show()
```

**Interview Tip:** dropDuplicates() does not guarantee which record is retained. If you need to retain the latest record, use ROW_NUMBER() with an appropriate ordering.

---

## SECTION 3: Null Value Handling

---

### 10. Replace NULL Values with Default Values

**Question:** How do you replace NULL values in salary and department columns?

**Scenario:**

An employee dataset contains missing salary and department values. You need to replace them with default values.

**Solution:**

Use fillna() to replace NULL values.

**PySpark Code:**

```python
df_result = df.fillna({
    "salary": 0,
    "department": "Unknown"
})

df_result.show()
```

---

### 11. Remove Records Containing NULL Values

**Question:** How do you remove records where employee_id or salary is NULL?

**Scenario:**

Before loading employee data into the master table, you need to remove records that do not contain mandatory fields.

**Solution:**

Use dropna() with the subset parameter.

**PySpark Code:**

```python
df_result = df.dropna(
    subset=["employee_id", "salary"]
)

df_result.show()
```

---

### 12. Find Records Where Any Column Contains NULL

**Question:** How do you identify records containing NULL values?

**Scenario:**

During data quality validation, you need to identify records with missing values.

**Solution:**

Use isNull() with OR conditions across the required columns.

**PySpark Code:**

```python
from pyspark.sql.functions import col

df_result = df.filter(
    col("employee_id").isNull() |
    col("employee_name").isNull() |
    col("salary").isNull()
)

df_result.show()
```

---

## SECTION 4: DataFrame Joins

---

### 13. Perform an Inner Join Between Two DataFrames

**Question:** How do you join employee and department DataFrames?

**Scenario:**

You have two datasets:

- Employee: employee_id, employee_name, department_id
- Department: department_id, department_name

You need employee details along with department names.

**Solution:**

Perform an INNER JOIN using department_id.

**PySpark Code:**

```python
df_result = employee_df.join(
    department_df,
    on="department_id",
    how="inner"
)

df_result.show()
```

---

### 14. Find Employees Without Matching Department Records

**Question:** How do you find employee records that do not have matching department records?

**Scenario:**

You need to identify employees whose department_id does not exist in the department master table.

**Solution:**

Use LEFT ANTI JOIN.

**PySpark Code:**

```python
df_result = employee_df.join(
    department_df,
    on="department_id",
    how="left_anti"
)

df_result.show()
```

---

### 15. Find Records Present in One DataFrame but Missing in Another

**Question:** How do you compare two DataFrames and find records missing from the target DataFrame?

**Scenario:**

You have source and target employee datasets. You need to identify employee records available in source but missing in target.

**Solution:**

Use LEFT ANTI JOIN with employee_id.

**PySpark Code:**

```python
df_result = source_df.join(
    target_df,
    on="employee_id",
    how="left_anti"
)

df_result.show()
```

---

### 16. Perform a Full Outer Join

**Question:** How do you identify matching and non-matching records between two datasets?

**Scenario:**

You need to reconcile source and target employee records and identify records present in either dataset.

**Solution:**

Use FULL OUTER JOIN.

**PySpark Code:**

```python
df_result = source_df.join(
    target_df,
    on="employee_id",
    how="full_outer"
)

df_result.show()
```

**Interview Tip:** Full outer joins are useful for source-to-target reconciliation and data migration validation.

---

## SECTION 5: Aggregations and Transformations

---

### 17. Calculate Total Salary Department-Wise

**Question:** How do you calculate the total and average salary for each department?

**Scenario:**

HR wants department-wise salary statistics for business reporting.

**Solution:**

Use groupBy() with SUM() and AVG().

**PySpark Code:**

```python
from pyspark.sql.functions import sum, avg, count

df_result = df.groupBy("department") \
    .agg(
        sum("salary").alias("total_salary"),
        avg("salary").alias("average_salary"),
        count("employee_id").alias("employee_count")
    )

df_result.show()
```

---

### 18. Find Customers Having More Than 5 Orders

**Question:** How do you identify customers who have placed more than five orders?

**Scenario:**

An e-commerce company wants to identify its frequent customers.

**Solution:**

Group records by customer_id and apply HAVING-like filtering using filter() after aggregation.

**PySpark Code:**

```python
from pyspark.sql.functions import count, col

df_result = df.groupBy("customer_id") \
              .agg(
                  count("order_id").alias("total_orders")
              ) \
              .filter(col("total_orders") > 5)

df_result.show()
```

---

### 19. Calculate Month-Wise Sales

**Question:** How do you calculate total sales for each month?

**Scenario:**

A business wants to generate monthly sales reports from its transaction dataset.

**Solution:**

Extract the month from order_date and aggregate sales_amount.

**PySpark Code:**

```python
from pyspark.sql.functions import (
    date_format,
    sum,
    col
)

df_result = df.withColumn(
    "month",
    date_format(col("order_date"), "yyyy-MM")
)

df_result = df_result.groupBy("month") \
    .agg(
        sum("sales_amount").alias("total_sales")
    ) \
    .orderBy("month")

df_result.show()
```

---

### 20. Compare Source and Target Records Using EXCEPT

**Question:** How do you identify records present in source but missing or different in target?

**Scenario:**

During an ETL migration, you need to validate whether source and target datasets contain identical rows.

**Solution:**

Use exceptAll() to identify rows present in the source but not in the target, preserving duplicate differences.

**PySpark Code:**

```python
source_minus_target = source_df.exceptAll(target_df)

target_minus_source = target_df.exceptAll(source_df)

source_minus_target.show()

target_minus_source.show()
```

**Interview Tip:** Both DataFrames must have compatible schemas and matching column order for set operations. For production reconciliation, also consider datatype normalization and NULL handling.

---

# BONUS: Important PySpark Interview Tips

### 1. ROW_NUMBER vs RANK vs DENSE_RANK

- ROW_NUMBER(): Assigns a unique sequential number to each row.
- RANK(): Assigns the same rank to tied values and skips subsequent ranks.
- DENSE_RANK(): Assigns the same rank to tied values without skipping subsequent ranks.

### 2. LAG vs LEAD

- LAG(): Retrieves a value from a previous row.
- LEAD(): Retrieves a value from a following row.

### 3. INNER JOIN vs LEFT ANTI JOIN

- INNER JOIN: Returns matching records from both DataFrames.
- LEFT ANTI JOIN: Returns records from the left DataFrame without a match in the right DataFrame.

### 4. DISTINCT vs DROP DUPLICATES

- DISTINCT(): Removes completely identical rows.
- dropDuplicates(): Removes duplicates based on all columns or selected columns.

### 5. repartition() vs coalesce()

- repartition(): Can increase or decrease partitions and performs a shuffle.
- coalesce(): Typically reduces partitions while minimizing data movement.

---

# Final Interview Preparation Checklist

Before attending a PySpark interview, make sure you can confidently implement:

- [ ] ROW_NUMBER(), RANK() and DENSE_RANK()
- [ ] LAG() and LEAD()
- [ ] Running totals and cumulative aggregations
- [ ] Duplicate identification and removal
- [ ] NULL handling and data quality checks
- [ ] INNER, LEFT, RIGHT and FULL OUTER JOIN
- [ ] LEFT ANTI and LEFT SEMI JOIN
- [ ] GROUP BY and HAVING-like filtering
- [ ] Source-to-target reconciliation
- [ ] DataFrame transformations and aggregations

---
<!-- 
**Conclusion**

Real-world PySpark interviews focus on your ability to solve data problems, write optimized transformations and build reliable ETL pipelines.

Don't just memorize the syntax. Understand the business scenario behind every problem and practice writing the code yourself.

**Keep Learning. Keep Building. Keep Engineering.**

**By Ashish Zope**

Instagram: @decode.dataengineer

The Data Engineer | Practical Learning for Data Engineers -->