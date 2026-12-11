# 04 Lens: Data integrity and concurrency

**Question:** Can the data end up wrong when operations overlap, repeat, or are interrupted?
**Run when** the system stores state or shares mutable state. Skip if stateless.
**Output:** findings with ids `DC-n`, in the format of `references/finding-format.md`.

## Method

1. From the system map, list every place data is written, and every state machine.
2. For each write path, look at transaction boundaries, uniqueness, and what happens if two requests run at the same time on the same record.
3. For each state change, check whether it is conditional on the expected current state.

## What to look for

- **Check-then-act without protection:** read a row, decide, write, with no lock, no unique constraint and no conditional update. Two requests can both pass the check.
- **Lost updates:** read-modify-write without a version, lock or atomic update.
- **Transaction boundaries:** several writes that must go together but commit separately; or a transaction held open across a slow outside call.
- **Writes to two places** (database and queue, database and search index, database and cache) with no way to repair a half-finished pair.
- **Idempotency:** can the same create or update be repeated safely? Is there a natural key or an idempotency key?
- **State transitions:** updates that set a status without `WHERE status = <expected>`. Can a record go backwards or skip a state?
- **Uniqueness:** duplicates possible because a unique key or index is missing.
- **Ownership:** two components write the same data with different rules.
- **Deletes and cascades:** orphaned rows or files, stale references, soft vs hard delete inconsistency.
- **Stale reads:** caches or replicas used where fresh data is required.
- **Ordering:** code that assumes messages or events arrive once and in order.

## Finding hints

- What happens: describe the interleaving ("request A reads at line X, request B reads at line X, both write at line Y").
- Prefer evidence that shows the missing protection: the query or write at that line.
- Fix: name the exact tool (unique constraint, conditional update, `SELECT ... FOR UPDATE`, version column, idempotency key, outbox).

**Done when:** every write path in the map was examined, and every citation was re-checked against the code.
**Do not:** claim a race exists if a lock, constraint or conditional update prevents it. Check first.
