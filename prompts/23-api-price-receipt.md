# 23. Price your month at API rates

Find out what your flat plan would have cost on the metered API, and what you
got for it.

**Copy-paste:**

```
Price my agent usage for the last 30 days at the provider's published API
rates, from my local session logs (for Claude Code, ~/.claude/projects/*.jsonl).

1. Count input, output, cache-write and cache-read tokens per model,
   deduplicated by message ID and request ID. Read the current per-million
   prices from the provider's pricing page and cite it.
2. Report the API-equivalent cost by day, by model, by project folder, and by
   token type. Show what share was cache reads and what share subagents.
3. Next to each project, list what shipped in the same period from git:
   merged PRs, commits, released files. Mark projects that used a lot and
   shipped nothing.
4. End with one table: plan price, API-equivalent cost, ratio, and the three
   projects with the best and worst cost per shipped artifact.

Save the script and the table. State the date range and the price source.
```

**Origin**

- AI, Actually on Level Up Coding, [My $200 Claude Max plan ran $8,400 of API-priced work in 23 days](https://levelup.gitconnected.com/my-200-claude-max-plan-ran-8-400-of-api-priced-work-in-23-days-76d9cd88697e):
  48,169 calls across 940 sessions came to about $8,424, and 70% of that was
  cache reads.
- Limit: one person's server and month. The shipped-artifact join is our addition.
