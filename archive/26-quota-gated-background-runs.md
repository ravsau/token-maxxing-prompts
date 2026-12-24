# 26. Run a job only when quota is spare

Let a bounded job use capacity that would expire anyway, without touching the
quota you need for your own work.

**Copy-paste:**

```
Build a small scheduler for one background job (start with: find and fix tests
that pass when they should fail).

1. Every 10 minutes (cron, or launchd on macOS), read my remaining quota for
   the 5-hour window and the week.
2. Start the job only when the 5-hour window is under 80% used and weekly use
   is behind the pace of the week (used% below elapsed% of the week, with a
   margin early in the week).
3. The job works on its own branch or worktree, makes one small change with a
   test, opens a PR, and stops. One open PR at a time.
4. Log each run: quota before and after, what changed, the PR link.

Keep the job definition in its own file so I can swap in a different job later.
```

**Origin**

- Imbue, [Use your unused Claude tokens for good](https://imbue.com/blog/unused-claude-tokens-for-good):
  an engineer ran a "fix bad tests" skill on spare quota with their open-source
  `mngr` tool and got 9 merged PRs in a day. They are also building skills that
  donate expiring capacity to genetics research.
- Limit: one team's result on one codebase.
