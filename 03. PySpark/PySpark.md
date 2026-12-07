<h1 align="center">PySpark Scenario-Based Interview Questions</h1>
<!-- <h3 align="center">Set 1 (20 Questions)</h3> -->

### Q1. Handling Duplicate Records

You receive an employee dataset containing millions of records. Some employees have duplicate records based on `employee_id`. How would you remove duplicates and retain only the latest record based on `updated_date`?

**Solution:** Use `Window` and `row_number()` to identify duplicate records and retain only the latest record for each employee.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = (
    Window
    .partitionBy("employee_id")
    .orderBy(F.col("updated_date").desc())
)

df_result = (
    df
    .withColumn("rn", F.row_number().over(window_spec))
    .filter(F.col("rn") == 1)
    .drop("rn")
)
```


---

### Q2. Handling NULL Values

You receive an employee dataset where `salary`, `department`, and `city` columns contain NULL values. How would you replace NULL values with different default values for each column?

**Solution:** Use `fillna()` to replace NULL values with column-specific default values.

```python
df_result = df.fillna({
    "salary": 0,
    "department": "Unknown",
    "city": "Not Available"
})
```


---

### Q3. Find the Second-Highest Salary

You have an employee dataset containing `employee_id`, `employee_name`, and `salary`. How would you find the second-highest distinct salary?

**Solution:** Use `dense_rank()` with a window function to identify the second-highest distinct salary.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = Window.orderBy(F.col("salary").desc())

df_result = (
    df
    .withColumn("salary_rank", F.dense_rank().over(window_spec))
    .filter(F.col("salary_rank") == 2)
    .drop("salary_rank")
)
```


---

### Q4. Find Employees Earning More Than Their Department Average

You have an employee dataset containing `employee_id`, `employee_name`, `department_id`, and `salary`. How would you identify employees whose salary is greater than their department's average salary?

**Solution:** Use a window function with `avg()` partitioned by `department_id`.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = Window.partitionBy("department_id")

df_result = (
    df
    .withColumn(
        "avg_salary",
        F.avg("salary").over(window_spec)
    )
    .filter(F.col("salary") > F.col("avg_salary"))
    .drop("avg_salary")
)
```


---

### Q5. Identify Missing Employee Records

You have two DataFrames: `source_df` and `target_df`. The source contains employee records that should exist in the target. How would you identify employees present in the source but missing from the target?

**Solution:** Use a `left_anti` join to identify records that exist only in the source DataFrame.

```python
df_result = source_df.join(
    target_df,
    on="employee_id",
    how="left_anti"
)
```


---

### Q6. Find the Top 3 Highest-Paid Employees in Each Department

You have an employee dataset containing `employee_id`, `employee_name`, `department_id`, and `salary`. How would you find the top 3 highest-paid employees in every department?

**Solution:** Use `dense_rank()` partitioned by department to rank employees based on salary.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = (
    Window
    .partitionBy("department_id")
    .orderBy(F.col("salary").desc())
)

df_result = (
    df
    .withColumn("salary_rank", F.dense_rank().over(window_spec))
    .filter(F.col("salary_rank") <= 3)
    .drop("salary_rank")
)
```


---

### Q7. Calculate Running Total of Transactions

You have a transaction dataset containing `customer_id`, `transaction_date`, and `transaction_amount`. How would you calculate the cumulative transaction amount for each customer based on transaction date?

**Solution:** Use `sum()` with a window specification and an unbounded preceding frame.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = (
    Window
    .partitionBy("customer_id")
    .orderBy("transaction_date")
    .rowsBetween(Window.unboundedPreceding, Window.currentRow)
)

df_result = df.withColumn(
    "running_total",
    F.sum("transaction_amount").over(window_spec)
)
```


---

### Q8. Compare Source and Target Records

You have source and target employee DataFrames. Both contain `employee_id`, `employee_name`, `salary`, and `department`. How would you identify employees whose records have changed between source and target?

**Solution:** Use an inner join and compare the required columns using null-safe equality.

```python
from pyspark.sql import functions as F

