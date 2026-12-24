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
each deploy.

| | Before | After |
|---|---:|---:|
| Browser test, 253 pages (2 runs each, on a Mac) | 75-81 s | 25-27 s |
| Broken pages caught, of 4 broken on purpose | not tested | 4 |

- **Cause:** the test blocked outside requests in a way that also turned off the
  browser cache, so each page downloaded the same shared files again.
- **Side effect we had to fix:** Chrome sometimes hung on shutdown after the change.
  Run the whole suite, not only a sample.
- Timings on GitHub's own machines will be added here.

**Notes**

- To lower the bill more than the time, use the
  [gha-cost](https://github.com/ravsau/gha-cost) skill.

**Origin**

- [Theo on X](https://x.com/theo/status/2136193768747589704), Dec 24, 2026. The 2x and
  4x targets, the PR format and the ranking are his. He also suggests a look at faster
  paid runners.
- Measuring first, breaking something on purpose, and the "don't merge" rule are ours.
- Limit: one run on one repo.
