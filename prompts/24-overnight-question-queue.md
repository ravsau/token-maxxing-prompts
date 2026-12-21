# 24. Overnight question queue

Collect the questions you never had time to dig into, and have them answered
while you sleep, with a way to argue with each answer in the morning.

**Copy-paste:**

```
Set up an overnight research queue for me.

1. Build the queue: read my recent agent sessions and notes and list questions
   I asked that never got a full answer, plus any I add to QUEUE.md. Keep the
   10 with the most value, one line each with why it matters.
2. Write a runner that, after my usage resets at night, runs each question as
   its own headless session (for Claude Code, `claude -p`) and saves a markdown
   report plus the session ID so I can resume that exact conversation.
3. Guard my morning: do not start if the current 5-hour window is above 20%,
   stop at 60%, and skip the night if weekly usage is above 80%. Recheck
   between jobs.
4. Coding questions run only in a throwaway git worktree on an overnight/*
   branch, never in my working tree.
5. In the morning, write one digest page: what ran, how long, the resume
   command for each, and every report inline.
```

**Origin**

- Rohan Prichard, [I was maxing my Claude 5-hour limit daily and still wasting weekly quota](https://dev.to/rohanprichard/i-was-maxing-my-claude-5-hour-limit-daily-and-still-wasting-weekly-quota-every-night-so-i-built-a-5bmi):
  [claude-overnight](https://github.com/rohanprichard/claude-overnight) runs a
  `/queue` at night with the thresholds above.
- Limit: it reads usage from an undocumented endpoint whose response shape has
  already changed once.