src = source_df.alias("src")
tgt = target_df.alias("tgt")

df_result = (
    src.join(tgt, "employee_id", "inner")
    .filter(
        ~F.col("src.employee_name").eqNullSafe(
            F.col("tgt.employee_name")
        )
        | ~F.col("src.salary").eqNullSafe(
            F.col("tgt.salary")
        )
        | ~F.col("src.department").eqNullSafe(
            F.col("tgt.department")
        )
    )
)
```


---

### Q9. Split Valid and Invalid Records

You receive customer records containing `customer_id`, `email`, and `age`. Some records have NULL customer IDs, invalid email addresses, or negative ages. How would you separate valid and invalid records?

**Solution:** Use `filter()` with validation conditions to separate good and bad records.

```python
from pyspark.sql import functions as F

valid_condition = (
    F.col("customer_id").isNotNull()
    & F.col("email").rlike(
        r"^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$"
    )
    & (F.col("age") >= 0)
)

valid_df = df.filter(valid_condition)
invalid_df = df.filter(~valid_condition)
```


---

### Q10. Convert Rows into Columns

You receive sales data containing `employee_id`, `month`, and `sales_amount`. How would you convert monthly sales records into separate columns for each month?

**Solution:** Use `pivot()` to convert row values into columns.

```python
df_result = (
    df
    .groupBy("employee_id")
    .pivot("month", ["January", "February", "March"])
    .agg(F.sum("sales_amount"))
)
```


---

### Q11. Convert Columns into Rows

You have an employee DataFrame containing `employee_id`, `employee_name`, `jan_salary`, `feb_salary`, and `mar_salary`. How would you convert monthly salary columns into rows?

**Solution:** Use `stack()` to unpivot multiple columns into rows.

```python
df_result = df.selectExpr(
    "employee_id",
    "employee_name",
    """
    stack(
        3,
        'January', jan_salary,
        'February', feb_salary,
        'March', mar_salary
    ) as (month, salary)
    """
)
```


---

### Q12. Find Consecutive Login Days

You have a user activity dataset containing `user_id` and `login_date`. How would you identify users who logged in for at least three consecutive days?

**Solution:** Use `row_number()` and date arithmetic to identify consecutive login date groups.

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window

window_spec = (
    Window
    .partitionBy("user_id")
    .orderBy("login_date")
)

df_result = (
    df
    .withColumn("rn", F.row_number().over(window_spec))
    .withColumn(
        "grp",
        F.date_sub(F.col("login_date"), F.col("rn"))
    )
    .groupBy("user_id", "grp")
    .agg(
        F.countDistinct("login_date").alias("consecutive_days")
    )
    .filter(F.col("consecutive_days") >= 3)
    .drop("grp")
)
```


---

### Q13. Handle Data Skew During Joins

You have two large DataFrames containing customer transactions and customer details. One customer ID contains 60% of the transaction records, causing one Spark partition to process significantly more data than others. How would you resolve this data skew problem?

**Solution:** Use salting to distribute skewed keys across multiple partitions.

```python
from pyspark.sql import functions as F

num_salts = 10

transaction_salted = transaction_df.withColumn(
    "salt",
    (F.rand() * num_salts).cast("int")
)

customer_salted = customer_df.withColumn(
    "salt",
    F.explode(F.sequence(F.lit(0), F.lit(num_salts - 1)))
)

df_result = (
    transaction_salted
    .join(customer_salted, ["customer_id", "salt"], "inner")
    .drop("salt")
)
```


---

### Q14. Optimize Join Using Broadcast

You have two DataFrames: one contains 100 million employee records, and another contains only 100 department records. How would you optimize the join operation?

**Solution:** Use `broadcast()` to distribute the smaller DataFrame to worker nodes and avoid a large shuffle for the join.

