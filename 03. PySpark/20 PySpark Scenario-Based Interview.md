
<div align="center">
  
# <img src="https://cdn.simpleicons.org/apachespark/E25A1C" width="40" alt="Spark"> PySpark Scenario-Based Interview Questions
 
![Status](https://img.shields.io/badge/Status-Active-16A34A?style=for-the-badge&logo=github&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-2563EB?style=for-the-badge&logo=bookstack&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Data%20Engineering-0891B2?style=for-the-badge&logo=databricks&logoColor=white)
![Questions](https://img.shields.io/badge/Questions-20-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
 
**20 real-world scenarios with clean, ready-to-adapt code**
 
</div>

<!-- The code examples assume these imports:

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.window import Window -->
<!-- ``` -->

----

## Data Transformation

### 1. A customer table has duplicates. How do you keep only the latest record per customer?

`dropDuplicates()` does not let you choose which row survives.

```python
w = (
    Window.partitionBy("customer_id")
    .orderBy(F.col("updated_at").desc())
)

latest = (
    df.withColumn("rn", F.row_number().over(w))
    .filter(F.col("rn") == 1)
    .drop("rn")
)
```

----

### 2. Find the second-highest salary in each department.

`dense_rank` handles ties without skipping ranks.

```python
w = (
    Window.partitionBy("dept")
    .orderBy(F.col("salary").desc())
)

result = (
    df.withColumn("rnk", F.dense_rank().over(w))
    .filter(F.col("rnk") == 2)
)
```

----

### 3. Find the top 3 products by revenue in each category.

`row_number` returns exactly three rows at most per category.

```python
revenue = (
    df.groupBy("category", "product")
    .agg(F.sum("amount").alias("revenue"))
)

w = (
    Window.partitionBy("category")
    .orderBy(F.col("revenue").desc())
)

top3 = (
    revenue.withColumn("rn", F.row_number().over(w))
    .filter(F.col("rn") <= 3)
)
```

----

### 4. Calculate a running total of sales for each store.

```python
w = (
    Window.partitionBy("store_id")
    .orderBy("sale_date")
    .rowsBetween(
        Window.unboundedPreceding,
        Window.currentRow,
    )
)

result = df.withColumn(
    "running_total",
    F.sum("amount").over(w),
)
```

----

### 5. Calculate month-over-month sales growth per product.

This assumes one row per product per month, with no missing months.

```python
w = (
    Window.partitionBy("product")
    .orderBy("month")
)

result = (
    df.withColumn("prev", F.lag("sales").over(w))
    .withColumn(
        "growth_pct",
        (F.col("sales") - F.col("prev"))
        / F.col("prev")
        * 100,
    )
)
```

----

### 6. Find users who logged in for 3 or more consecutive days.

Consecutive dates produce the same `grp` value.

```python
logins = (
    df.select("user_id", "login_date")
    .distinct()
)

w = (
    Window.partitionBy("user_id")
    .orderBy("login_date")
)

result = (
    logins.withColumn("rn", F.row_number().over(w))
    .withColumn("grp", F.expr("date_sub(login_date, rn)"))
    .groupBy("user_id", "grp")
    .count()
    .filter(F.col("count") >= 3)
)
```

----

### 7. Flatten a JSON file where each order has an array of items.

`explode_outer` keeps orders whose array is empty or null.

```python
flat = (
    df.withColumn("item", F.explode_outer("items"))
    .select(
        "order_id",
        "item.product_id",
        "item.qty",
    )
)
```

----

### 8. Turn monthly rows into columns.

Listing the values avoids an extra job to discover them.

```python
result = (
    df.groupBy("product")
    .pivot("month", ["Jan", "Feb", "Mar"])
    .sum("sales")
)
```

----

### 9. Find customers who have never placed an order.

A left anti join keeps only unmatched left rows.

```python
no_orders = (
    customers.join(
        orders,
        on="customer_id",
        how="left_anti",
    )
)
```

----

### 10. Fill missing ages with the average, and missing cities with `"Unknown"`.

If `age` is an integer column, the average is cast to an integer.

```python
avg_age = (
    df.select(F.avg("age"))
    .first()[0]
)

clean = (
    df.fillna({
        "age": avg_age,
        "city": "Unknown",
    })
)
```

----

## Performance Optimization


### 11. A join is stuck at 199 of 200 tasks. What do you do?

This usually indicates data skew. Check the Spark UI, enable Adaptive Query Execution, broadcast the small table if it fits in memory, handle null or hot keys separately, or salt the key.

```python
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")

N = 10

big_salted = (
    big.withColumn("salt", (F.rand() * N).cast("int"))
)

small_salted = (
    small.withColumn(
        "salt",
        F.explode(F.array(*[F.lit(i) for i in range(N)])),
    )
)

result = (
    big_salted.join(
        small_salted,
        on=["key", "salt"],
    )
    .drop("salt")
)
```

----

### 12. You join a 500 GB table with a 20 MB table. How do you optimize it?

A broadcast join sends the small table to every executor, which avoids shuffling the large table.

```python
result = (
    large.join(
        F.broadcast(small),
        on="id",
    )
)
```

----

### 13. Your job fails with an OutOfMemory error. How do you troubleshoot it?

- **Driver:** Avoid `collect()` and `toPandas()` on large data.
- **Executor:** Check skew, partitions, and unused caches.
- **Configuration:** Set executor options before the application starts.

```python
spark = (
    SparkSession.builder
    .config("spark.executor.memory", "8g")
    .config("spark.executor.memoryOverhead", "2g")
    .config("spark.executor.cores", "4")
    .config("spark.sql.shuffle.partitions", "400")
    .getOrCreate()
)
```

----

### 14. Your pipeline writes thousands of tiny files. How do you fix it?

Use `coalesce(n)` to reduce partitions without a full shuffle, or `repartition(n)` for evenly sized output. With Delta Lake, run `OPTIMIZE`.

```python
(
    df.coalesce(10)
    .write
    .mode("overwrite")
    .parquet(output_path)
)
```

----

### 15. A Python UDF is slowing your job. What are the alternatives?

Use built-in functions first because Catalyst can optimize them. Otherwise, use a vectorized pandas UDF.

```python
result = (
    df.withColumn("name_upper", F.upper("name"))
)
```

----

### 16. One DataFrame is used in five different actions. What do you do?

Without persisting, Spark may recompute the lineage for each action.

```python
df.persist()
df.count()

# Run the other actions here.

df.unpersist()
```

----

## Pipelines and Production

### 17. How do you handle corrupt records in a CSV file?

`PERMISSIVE` mode keeps bad rows so they can be inspected.

```python
schema = """
id INT,
name STRING,
amount DOUBLE,
_corrupt STRING
"""

df = (
    spark.read
    .schema(schema)
    .option("header", True)
    .option("mode", "PERMISSIVE")
    .option("columnNameOfCorruptRecord", "_corrupt")
    .csv(path)
    .cache()
)

bad = (
    df.filter(F.col("_corrupt").isNotNull())
)

good = (
    df.filter(F.col("_corrupt").isNull())
    .drop("_corrupt")
)
```

----

### 18. How do you load only new or changed records each day?

Then `MERGE` into the target. For late data, reread a small overlap window and let the merge prevent duplicates.

```python
last_ts = (
    spark.table("target")
    .agg(F.max("updated_at"))
    .first()[0]
)

if last_ts is None:
    new_data = source
else:
    new_data = (
        source.filter(
            F.col("updated_at") > F.lit(last_ts)
        )
    )
```

----

### 19. How do you implement SCD Type 2 with Delta Lake?

This assumes `address` is non-null and `updates` has one row per `id`. The null merge key forces the new version of a changed record to be inserted.

```python
from delta.tables import DeltaTable

target = DeltaTable.forName(spark, "customers")

current = (
    target.toDF()
    .filter(F.col("is_current") == True)
)

changed = (
    updates.alias("u")
    .join(current.alias("c"), on="id")
    .filter("u.address <> c.address")
    .select("u.*")
)

staged = (
    changed.withColumn(
        "merge_key",
        F.lit(None).cast("long"),
    )
    .unionByName(
        updates.withColumn("merge_key", F.col("id"))
    )
)

(
    target.alias("t")
    .merge(
        staged.alias("s"),
        "t.id = s.merge_key AND t.is_current = true",
    )
    .whenMatchedUpdate(
        condition="t.address <> s.address",
        set={
            "is_current": "false",
            "end_date": "current_date()",
        },
    )
    .whenNotMatchedInsert(
        values={
            "id": "s.id",
            "address": "s.address",
            "is_current": "true",
            "start_date": "current_date()",
            "end_date": "null",
        }
    )
    .execute()
)
```

----

### 20. How do you count streaming events when data arrives late and may be duplicated? (Spark 3.5+)

The watermark limits how much state Spark keeps. Use checkpointing so the query can recover.

```python
result = (
    events
    .withWatermark("event_time", "10 minutes")
    .dropDuplicatesWithinWatermark(["event_id"])
    .groupBy(F.window("event_time", "5 minutes"))
    .count()
)
```

**Interview tip:** For each scenario, explain your approach and its trade-off (shuffle, memory, or skew) before writing code.
