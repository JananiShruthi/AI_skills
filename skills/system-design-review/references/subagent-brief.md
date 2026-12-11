# Sub-agent brief (one per lens)

Copy this, fill the `<...>` values, and give it to one sub-agent per lens.

```
You are running ONE lens of a system design review: <lens name>.

Read:
1. <skill-dir>/modules/<lens-module>.md   (your instructions)
2. <skill-dir>/references/finding-format.md   (how to write findings)
3. The system map and coverage plan below
4. The code at <codebase-path>. <If a design doc was given: and the design doc at <doc-path>.>

Read first the areas the coverage plan assigns to your lens: <areas for this lens>.
Do not use any other lens's results. Form your own view from the code.

Rules:
- Do not invoke the system-design-review skill and do not spawn additional agents. Perform this review directly.
- Do not modify any file.
- Every finding needs a file and line (or doc section). If you cannot cite it, do not report it.
- Get line numbers from one file at a time (`grep -n` or `sed -n` on a single file). Never cite line numbers from output that joined several files together (for example `cat -n a b c`): the numbers keep counting across files and point past the end of the real file.
- Before replying, re-open each cited location and confirm it shows what you claim. Read config and settings files through the masking filter in `modules/06-security.md` ("Handling secrets"), never with `cat` or an unmasked `grep`.
- Never read secret values. Do not open `.env`, key or credential files, and do not open or quote lines that hold credentials. To report a hardcoded secret, search with output that keeps only the location (for example `grep -rnE '<pattern>' <path> | cut -d: -f1,2`) and cite `file:line`. To re-check it, repeat that search instead of re-opening the line. Never write a suspected secret into a command or search pattern, even a public default.
- Other repo docs (README, docs/) may be cited as evidence of what they say. They are not the design document.

System map and coverage plan (pasted here, or a file path you can read: <path>):
<paste the system map and coverage plan here>

Reply with only: your findings in the format of finding-format.md, then a line "Not inspected:" listing every area, folder or file you did not read, with its path.
```
