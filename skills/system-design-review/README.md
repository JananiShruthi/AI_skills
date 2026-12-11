# system-design-review

An agent skill that reviews a whole software system (architecture, failure handling, data integrity, security, scale, operability) and reports prioritized findings, each citing the file and line it comes from. It works with a design document (it checks the doc against the code) or without one (it reads the code and invents nothing).

It is plain Markdown. No scripts, no dependencies, so any agent that can read files can follow it.

## How it works

The review is split into small modules. Each lens reads the same short system map, works on its own, and reports on its own. Lenses are never merged into one score.

| Phase | What happens |
| --- | --- |
| 0 Preflight | Confirm the codebase and optional design doc. Stop on a bad path. |
| 1 Map | Write a short factual system map. |
| 2 Lenses | Conformance, failure and recovery, data and concurrency, structure, security, scale and performance, operability. One module each. |
| 3 Report | Print the findings in the chat. Build an HTML report only if you ask. |

## Install

Copy this folder (keep the name `system-design-review`) into your agent's skills location, or point your agent at `SKILL.md`. The exact folder differs per agent, so check your agent's documentation. For agents with no skill support, paste `SKILL.md` as the instruction and keep the other files next to it.

## Use

> Review the design of this system with the system-design-review skill. Codebase: `.` Design doc: `docs/design.pdf` (optional).

Add "and give me an HTML report" if you want a file.

## Cost

Each lens is a full pass over the code. On a large repo, a full review with one sub-agent per lens can use several hundred thousand tokens (test runs on a roughly 200-file Python service used about 615k tokens in 2.5 minutes, and about 1.04M tokens in 3.8 minutes once the coverage plan made the lenses read more code and find about three times as many issues). For a cheaper run, ask for a quick review: it runs only the failure and recovery, data and concurrency, and security lenses.

## Limits

- It reads code. It does not run the system or measure performance, so such findings are labelled as risks, not facts.
- Large repos are reviewed on their critical paths. The output merges what every lens did not read and names any area no lens covered.
- Repo docs you did not hand over (README, `docs/`) can be cited as evidence, but they are never treated as the design document.
- Quality depends on the agent and model. Treat findings as leads and read the cited lines.
