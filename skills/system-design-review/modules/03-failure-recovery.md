# 03 Lens: Failure and recovery

**Question:** What breaks when something fails halfway, and does the system recover by itself?
**Output:** findings with ids `FR-n`, in the format of `references/finding-format.md`. Every finding here must include a Trigger and a Sequence line.

Think like someone trying to break the system in production. Do not stop at the existing `try/except`. The bugs live between steps.

## Method

1. Take each critical flow in the system map.
2. List its steps that have a side effect (a write, a message sent, an outside call, a status change).
3. At each boundary between two such steps, ask every question below.
4. Read the code at that boundary to see what actually happens. Write a finding only when you can show the sequence.

## Questions at every boundary

- The process crashes right here. What state is left behind? Who notices?
- The same request or message arrives twice. What happens?
- The write succeeded but the response was lost. The caller retries. What happens?
- The outside service is slow, or down. Is there a timeout? A retry? A limit on retries?
- A retry runs while the first attempt is still running.
- The app restarts. Does in-progress work resume, restart, or get stuck?
- Two workers pick the same job.
- Step A succeeded and step B failed. Is A undone, or retried, or ignored?
- Can the system recover without a person fixing data by hand?

## What to look for

| Pattern | Hint |
| --- | --- |
| Outside call with no timeout | search `requests.`, `http`, `fetch`, `client.` near the call |
| Retry that is not safe to repeat | retry around a non-idempotent write |
| Unlimited retry or no backoff | loops with `while True`, `sleep` |
| In-progress state with no expiry | status like `IN_PROGRESS`, `RUNNING` set but never timed out |
| Swallowed errors | bare `except`, empty `catch`, errors only logged |
| Queue with no limit | in-memory lists/queues, no max size |
| No cleanup after partial failure | created resource, then failure, nothing removes it |
| No shutdown handling | no signal handling, no release of locks/leases |
| Work lost on restart | in-memory queues, threads holding the only record |

## Finding hints

- Sequence: 3 to 6 short steps from trigger to bad outcome.
- Current handling: say what the code does at that point, and cite the line.
- Fix: name the mechanism (lease with expiry, idempotency key, outbox, timeout value placeholder, reconciliation job), and where it goes.

**Done when:** every critical flow in the map was walked at every boundary, and every citation was re-checked against the code.
**Do not:** write "improve error handling". Do not report a scenario you cannot trace in the code. If it is plausible but unproven, label it `Potential Risk`.
