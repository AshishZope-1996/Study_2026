# 20 PySpark Scenario-Based Interview Questions

The code examples assume these imports:

```python
from pyspark.sql import functions as F
from pyspark.sql.window import Window
```

## Data Transformation

### 1. A customer table has duplicates. How do you keep only the latest record per customer?

```python
w = Window.partitionBy("customer_id").orderBy(F.col("updated_at").desc())
latest = df.withColumn("rn", F.row_number().over(w)).filter("rn = 1").drop("rn")
```

`dropDuplicates()` doesn't let you choose which row survives.

### 2. Find the second-highest salary in each department.

```python
w = Window.partitionBy("dept").orderBy(F.col("salary").desc())
result = df.withColumn("rnk", F.dense_rank().over(w)).filter("rnk = 2")
```

`dense_rank` handles ties without skipping ranks.

### 3. Find the top 3 products by revenue in each category.

```python
rev = df.groupBy("category", "product").agg(F.sum("amount").alias("revenue"))
w = Window.partitionBy("category").orderBy(F.col("revenue").desc())
top3 = rev.withColumn("rn", F.row_number().over(w)).filter("rn <= 3")
```

### 4. Calculate a running total of sales for each store.

```python
w = (Window.partitionBy("store_id").orderBy("sale_date")
     .rowsBetween(Window.unboundedPreceding, Window.currentRow))
result = df.withColumn("running_total", F.sum("amount").over(w))
```

### 5. Calculate month-over-month sales growth per product.

This assumes one row per product per month, with no missing months.

```python
w = Window.partitionBy("product").orderBy("month")
result = (df.withColumn("prev", F.lag("sales").over(w))
            .withColumn("growth_pct", (F.col("sales") - F.col("prev")) / F.col("prev") * 100))
```

### 6. Find users who logged in for 3 or more consecutive days.

```python
d = df.select("user_id", "login_date").distinct()
w = Window.partitionBy("user_id").orderBy("login_date")
result = (d.withColumn("rn", F.row_number().over(w))
           .withColumn("grp", F.expr("date_sub(login_date, rn)"))
           .groupBy("user_id", "grp").count()
           .filter("count >= 3"))
```

Consecutive dates produce the same `grp` value.

### 7. Flatten a JSON file where each order has an array of items.

```python
flat = (df.withColumn("item", F.explode_outer("items"))
          .select("order_id", "item.product_id", "item.qty"))
```

`explode_outer` keeps orders whose array is empty or null.

### 8. Turn monthly rows into columns.

```python
result = df.groupBy("product").pivot("month", ["Jan", "Feb", "Mar"]).sum("sales")
```

Listing the values avoids an extra job to discover them.

### 9. Find customers who have never placed an order.

```python
no_orders = customers.join(orders, "customer_id", "left_anti")
```

### 10. Fill missing ages with the average, and missing cities with "Unknown".

```python
avg_age = df.select(F.avg("age")).first()[0]
clean = df.fillna({"age": avg_age, "city": "Unknown"})
```

If `age` is an integer column, the average is cast to an integer.

## Performance Optimization

### 11. A join is stuck at 199 of 200 tasks. What do you do?

This usually indicates data skew. Check task sizes in the Spark UI, then:

- Enable Adaptive Query Execution (`spark.sql.adaptive.enabled` and `spark.sql.adaptive.skewJoin.enabled`).
- Broadcast the smaller table if it fits in memory.
- Handle null or hot keys separately.
- Salt the key:

```python
N = 10
big_s = big.withColumn("salt", (F.rand() * N).cast("int"))
small_s = small.withColumn("salt", F.explode(F.array(*[F.lit(i) for i in range(N)])))
result = big_s.join(small_s, ["key", "salt"]).drop("salt")
```

### 12. You join a 500 GB table with a 20 MB table. How do you optimize it?

```python
result = large.join(F.broadcast(small), "id")
```

A broadcast join sends the small table to every executor, which avoids shuffling the large one.

### 13. Your job fails with an OutOfMemory error. How do you troubleshoot?

- **Driver:** avoid `collect()` and `toPandas()` on large data, and check for oversized broadcasts.
- **Executor:** look for skew, increase shuffle partitions, and unpersist unused caches.
- **Configuration:** tune `spark.executor.memory`, `spark.executor.memoryOverhead` and cores per executor.

### 14. Your pipeline writes thousands of tiny files. How do you fix it?

Use `coalesce(n)` to reduce partitions without a full shuffle, or `repartition(n)` for evenly sized output. Avoid partitioning on high-cardinality columns. With Delta Lake, run `OPTIMIZE`.

### 15. A Python UDF is slowing your job. What are the alternatives?

Use built-in functions first, since Catalyst can optimize them. If custom logic is unavoidable, use a vectorized pandas UDF.

```python
df = df.withColumn("name_upper", F.upper("name"))
```

### 16. One DataFrame is used in five different actions. What do you do?

```python
df.persist()
df.count()      # materializes the cache
# ... run the other actions
df.unpersist()
```

Without persisting, Spark may recompute the lineage for each action.

## Pipelines and Production

### 17. How do you handle corrupt records in a CSV file?

```python
schema = "id INT, name STRING, amount DOUBLE, _corrupt STRING"
df = (spark.read.schema(schema)
      .option("header", True)
      .option("mode", "PERMISSIVE")
      .option("columnNameOfCorruptRecord", "_corrupt")
      .csv(path)
      .cache())
bad = df.filter(F.col("_corrupt").isNotNull())
good = df.filter(F.col("_corrupt").isNull()).drop("_corrupt")
```

### 18. How do you load only new or changed records each day?

```python
last_ts = spark.table("target").agg(F.max("updated_at")).first()[0]
new = source if last_ts is None else source.filter(F.col("updated_at") > F.lit(last_ts))
```

Then `MERGE` into the target. In an interview, mention late-arriving data: reread a small overlap window and rely on the merge to prevent duplicates.

### 19. How do you implement SCD Type 2 with Delta Lake?

This assumes `address` is non-null and `updates` has one row per `id`.

```python
from delta.tables import DeltaTable

target = DeltaTable.forName(spark, "customers")
current = target.toDF().filter("is_current = true")

changed = (updates.alias("u").join(current.alias("c"), "id")
           .filter("u.address <> c.address").select("u.*"))

staged = (changed.withColumn("merge_key", F.lit(None).cast("long"))
          .unionByName(updates.withColumn("merge_key", F.col("id"))))

(target.alias("t")
 .merge(staged.alias("s"), "t.id = s.merge_key AND t.is_current = true")
 .whenMatchedUpdate(condition="t.address <> s.address",
                    set={"is_current": "false", "end_date": "current_date()"})
 .whenNotMatchedInsert(values={
     "id": "s.id", "address": "s.address", "is_current": "true",
     "start_date": "current_date()", "end_date": "null"})
 .execute())
```

The null merge key forces the new version of a changed record to be inserted.

### 20. How do you count streaming events when data arrives late and may be duplicated?

```python
result = (events
          .withWatermark("event_time", "10 minutes")
          .dropDuplicatesWithinWatermark(["event_id"])   # Spark 3.5+
          .groupBy(F.window("event_time", "5 minutes"))
          .count())
```

The watermark limits how much state Spark keeps. Use checkpointing so the query can recover after a failure.

**Interview tip:** for each scenario, explain your approach and its trade-off (shuffle, memory or skew) before writing code.