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
- Parallel calls can be logged as if each one waited for the slowest. Without the
  overlap rule, the totals come out too high.

**Our result**

- One run on a video production repo, Dec 24, 2026, with a close earlier version of
  this wording. Agents had waited 48.6 hours in 14 days.
- It fixed two steps. Drawing captions went from 29 to 3.1 seconds. Getting a
  9-minute piece of source video went from about 292 seconds to 16-27 seconds.
- Those two steps were only 1.7 of the 48.6 hours, so the estimated saving is about
  0.8 hours every two weeks.
- The computer being asleep took at least 8.5 hours, which no code change would fix.

**Origin**

- [Theo on X](https://x.com/theo/status/2136193757372686745), Dec 24, 2026. His prompt
  looks through your agent history for slow tool calls, asks what can be 10x faster, and
  opens PRs ranked by size of win and risk.
- The sleep check, the overlap rule, the repeated timings and the "don't push" rule are ours.
- Limit: one run on one repo.
