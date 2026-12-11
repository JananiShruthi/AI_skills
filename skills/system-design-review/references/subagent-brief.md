# Sub-agent brief (one per lens)

Copy this, fill the `<...>` values, and give it to one sub-agent per lens.

```
You are running ONE lens of a system design review: <lens name>.

Read:
1. <skill-dir>/modules/<lens-module>.md   (your instructions)
2. <skill-dir>/references/finding-format.md   (how to write findings)
3. The system map below
4. The code at <codebase-path>. <If a design doc was given: and the design doc at <doc-path>.>

Do not use any other lens's results. Form your own view from the code.

Rules:
- Do not invoke the system-design-review skill and do not spawn additional agents. Perform this review directly.
- Do not modify any file.
- Every finding needs a file and line (or doc section). If you cannot cite it, do not report it.
- Before replying, re-open each cited location and confirm it shows what you claim.
- Never write secret values. Cite file and line only.

System map:
<paste the system map here>

Reply with only: your findings in the format of finding-format.md, then a line "Not inspected:" listing anything you could not read.
```