```python
from pyspark.sql.functions import broadcast

df_result = employee_df.join(
    broadcast(department_df),
    on="department_id",
    how="inner"
)
```


---

### Q15. Process Only Incremental Records

You receive daily employee data from a source system. You need to process only records inserted or updated after the previous successful pipeline execution. How would you implement incremental data processing?

**Solution:** Use a watermark or last successful processing timestamp to filter incremental records.

```python
from pyspark.sql import functions as F

last_processed_timestamp = "2026-12-06 23:59:59"

df_result = df.filter(
    F.col("updated_date") > F.to_timestamp(
        F.lit(last_processed_timestamp)
    )
)
```


---

### Q16. Implement SCD Type 1

You have an employee master table and a staging table. If an employee's salary or department changes, you need to update the existing record without maintaining historical values. How would you implement SCD Type 1?

**Solution:** Use Delta Lake `MERGE` to update existing records and insert new employees.

```python
from delta.tables import DeltaTable

target_table = DeltaTable.forPath(spark, "/data/employee_master")

(
    target_table.alias("t")
    .merge(
        staging_df.alias("s"),
        "t.employee_id = s.employee_id"
    )
    .whenMatchedUpdate(set={
        "employee_name": "s.employee_name",
        "salary": "s.salary",
        "department": "s.department"
    })
    .whenNotMatchedInsertAll()
    .execute()
)
```


---

### Q17. Implement SCD Type 2

Your organization wants to maintain complete employee history whenever an employee's salary or department changes. You need to maintain `start_date`, `end_date`, and `is_current` columns. How would you implement SCD Type 2?

**Solution:** Use Delta Lake `MERGE` with staged records to expire changed records and insert new versions. The staging DataFrame should contain an update row for changed employees and a new row for inserting their latest version.

```python
from delta.tables import DeltaTable

target = DeltaTable.forPath(spark, "/data/employee_history")

(
    target.alias("t")
    .merge(
        staging_df.alias("s"),
        """
        t.employee_id = s.employee_id
        AND t.is_current = true
        AND s.merge_key = 'UPDATE'
        """
    )
    .whenMatchedUpdate(
        condition="""
        NOT (
            t.salary <=> s.salary
            AND t.department <=> s.department
        )
        """,
        set={
            "end_date": "s.start_date",
            "is_current": "false"
        }
    )
    .whenNotMatchedInsert(
        values={
            "employee_id": "s.employee_id",
            "salary": "s.salary",
            "department": "s.department",
            "start_date": "s.start_date",
            "end_date": "s.end_date",
            "is_current": "s.is_current"
        }
    )
    .execute()
)
```


---

### Q18. Read Multiple CSV Files from a Directory

You receive 100 CSV files daily in a single directory. All files have the same structure. How would you read all files into a single DataFrame and include the source filename for auditing?

**Solution:** Use `spark.read.csv()` with a wildcard path and `input_file_name()`.

```python
from pyspark.sql import functions as F

df_result = (
    spark.read
    .option("header", True)
    .option("inferSchema", True)
    .csv("/data/employees/*.csv")
    .withColumn("source_file", F.input_file_name())
)
```


---

### Q19. Handle Schema Evolution in Parquet Files

You have historical Parquet files containing five columns. New files contain two additional columns. How would you read all files while handling schema differences?

**Solution:** Use `mergeSchema` to merge compatible Parquet schemas during reading.

```python
df_result = (
    spark.read
    .option("mergeSchema", "true")
    .parquet("/data/employee_parquet/")
)
```


---

### Q20. Optimize Small File Problem

Your PySpark job processes a large dataset and writes thousands of small Parquet files to cloud storage. This increases storage overhead and slows down downstream queries. How would you reduce the number of output files?

**Solution:** Use `coalesce()` to reduce the number of output partitions before writing when a shuffle is not required.

```python
df_result = df.coalesce(10)

(
    df_result.write
    .mode("overwrite")
    .parquet("/data/output/employees/")
)
```
