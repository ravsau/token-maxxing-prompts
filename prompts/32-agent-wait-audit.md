# 32. Find what your agents wait on

> Inspired by: [@theo on X](https://x.com/theo/status/2136193757372686745), from a [thread of prompts](https://x.com/theo/status/2136193752117252340) with about 2,900 bookmarks. Counts from Dec 24, 2026.

Find where your agents lose time, such as slow commands, polling, or a computer that
went to sleep. Then fix the few causes that can be fixed.

**Copy-paste:**

```
Read my agent logs for this project from the last 14 days and find what my
agents spent time waiting on. Count overlapping calls once.

1. Split the waiting into: computer asleep, polling, slow commands, and work
   that really takes that long. Check the system sleep log.
2. Show hours for each, and read the actual slowest commands before you
   blame anything.
3. Fix up to 3 causes, each on its own branch. Time each one 3 times before
   and after on the same input. Drop any fix that doesn't help.

Don't push or merge. Show me the diffs, the measured times, and the big waits
you left alone and why.
```

**Notes**

- [Prompt 22](22-usage-autopsy.md) finds what used your tokens. This one finds what
  used your time.
- This needs old logs. Set your agents to keep at least 6 months of history (in Claude
  Code, `cleanupPeriodDays` in `settings.json`). Tip from
  [Theo](https://x.com/theo/status/2136193754206015597).
- Parallel calls can be logged as if each one waited for the slowest. Without the
  overlap rule, the totals come out too high.

## Before and after

One run on a video production repo, Dec 24, 2026, with a close earlier version of this
wording.

| | Before | After |
|---|---:|---:|
| Draw the captions for a video (3 runs each) | 29 s | 3.1 s |
| Whole caption script, 172 s video (3 runs each) | 38.5 s | 13.5 s |
| Get a 9-minute piece of source video (3 runs before, 4 after) | about 292 s | 16-27 s |

- **Total effect is small:** agents had waited 48.6 hours in 14 days, and these steps
  were only 1.7 of them. The estimated saving is about 0.8 hours every two weeks.
- **What no code change would fix:** the computer was asleep for at least 8.5 of those
  hours.

**Origin**

- [Theo on X](https://x.com/theo/status/2136193757372686745), Dec 24, 2026. His prompt
  looks through your agent history for slow tool calls, asks what can be 10x faster, and
  opens PRs ranked by size of win and risk.
- The sleep check, the overlap rule, the repeated timings and the "don't push" rule are ours.
- Limit: one run on one repo.
