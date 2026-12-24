# 35. Cut what costs money or makes users wait

> Inspired by: [@theo on X](https://x.com/theo/status/2136193763924226372), from a [thread of prompts](https://x.com/theo/status/2136193752117252340) with about 2,900 bookmarks. Counts from Dec 24, 2026.

Search a live app for waste, let a second agent attack each idea, and fix only the
ones that survive.

**Copy-paste:**

```
Go through this codebase for everything that costs us money or makes users wait:
repeated database trips, queries that fetch more than they use, missing caches,
huge payloads, noisy logs, and jobs that run when nobody needs them.

1. Read the provider bills and usage where you have access. Tell me right away
   what you cannot see.
2. List each idea with its evidence and its size in money or time.
3. Before any work starts, have a separate agent try to prove each idea wrong.
   Build only the ones that survive.
4. Make one small PR per win, with numbers from before and after.

Don't merge anything. Mark the PRs that touch billing, login, migrations or
deleting data. When you run out of ideas, ask a fresh agent what was missed.
Stop when two rounds in a row find nothing worth shipping.
```

## Before and after

Not measured yet. Compare the monthly bill, page load time, and database
queries per page.

**Notes**

- If you already know what is slow, use [prompt 9](09-benchmark-optimization-loop.md).
- For the CI bill, use [prompt 33](33-faster-ci.md).

**Origin**

- [Theo on X](https://x.com/theo/status/2136193763924226372), Dec 24, 2026. His version
  lets the agent merge easy wins. Ours never merges, because in many repos a merge
  deploys to production.
- Limit: not yet run and measured by this repo. Open a PR with your result.
