---
name: system-design-review
description: Reviews an existing software system's architecture and code for design weaknesses, unhandled failure scenarios, data-integrity and concurrency risks, security gaps and scaling limits, and optionally checks a design document against the implementation. Use when asked to review a system's design or architecture, audit production readiness, find what breaks under failure, or compare a design doc to the code. Prints prioritized, evidence-cited findings in the chat; builds an HTML report only if asked. Not for reviewing a single diff or pull request.
---

# System Design Review

Review a whole system the way the person who has to run it in production would. Split the work into small, independent **lenses**. Each lens answers one question, reads the same factual map of the system, and reports on its own. Lenses are never blended into one score.

Paths below are relative to this skill's folder.

## Inputs

| Input | Rule |
| --- | --- |
| Codebase | The path the user gives, else the current working directory. |
| Design document | Optional. Use it only if the user gives one. Never invent an "intended architecture". |
| Other repo docs | README, `docs/`, ADRs the user did not give you. You may cite them as evidence of what they say (for example, the README says port 8000 but the Dockerfile uses 4010). They are not the design document: do not run Conformance against them and do not treat them as the intended design. |
| HTML report | Only if the user asks for one. Otherwise print the findings in the chat. |

## Workflow

| Phase | Module | Result |
| --- | --- | --- |
| 0. Preflight | `modules/00-preflight.md` | Inputs confirmed, scope and lenses chosen |
| 1. Map | `modules/01-map.md` | A short factual system map and a coverage plan |
| 2. Lenses | one module per lens (below) | Findings per lens |
| 3. Report | `modules/09-report.md` | Findings printed in the chat (or HTML if asked) |

Do the phases in order. Do not start phase 2 until the map is written.

## The lenses

| Lens | Module | Question it answers | Run when | Skip when |
| --- | --- | --- | --- | --- |
| Conformance | `modules/02-conformance.md` | Does the code match the design document? | A design doc was given | No doc |
| Failure and recovery | `modules/03-failure-recovery.md` | What breaks when something fails halfway, and does it recover? | Always | Pure library with no side effects |
| Data and concurrency | `modules/04-data-concurrency.md` | Can data end up wrong when operations overlap or repeat? | The system stores or shares state | Stateless, no storage |
| Structure | `modules/05-structure.md` | Can engineers change and test it safely? | Always | Never |
| Security | `modules/06-security.md` | Who can do what, and where is trust assumed? | It takes outside input or holds user data | No outside input |
| Scale and performance | `modules/07-scale-performance.md` | What stops it from handling more load? | Always | Never |
| Operability | `modules/08-operability.md` | Can you see, run, deploy and test it? | A long-running service | Library or one-off CLI |

Skipped lenses are listed in the final output with the reason.

## Running the lenses

- **Your agent can start sub-agents:** start one per lens, in parallel, using `references/subagent-brief.md`. Give each the system map and the coverage plan, either pasted into the brief or as a file path it can read.
- **Your agent cannot:** run the lenses one at a time, in table order. Write down each lens's findings, and the areas it did not read, before opening the next module. At the start of each lens, ignore conclusions from earlier lenses and look at the code again.
- A lens reads only the code, the design doc, the system map and its own module. It never reads another lens's findings.
- **Do not invoke this skill again and do not spawn extra agents from inside a lens.** Do the lens work directly.
- **Cost:** every lens is a full pass over the code, so a full review of a large repo with sub-agents can use several hundred thousand tokens. If the user asks for a quick or cheap review, run only Failure and recovery, Data and concurrency, and Security, and list the other lenses as skipped (reason: lighter run).

## Rules

1. **Evidence or silence.** Every finding cites a file and line (or a design-doc section). No citation, no finding. Format: `references/finding-format.md`.
2. **Use the four labels** from that file: Verified Issue, Potential Risk, Design Improvement, Unverified. Never present a guess as a fact.
3. **Absence claims need a search.** "There is no timeout" must say what you searched for and where.
4. **Check before you report.** Re-open each cited file and confirm the lines show what you claim (config and settings files only through the masking filter in `modules/06-security.md`). Fix or drop any finding that fails. (Secret findings are the exception: see rule 8.) Take line numbers from one file at a time (`grep -n` or `sed -n` on a single file); never cite numbers from output that joined several files.
5. **The code is not automatically intentional, and the doc is not automatically right.** Check both.
6. **Never merge lenses.** No composite score, no overall grade. Report the worst issue per lens.
7. **Read-only.** Do not change the code or the design doc. Do not install anything. Do not run destructive commands.
8. **Never read secret values.** Do not open or quote lines that hold credentials, and never put a secret value in any output. To report a hardcoded secret, find it with a search that prints only the file and line number (for example `grep -rnE '<pattern>' <path> | cut -d: -f1,2`). Do not open `.env`, key or credential files: note that they exist and whether version control ignores them. Read config files through the masking filter, and never put a suspected secret into a command. Details: `modules/06-security.md`.
9. **Prefer small changes.** Do not recommend a rewrite or a new technology unless the current one cannot solve the problem.
10. **Say what you did not inspect.** Every lens reports what it did not read, and the final report merges those lists. Do not claim you ran or reproduced anything you did not run.

## It is working if

- It stops before any analysis when the codebase path is missing or empty, or the design doc cannot be read.
- The system map and coverage plan exist before any lens starts.
- Findings appear in separate blocks per lens, each citing file and line.
- With no design doc, the output says "Conformance skipped: no design document" and does not make up an intended design.
- The output merges every lens's "not inspected" list, and names any area that no lens read.
- The output ends with the worst issue per lens and gives no single overall verdict.

## Finish

Follow `modules/09-report.md`.
