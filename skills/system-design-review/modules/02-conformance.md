# 02 Lens: Conformance (design document vs code)

**Question:** Does the code do what the design document says, and is the document itself sound?
**Run only if** a design document was given. Otherwise skip and list it as skipped in the report.
**Output:** findings with ids `CF-n`, in the format of `references/finding-format.md`.

## Steps

1. **Extract the claims.** Read the whole document. List each concrete claim with its section: components, flows, who owns which data, state transitions, failure handling, limits and config, API request/response shapes.
2. **Check each claim against the code.** Find the implementing code. Classify the claim:
   - Matches: no finding.
   - **Differs:** the code does something else.
   - **Missing in code:** the document describes it, no code does it.
   - **Missing in document:** the code has important behavior the document never mentions.
3. **Report each non-match as one finding.** The Where line must cite both sides: the doc section and the code location. For "missing in code", add a Searched line.
4. **Review the design itself.** Where the document is silent or wrong about something that matters (a failure case, a race, a limit), report it as a finding too. Do not assume the document is right.

## What to look for

- A state or status in the doc that the code never sets, or the reverse.
- A failure-handling promise (retry, rollback, recovery) with no code behind it.
- Different data ownership than the doc says.
- API fields, status codes or error codes that differ from the documented contract.
- Documented limits or config keys that do not exist or have other defaults.
- Implementation shortcuts that break a documented guarantee.

## Finding hints

- What happens: state the doc expectation and the actual behavior in two sentences.
- Impact: say whether it is functional (wrong result) or operational (breaks under failure).
- Fix: say whether to fix the code or fix the document, and why.

**Done when:** every major section of the document was checked, and every citation was re-checked against the code.
**Do not:** copy the doc's claims into findings without checking the code.
