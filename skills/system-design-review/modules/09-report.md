# 09 Report

**Question:** What should the reader take away, per lens, and what do they do first?
**Inputs:** the scope notes, the system map, and the findings from every lens that ran.
**Default output:** print the report in the chat. **Only if the user asked for an HTML report** (or another file), build that too (step 4).

## Steps

1. **Re-check every finding.** Re-open the cited file and confirm the lines show what the finding says. Fix or drop any that do not. Confirm no secret values appear anywhere.
2. **Link duplicates.** If two lenses found the same root cause, keep both and add `Related:` to each. Do not delete either.
3. **Print the report** in this order:

```markdown
# System design review: <system name>
**Scope:** <what was reviewed>   **Not inspected:** <what was not>   **Design doc:** <given / none>

## Worst issue per lens
| Lens | Worst issue | Id | Priority |
| --- | --- | --- | --- |
<one row per lens that ran; "no findings" if none>
Skipped: <lens: reason>, ...
There is no overall score. The lenses measure different things.

## System in brief
<2 to 3 sentences from the system map>

## Findings
### <Lens name>
<findings in the format of references/finding-format.md, highest priority first>
### <next lens>
...

## Existing strengths
<good design you saw, each with a file reference; omit this section if you saw none>

## Action plan
- P0: <id: one-line action> ...
- P1: ...
- P2: ...
- P3: ...
Note any dependencies ("DC-1 before FR-2").

## Not verified
<what the lenses could not establish; docs found but not used>
```

4. **HTML or another format, only if asked.** Build it from exactly the same content using your own capabilities or skills for creating HTML or documents. Keep the same order, one section per lens, and the same wording and priorities: formatting must not change the findings. Save it where the user said, else as `system_design_review.html` in the current directory, and tell the user the exact path. If you cannot create files, say so and print the Markdown instead.
5. **Finish.** If you only printed, offer once to turn it into an HTML report.

## Rules for this step

- Do not invent a combined rating or ranking across lenses. The action plan is only the findings sorted by the shared P0 to P3 rubric.
- Do not add findings that no lens reported. If you spot something new, run it through the right lens module first.
- Do not claim the system is production-ready because the main path works.
- Count findings by priority only from what you actually have.

**Done when:** the report is printed (and the file written, if asked) with its exact path stated.
