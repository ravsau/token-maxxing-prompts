# 36. Turn your past bugs into CI checks

> Inspired by: [@bcherny on X](https://x.com/bcherny/status/2136639215517786301) (Boris Cherny, who built Claude Code at Anthropic). The post had 342 likes when read on Dec 26, 2026.

Read every bug you have already shipped, add the checks that would have stopped them,
and prove each catch by running the check against the code from before the fix.

**Copy-paste:**

```
Look at every past bug and regression, and implement the CI checks that would have
prevented them. Prefer simple checks like using types and lint rules where possible.
Make sure your fixes are robust and won't quickly regress as the codebase evolves.
Hill climb until you find the guardrails that would have prevented 90% of past
breakages.

1. List the bugs first. Read every commit, not only the ones that say "fix". Write
   one row per bug that reached users, and keep the ones no check can catch.
2. Hold back the 10 most recent bugs. Do not read their fixes until the end.
3. Write checks for a class of bug, never for one old bug. No file names or strings
   taken from a single fix.
4. Prove each catch. Check out the commit before the fix, run the new check, and
   show the failing line. A catch with no replay does not count.
5. Old violations go in a baseline file so that only new ones fail the build.
6. At the end, run the checks against the 10 bugs you held back and report that
   number next to the main one.

Tell me the real percentage, even if it is far below 90. Don't push or merge.
```

## Before and after

One run on a games website repo with 297 commits, Dec 26, 2026. Claude Opus ran the
prompt. A second agent then recounted the result and replayed a sample of the catches.

| | Before | After |
|---|---:|---:|
| Past bugs that CI would have caught | 10 of 137 (7%) | 54 of 127 (43%), strict recount |
| The first agent's own count | | 67 of 137 (49%) |
| Bugs fixed after the checks were written | | 0 of 4 caught |
| Live bugs the new checks found that day | 0 | 7 |
| Time added to each deploy | | 10 to 19 s on a laptop |

- **It did not reach 90%.** About 20 of the misses need a real browser. The others are
  game tuning, wrong facts in the content and settings that live outside the repo.
- **The first count was generous.** The recount removed 13 rows: 5 bugs that never
  reached users, 3 that were parts of a bug already counted, 2 that the new checks
  found themselves, and 3 checks that only tested one old bug.
- **0 of 4 is the honest test.** Those 4 bugs were fixed after the checks were written,
  so the checks could not be fitted to them. Four is a small sample.
- **The checks found real problems on day one:** a page that served the 404 page, a
  game that redrew in an endless loop, and a page list with a dead link.
- **The replays held up.** Other agents re-ran 33 of the catches. The right failure
  showed in all 33, and one was only a partial catch.
- **The baseline had a hole.** A page with one old problem could get a new one and
  still pass. The second agent found it by adding a problem on purpose.

**Notes**

- Steps 2 and 6 are there because of the 0 of 4 result. Without a held-back set the
  score only shows that the agent can write rules for bugs it has already read.
- 569 old lint violations went into the baseline. Fix them over time or the baseline
  becomes a list everybody ignores.

**Origin**

- [Boris Cherny on X](https://x.com/bcherny/status/2136639215517786301), read on Dec 26, 2026.
  The first paragraph of the prompt is his, word for word, with "ci" capitalised.
- The numbered steps are ours: the full bug list, the held-back set, the replay proof,
  the rule against single-bug checks and the baseline.
- Limit: one run on one repo.
