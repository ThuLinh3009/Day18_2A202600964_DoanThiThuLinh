# Reflection — Top 5 Lakehouse Anti-Patterns

## Anti-pattern most likely to affect our team: Small Files Problem

In an LLM observability pipeline — the exact use case of NB4 — every API
request generates a log event in near-real-time. The natural ingestion
pattern is micro-batch or streaming: thousands of tiny appends per minute,
one file per batch. Left unchecked, this produces hundreds of thousands of
small Parquet files within days.

Our team is especially at risk because the pressure to minimize latency
("get logs into Bronze fast") directly conflicts with write-efficiency. Each
engineer optimizes their ingestion job locally without seeing the cumulative
file count. By the time query performance degrades, the table already has
500K files and a full OPTIMIZE takes hours.

NB2 made this concrete: 200 appends → 200 files → 228 ms per point-query.
After `compact()` + `z_order(["user_id"])`: 55 files → 23 ms — a 9.7×
speedup with zero change to the data. The fix is not a one-time patch but a
scheduled OPTIMIZE cadence (e.g., hourly compaction on Bronze, daily Z-order
on Silver) wired into the pipeline from day one.

The lesson: small-file debt compounds silently and is expensive to repay at
scale.
