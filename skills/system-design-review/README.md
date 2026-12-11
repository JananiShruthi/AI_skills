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

## Limits

- It reads code. It does not run the system or measure performance, so such findings are labelled as risks, not facts.
- Large repos are reviewed on their critical paths; the output says what was not inspected.
- Quality depends on the agent and model. Treat findings as leads and read the cited lines.
