# 01 Map

**Question:** What does the system actually do, and how is it built?
**Output:** a short system map (Markdown, at most about 60 lines), kept in your working notes. The lenses share it, so it must be accurate. Facts only. Write no files.

## Steps

1. **Inventory.** Find and read (not just list) each of these that exists:
   - entry points (main, server start, CLI, handlers) and routes/APIs
   - core business logic modules
   - background workers, schedulers, queues, event consumers
   - data stores and how they are accessed (ORM, raw SQL, files, caches)
   - external services called
   - auth / authorization code
   - configuration and environment handling
   - deploy files (Dockerfile, compose, k8s, CI)
   - logging / metrics / health endpoints
   - the test folders
2. **Trace 3 to 5 critical flows from start to end.** Pick flows that write data, call outside services, run asynchronously, or enforce auth. For each step note the file and line. Follow the error path too: what happens when a step fails?
3. **Find the state machines.** Any `status` / `state` column or enum: list the values and which code moves between them.
4. **Mark inference.** If you are guessing the intent behind a choice, prefix it with `Inferred:`. Everything else must be something you read.
5. If a design document was given, do not copy its claims into the map. The map describes the code.

## Map template

```markdown
## System map
**Summary:** <2 to 3 sentences: what it does, main stack, how it runs>
**Components:** <name: responsibility (`path`)> one per line
**Flows:**
- <Flow name>: 1. <step> (`file:line`) 2. <step> (`file:line`) ... Failure path: <what happens> (`file:line`)
**Data stores:** <store: what it holds, who writes, who reads>
**State machines:** <entity: A -> B -> C (`file:line`)>
**Background work:** <worker/job: trigger, what it does (`file:line`)>
**External dependencies:** <service: where called (`file:line`), timeout/retry present? yes/no/unknown>
**Config, deploy, observability, tests:** <short bullets with paths>
**Unknowns:** <what you could not determine>
```

**Done when:** every part is filled or says "none found", and every flow step has a file and line you actually opened.
**Do not:** judge or recommend here. That is for the lenses.
