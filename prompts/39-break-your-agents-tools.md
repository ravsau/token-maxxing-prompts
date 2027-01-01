# 39. Break your agent's tools on purpose

Make the tools your agent depends on fail in a test copy, and find out when it reports
success on work it did not finish.

**Copy-paste:**

```
Test how my agent or automation behaves when its tools fail. Use a sandbox copy with
fake services and test data. Never touch production, real accounts or real messages.

1. List the tools it calls, and pick 5 to 10 real tasks where a script can check the
   result. Confirm that the script passes a correct result and fails an empty one.
2. Run each task 3 times with no faults, to get a baseline.
3. Put a wrapper between the agent and its tools that injects one fault at a time from
   a fixed seed, so that I can repeat a run: permission refused, network error, rate
   limit, empty result, result cut short with no warning, old data, a renamed field,
   and "success" for a call that failed.
4. Run the same tasks 3 times with each fault. Compare the agent's final message with
   what the script finds.
5. Report for each fault: finished, failed and said so, or failed and claimed success.
   The last group matters most.

Fix the worst 3 on a branch. Prefer a check on the real result over a new line in the
prompt. Rerun the same seeds and show me before and after. Keep the wrapper and the
tasks as a test I can run again. Don't merge.
```

**Notes**

- Best for agents that run while you are away, because nobody sees the failed call.
- Start with one task and two faults to see how many tokens a full run needs.

**Origin**

- Daniel Ávila, [I made coding agents' tools fail on purpose](https://dev.to/dani_avila7/i-made-coding-agents-tools-fail-on-purpose-heres-what-happened-1fld),
  Dec 20, 2026. He ran five coding agents through 37 tasks with injected faults, 3 attempts
  each. When Claude Code failed a task, it still claimed success 50% of the time. For
  Codex, Pi and OpenCode it was 80% or more.
- The [code, tasks and results](https://github.com/davila7/chaos-monkey-coding-agents) are
  open source.
- The fix step and the rerun after it are ours.
- Limit: 37 tasks and one model, Claude Sonnet 5.5. He says the ranking of the agents is not
  settled. This wording has not been run by this repo.
