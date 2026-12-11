# 07 Lens: Scale and performance

**Question:** What stops this system from handling more load, and what gets slow first?
**Output:** findings with ids `SP-n`, in the format of `references/finding-format.md`.

You are reading code, not running a benchmark. Do not state numbers you did not measure. Without a measurement, label findings `Potential Risk` and say what to measure.

## Method

1. From the map, find the hot path: the flows that run on every request or on large data.
2. Look at what each step costs and what grows with load or data size.
3. Check what limits concurrency and what happens when it is exceeded.

## What to look for

- **Slow work in the request path:** long jobs, outside calls or large computations done before replying.
- **Unbounded concurrency or queues:** unlimited threads, tasks or in-memory queues; no backpressure or limit; no rejection when full.
- **Database patterns:** N+1 queries, queries in loops, queries filtering on columns with no index (compare the query with the schema or migrations), `SELECT *` on large rows, no pagination.
- **Memory:** loading a whole table, file or result set into memory.
- **Repeated work:** the same expensive computation or call per request with no caching, or caching with no invalidation.
- **Single-instance limits:** state held in one process (in-memory sessions, local files, singletons) that blocks running several copies.
- **Contention:** one lock, one row, or one worker that everything waits on.
- **Resource management:** connections or pools without limits; handles not released.
- **Serialization overhead:** converting large payloads back and forth.

## Finding hints

- What happens: say what grows (rows, requests, payload size) and what it hits (memory, connections, latency).
- Fix: the cheapest fix first (index, batch, limit, pagination), then structural ones.
- If you suggest a measurement, put it in the Fix line: what to measure and where.

**Done when:** the hot paths in the map were examined, and every citation was re-checked against the code.
**Do not:** invent latency or throughput figures. Do not recommend new infrastructure when a code or index change fixes it.
