# Finding format

Every lens reports findings in this plain Markdown format, one block per finding.

```markdown
### FR-1 · P1 · Verified Issue — Job stays IN_PROGRESS forever if the worker crashes
- **Where:** `app/worker.py:12` (`claim_job`): status set to IN_PROGRESS and committed before the work runs.
- **Trigger:** The worker process is killed after claiming a job.            (failure lens only)
- **Sequence:** (failure lens only, 3 to 6 steps)
  1. `claim_job` sets IN_PROGRESS and commits.
  2. The worker crashes.
  3. Nothing selects IN_PROGRESS rows again, so the job is never retried.
- **What happens:** The claim records no owner and no expiry.
- **Current handling:** None found.
- **Impact:** The user's request hangs and needs a manual database fix.
- **Fix:** Store a lease expiry on claim, renew it while working, and let `claim_job` also take rows whose lease expired.
- **Trade-offs:** One extra column and a slightly more complex claim query.
- **Searched:** `IN_PROGRESS` in `app/`; `lease|expire|timeout` in `app/worker.py`.   (only for "missing X" claims)
- **Related:** DC-1   (optional: same root cause found by another lens)
```

## IDs

Lens code plus a number: `CF` conformance, `FR` failure and recovery, `DC` data and concurrency, `ST` structure, `SE` security, `SP` scale and performance, `OP` operability.

## Where (evidence)

- Cite `path/to/file.ext:line` relative to the codebase root. Add the function or class name in parentheses. Use a range (`file:10-25`) when it spans lines.
- Only cite lines you opened.
- For a design document use `Doc §<section>` and quote the section name exactly. A conformance finding cites both the doc section and the code.
- A finding with no citation is not allowed, except `Unverified`, which must say what is missing.

## Labels

| Label | Use when |
| --- | --- |
| Verified Issue | The code (or the doc) directly shows it. You can point at the lines. |
| Potential Risk | A realistic failure under specific conditions, not shown to have happened. |
| Design Improvement | Not broken, but a clearly better design. |
| Unverified | Could not be established from what you could read. |

## Priority

| Priority | Meaning |
| --- | --- |
| P0 | Data loss or corruption, security exposure, or a major outage risk. |
| P1 | Significant correctness, reliability or operational risk. |
| P2 | Maintainability, scalability, performance or resilience improvement. |
| P3 | Optimization or long-term improvement. |

Justify priority by the impact, not by taste. A Potential Risk can be P0 if the impact is severe and the trigger is realistic.

## Absence claims

"Missing X" (no timeout, no auth check, no test) needs a **Searched** line listing the terms and places you searched. Without it, do not report the finding.

## Writing rules

- Say how it fails, step by step. "Improve error handling" is not a fix.
- Keep each finding to about 8 to 10 lines.
- Never write secret values. Cite file and line only.
