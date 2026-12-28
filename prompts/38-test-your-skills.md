# 38. Test whether your skills help

Replay bugs you have already fixed, with and without each skill you installed, and find
out which skills to keep.

**Copy-paste:**

```
Find out if the skills and instruction files I use make my coding agent better on this
repo.

1. Pick 10 to 15 bug fixes from recently merged PRs that came with tests. For each
   one, start from the commit before the fix, in its own worktree. Remove the later
   git history and keep the fix and its tests hidden from the agent.
2. Check each task first: the hidden tests must fail before the real fix and pass
   after it. Drop the tasks where they don't.
3. Run each task with no skills, then with one skill at a time. Keep the model,
   effort and prompt the same. Run each setup 3 times.
4. Score each attempt on three things: the hidden and existing tests pass, the lint
   and build pass, and a fresh reviewer who does not know the setup would merge it.
   Record the tokens too.
5. Count a difference only if it is larger than the spread between repeated runs.

Before the full run, do one task, estimate the total usage and ask me to continue.

Give me a table of setup, solved, merge-ready and tokens, and a verdict for each skill:
keep, remove or not proven. Save the tasks and the script so I can rerun them. Don't
change my setup until I say yes.
```

**Notes**

- This uses a lot of tokens. 10 tasks, 3 setups and 3 runs are 90 agent runs. Start with
  the two skills that load most often.
- [Prompt 15](15-agent-eval-harness.md) finds the cheapest model for each type of task.
  This one tells you which skills to delete.

**Origin**

- [Soheil Feizi on X](https://x.com/FeiziSoheil/status/2133615160140992996), Dec 17, 2026.
  The RELAI team tested 6 popular skills on 15 real bugs from merged PRs. In 18 of 24
  combinations of skill and agent, the agent produced fewer merge-ready fixes than with
  no skills.
- Their open source tool, [agent-eval-loop](https://github.com/relai-ai/agent-eval-loop),
  builds this kind of test from your own PRs. The method is in the
  [paper](https://arxiv.org/abs/2612.02506).
- Limit: 15 bugs is a small set, and the team makes the tool it recommends. The paper also
  reports that merge-ready results change a lot between runs of the same agent. This
  wording has not been run by this repo.
