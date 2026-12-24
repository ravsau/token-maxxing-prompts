# 22. Usage autopsy: what ate your limit

Find the sessions that burned most of your plan and the habit behind each one,
from the logs already on your machine.

**Copy-paste:**

```
Read my local agent session logs (for Claude Code, ~/.claude/projects/*.jsonl)
and find what used up my plan this week.

1. For every assistant message, take the recorded token counts: input, output,
   cache writes and cache reads. Deduplicate by message ID and request ID.
2. Group by session and rank the 20 most expensive sessions. For each one, say
   which bucket dominated and why, using the log as evidence:
   - a large session left idle past the cache lifetime, then resumed, so the
     whole context was written to the cache again
   - many tools or MCP servers loaded into every turn
   - subagents re-reading the same files
   - long tool outputs pasted back into context
   - effort or model choice too high for the task
3. Give the share of total tokens each cause explains, with the denominator.
4. Propose the three changes with the biggest measured saving, and a way to
   check each one next week on the same report.

Save the script so I can rerun it weekly. Report only what the logs show; mark
anything the logs cannot answer.
```

**Notes**

- This needs old logs. Set your agents to keep at least 6 months of history (in Claude
  Code, `cleanupPeriodDays` in `settings.json`). Tip from
  [Theo](https://x.com/theo/status/2136193754206015597).

**Origin**

- Johanna Larsson, [How to hit your Claude weekly limit](https://jola.dev/posts/how-to-run-out-of-usage):
  a parody that names the real drains, including that resuming a large session
  does not reuse the live cache.
- Limit: the cause list is from that post and our own logs, not from a study.
