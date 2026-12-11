# 05 Lens: Structure and maintainability

**Question:** Can engineers change, test and debug this system safely?
**Output:** findings with ids `ST-n`, in the format of `references/finding-format.md`.

Only report structure problems that make change or testing harder in a way you can show. Do not report style preferences.

## Method

1. From the map, list the components and what each is responsible for.
2. Open the largest and most-imported modules first.
3. Check where business rules live, and what each module needs to import to run.

## What to look for

- **Unclear responsibility:** one module doing unrelated jobs ("god" module), or one job spread over many modules (a change touches many files).
- **Tight coupling:** modules reaching into each other's internals; shared mutable globals; circular imports.
- **Business logic tangled with infrastructure:** rules inside HTTP handlers, SQL strings or framework callbacks, so they cannot be tested alone.
- **Leaky or shallow interfaces:** callers must know the internal order of operations; wrappers that only forward calls.
- **Duplicated logic:** the same rule in several places that can drift apart.
- **Hard to test:** needs a live database or network to run a unit; no seams for fakes.
- **Config sprawl:** the same setting read in many places, magic values in code.
- **Unnecessary abstraction:** layers that add indirection but no value.

## Finding hints

- Evidence can show size or fan-in ("2,400 lines, imported by 31 modules") but only count what you counted.
- Fix: the smallest refactor that fixes it (extract a function, add an interface at one seam, move a rule). No big rewrites.
- Trade-offs: say what the refactor costs and what could regress.

**Done when:** the largest and most central modules were read, and every citation was re-checked against the code.
**Do not:** flag code just because you would write it differently.
