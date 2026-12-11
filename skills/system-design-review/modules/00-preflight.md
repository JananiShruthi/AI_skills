# 00 Preflight

**Question:** Can the review start, and what exactly will it cover?
**Do not** analyze anything yet. **Do not** modify the codebase. Write no files.

## Steps

1. **Codebase.** Use the path the user gave, else the current working directory. List its top level and count source files by extension, ignoring `.git`, `node_modules`, `vendor`, `dist`, `build`, `target`, `__pycache__`, `.venv`.
2. **Design document (optional).** Only if the user gave one: read all of it. For PDF or DOCX, extract the text with any tool you have. If you cannot read it fully, stop and say so. Do not review from a partial read.
3. **Scope.** If there are more than about 300 source files, do not try to read everything. Review the critical paths: entry points, anything that writes data, background workers, anything handling auth or money. Note what you chose and what you left out.
4. **Choose lenses.** Use the Run/Skip columns in `SKILL.md`. Note each skipped lens and the reason.

## Stop and tell the user (do not continue) if

- The codebase path does not exist, is empty, or clearly is not the project the user meant.
- A design document was given but cannot be read.

Ask one short question if something is ambiguous. If you cannot ask (unattended run), take the default and state it as an assumption in the final output.

If you noticed docs in the repo (`README`, `docs/`, `adr/`, `ARCHITECTURE.md`) that the user did not give you:
- You may cite them as evidence of what they say. A README that tells operators to use port 8000 while the Dockerfile uses 4010 is a real finding.
- Do not treat them as the design document, and do not run the Conformance lens against them.
- List them at the end as "found, not used as a design document", and suggest running Conformance against the right one as a next pass.

**Done when:** you know the codebase path, whether a design doc exists, the scope, and which lenses run.
