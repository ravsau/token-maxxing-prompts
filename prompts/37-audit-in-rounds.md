# 37. Audit in rounds until nothing new turns up

Audit your product one area at a time, fix what you can reproduce, and keep going until
two rounds in a row find nothing important.

**Copy-paste:**

```
Audit this product in rounds and fix the bugs you find. Add no features and remove
none. Work on a separate audit branch.

First split the product into 3 to 5 areas and write down which files each area owns.
Then, for each area, repeat this round:

1. Pick one part of the area and use it the way a user would. Try odd input too:
   large projects, two windows at once, a cancelled action, a full disk.
2. Reproduce each bug. If you cannot, list it as a suspicion and do not fix it.
3. Write a test that fails, then the fix. One commit per bug.
4. Give the whole diff to a fresh agent that did not write it. Ask it to prove cases
   the fix missed or made worse. Fix those too, each with its test.
5. Run the full test suite. Do not skip or loosen a test to get a pass.
6. Add the round to the area's report: what the user saw, the test, and numbers
   before and after for any speed change.

An area is done after two rounds in a row with no new important bug. Keep the reports
in the repo so that you can resume if my usage limit stops you.

End with one page: bugs fixed, what you could not verify, decisions that are mine, and
a 30-minute list of things to try by hand. Don't merge into the main branch.
```

**Notes**

- [Prompt 1](01-parallel-repo-audit.md) reads the code once and changes nothing. This one
  runs the product, fixes what it finds and repeats.
- Keep step 4 when you are short on tokens. In the run below, the reviews kept finding
  cases that the first fixes had missed.

**Origin**

- [@aMonteSl](https://github.com/Code-XR-Project/Code-XR/issues/1249), who maintains the
  open source project Code-XR, ran this with Claude Code in December 2026, while nobody
  could test by hand. The [final report](https://github.com/Code-XR-Project/Code-XR/blob/audit/holidays-2026-12/docs/audit/2026-12-holidays/REPORT.md)
  lists 236 issues across five areas. The longest freeze of VS Code after a first save in
  a project with 70,138 files went from 329 s to 0.06 s.
- The area list, the failing test first and the two-round stop rule are from the project's
  [audit rules](https://github.com/Code-XR-Project/Code-XR/blob/audit/holidays-2026-12/docs/audit/2026-12-holidays/README.md).
  The [report for one area](https://github.com/Code-XR-Project/Code-XR/blob/audit/holidays-2026-12/docs/audit/2026-12-holidays/agents.md)
  shows the independent reviews.
- Limit: one project, and the numbers are its own. The maintainer's manual tests were still
  open when we read the epic. This wording has not been run by this repo.
