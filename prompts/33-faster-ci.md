# 33. Make your CI faster and cheaper

> Inspired by: [@theo on X](https://x.com/theo/status/2136193768747589704), from a [thread of prompts](https://x.com/theo/status/2136193752117252340) with about 2,900 bookmarks. Counts from Dec 24, 2026.

Find the slowest steps in your CI, fix the cause, and prove that the checks still
catch problems.

**Copy-paste:**

```
Our CI is slow. Make it at least 2x faster, and aim for 4x.

1. Measure first. For the last 30 runs, show the median time of each step and the
   billed minutes. GitHub rounds each job up to a whole minute, so splitting work
   into more jobs can cost more.
2. Start with the slowest step. Read its code and explain why it is slow before
   you change it. Then look at caching, repeated work, and tests that could run in
   parallel.
3. Do not remove or weaken any check. After each change, break something on
   purpose and show that CI still fails.
4. Put the wins in PRs. At the top of each one write: time before and after,
   estimated minutes saved in 30 days, and merge risk (high, medium or low).

Rank the PRs by size of win and risk. Don't merge. Ask me before you add a paid
service.
```

## Before and after

One run on a website repo, Dec 24, 2026. Its CI opens 253 pages in a browser before
each deploy. Google's Gemini Neon got the prompt with the step timings and the code. Claude tested
the fix and closed one gap in it. All times are from GitHub's own 2-core machines.

| | Before | After |
|---|---:|---:|
| Whole deploy | 430 s (median of 34) | 283 s (first run) |
| Billed minutes per deploy | 8 | 5 |
| Browser test, 253 pages | 210 s (median of 34) | 62 s (first run) |
| Pages broken on purpose that were caught | not tested | 5 of 5 |

- **Cause:** the test blocked outside requests in a way that also turned off the
  browser cache, so each page downloaded the same shared files again. The fix keeps the
  cache and reuses browser tabs.
- **Below the 2x goal:** the deploy is about 1.5x faster. The site build, about 100 s,
  is now the slowest step.
- **What did not clearly help:** running unit test files in parallel saved 6-9 s in a
  side-by-side test, but the first real deploy took 45 s for that step, against a median
  of 35 s before.
- **Side effect we had to fix:** Chrome sometimes hung on shutdown after the change.
  Run the whole suite, not only a sample.

**Notes**

- To lower the bill more than the time, use the
  [gha-cost](https://github.com/ravsau/gha-cost) skill.

**Origin**

- [Theo on X](https://x.com/theo/status/2136193768747589704), Dec 24, 2026. The 2x and
  4x targets, the PR format and the ranking are his. He also suggests a look at faster
  paid runners.
- Measuring first, breaking something on purpose, and the "don't merge" rule are ours.
- Limit: one run on one repo.
