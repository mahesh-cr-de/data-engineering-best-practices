# PySpark Best Practices

## 1. Use the DataFrame API

- Prefer built-in Spark SQL/DataFrame functions; they allow Catalyst optimization and whole-stage code generation.
- Avoid Python UDFs when a native expression exists. If unavoidable, benchmark a pandas UDF and document its serialization cost.
- Do not use `collect()`, `toPandas()`, or `display()` on unbounded or production-scale data.
- Keep transformation functions pure: accept a DataFrame and return a DataFrame.
- Use explicit aliases and qualified column references after joins.

```python
from pyspark.sql import DataFrame, functions as F

def valid_orders(df: DataFrame) -> DataFrame:
    return (
        df.select("order_id", "customer_id", "order_ts", "amount")
          .filter(F.col("order_id").isNotNull())
          .filter(F.col("amount") >= 0)
          .withColumn("order_date", F.to_date("order_ts"))
    )
```

## 2. Schemas and data contracts

- Define ingestion schemas explicitly; schema inference is a development convenience, not a production contract.
- Parse corrupt input into a quarantine path with source file and rejection reason.
- Treat schema evolution as a reviewed compatibility change.
- Store event timestamps in UTC and distinguish event time from ingestion time.
- Validate uniqueness, nullability, accepted values, ranges, referential integrity, and freshness.
- Add technical audit fields such as `ingested_at`, `source_file`, `batch_id`, and `record_hash` where useful.

## 3. Partitioning and file layout

- Partition on columns frequently used for pruning and having moderate cardinality, commonly a date.
- Do not partition by high-cardinality identifiers such as transaction or customer IDs.
- Target healthy file sizes for the platform and workload; many tiny files increase listing and scheduling overhead.
- Control output partitions intentionally with `repartition` before wide distribution and `coalesce` only when reducing partitions.
- Compact small files and remove obsolete files according to an agreed retention policy.
- Never infer optimal partition count from a fixed rule; use data size, skew, cores, and observed task duration.

## 4. Joins and shuffles

- Filter and project before joins to reduce shuffle volume.
- Broadcast only genuinely small relations and confirm the physical plan.
- Join on compatible data types and normalized keys.
- Detect skew from task duration and shuffle metrics; address it with better keys, pre-aggregation, adaptive execution, or carefully designed salting.
- Avoid repeated wide transformations and unnecessary `distinct()` calls.
- Use `explain()` and Spark UI evidence before adding hints.

## 5. Caching and memory

- Cache only a reused, expensive intermediate result.
- Choose a persistence level deliberately, materialize it once, and `unpersist()` promptly.
- Do not cache input and output indiscriminately; Delta/Parquet scans may already be efficient.
- Avoid very wide rows and oversized serialized objects.
- Do not solve inefficient plans by only increasing worker memory.

## 6. Delta Lake writes

- Prefer Delta tables for ACID transactions, schema controls, history, and reliable streaming.
- Use `MERGE` with stable business keys for upserts and late-arriving updates.
- Deduplicate the source deterministically before a merge; multiple source rows per target key are ambiguous.
- Use replace predicates or dynamic partition overwrite for scoped rewrites rather than replacing an entire table.
- Enable schema evolution only for intentional, compatible changes.
- Coordinate `VACUUM` retention with streaming, time travel, rollback, and audit requirements.
- Optimize table layout based on actual filter patterns; avoid partition and optimization cargo cults.

## 7. Incremental and streaming workloads

- Use durable checkpoints in storage dedicated to the query; never share a checkpoint between streams.
- Design `foreachBatch` logic to be idempotent because a micro-batch may be retried.
- Define watermarks from measured lateness and the business correction window.
- Track source offsets, maximum event time, processed batch IDs, and target commit versions.
- Use Auto Loader or an equivalent incremental file-discovery mechanism at scale.
- Plan explicitly for backfills: isolate their compute, bound their range, and prevent overlap with normal processing.

## 8. Testing

- Unit-test transformations using small local DataFrames and explicit schemas.
- Compare schema and content without depending on row order unless ordering is part of the contract.
- Include nulls, duplicates, malformed values, timezone boundaries, late records, and skewed keys.
- Integration-test Delta `MERGE`, reruns, schema changes, checkpoints, and concurrent-write behavior.
- Assert data-quality outcomes and rejected-record behavior, not only successful completion.

## 9. Observability and tuning workflow

Record input/output rows, bytes, rejected rows, duration, shuffle read/write, spill, task skew, and table version. For a slow workload:

1. Confirm that time is spent in Spark rather than cluster startup or external I/O.
2. Inspect the physical plan and Spark UI stages.
3. Check partition pruning, scan volume, shuffle, spills, skew, and file counts.
4. Change one variable and measure against the baseline.
5. Retain the change only when it improves the representative workload.

## 10. Review checklist

- [ ] Production reads use explicit schemas and select only needed columns.
- [ ] Transformations use native functions instead of avoidable UDFs.
- [ ] Join strategy, partitioning, and table layout have evidence behind them.
- [ ] Writes are idempotent and source duplicates are handled deterministically.
- [ ] Streaming checkpoints, watermarks, and backfills are designed explicitly.
- [ ] No driver-bound operation can receive unbounded data.
- [ ] Data-quality and operational metrics are emitted for every run.
