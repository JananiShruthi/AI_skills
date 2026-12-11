# 08 Lens: Operability and testing

**Question:** Can you see what the system is doing, run it safely, and trust the tests?
**Run when** the system is a long-running service. Skip for a library or one-off CLI.
**Output:** findings with ids `OP-n`, in the format of `references/finding-format.md`.

## Method

1. From the map, check the logging, metrics, health and deploy files.
2. Imagine an incident: a request failed at 3 a.m. Could you find out why from what the system records?
3. Read the tests. Check which of the critical flows and failure paths they cover.

## What to look for

- **Logs:** unstructured or missing logs on failures; no request or correlation id to follow a request across components; secrets or personal data in logs.
- **Metrics and alerts:** no counters or timings for the critical flows; nothing signals stuck jobs, growing queues or repeated failures.
- **Health checks:** none, or a health check that does not test the dependencies the service needs.
- **Config:** settings scattered or undocumented; no validation at startup; defaults that are unsafe in production.
- **Deploy and lifecycle:** no graceful shutdown, migrations that block or are not reversible, no readiness separate from liveness.
- **Recovery tooling:** no way to see or repair stuck work without direct database edits.
- **Tests:** critical flows with no test; failure paths (timeouts, duplicates, crashes) untested; tests that mock away the behavior that matters; no way to inject failures.

## Finding hints

- For "missing X" findings, add a Searched line (what you searched and where). A missing test is an absence claim.
- Fix: say which test to add (name the scenario) or which signal to emit (name the metric or log field).

**Done when:** logging, metrics, health, config, deploy and tests were each checked, and every citation was re-checked against the code.
**Do not:** list generic observability advice that is not tied to a flow in this system.
