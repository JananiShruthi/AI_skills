# 01 Map

**Question:** What does the system actually do, how is it built, and who reads which part?
**Output:** a short system map and a coverage plan (Markdown, at most about 70 lines), kept in your working notes. The lenses share it, so it must be accurate. Facts only. Write no files.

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
6. **Plan coverage.** Split the code into its main areas (top-level packages or folders) and note roughly how many source files each has. Then assign areas to the lenses that will run, by name:
   - every critical path and every area with more than about 10% of the source files goes to at least two lenses, so no big area is skipped by all of them;
   - if an area is too big for one lens to read, split it and say which part each lens gets;
   - areas you will not cover at all go under "Not covered", with the reason.

## Template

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

## Coverage plan
- <area> (about N files): <lenses that must read it>
- Not covered: <area: reason>
```

**Done when:** every part is filled or says "none found", every flow step has a file and line you actually opened, and every area is either assigned to lenses or listed under "Not covered".
**Do not:** judge or recommend here. That is for the lenses.
