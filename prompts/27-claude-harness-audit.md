# 27. Audit your agent harness (Claude only)

> Found through: [@dani_avila7 on X](https://x.com/dani_avila7/status/2128567822985146737) (847 bookmarks). Counts from Dec 23, 2026.

Find the workarounds you built for an older Claude model that may only cost you
tokens now.

**Works with Claude only.** It is a Claude Code command, and it audits the parts of
your code that call Claude. If nothing in the project calls Claude, it says so and stops.

**Copy-paste** (Claude Code 2.1.335 or later, from the root of the project):

```
/claude-api harness-audit
```

You get a report with a file and line for each finding, a proposed diff, and a plan
for checking each change. It asks before it edits anything.

It looks at:

- loop limits, timeouts and spend caps
- subagents and review stages
- context handling, such as compaction and resets
- reminders injected into tool results or messages
- code that runs when a session starts

**Notes**

- Use it on a project where you wrote the code around the model: an agent, a bot, or
  a loop built on the Claude API or the Agent SDK.
- If you only have a `CLAUDE.md` and some skills, run `/doctor prompt-audit` instead.
  It checks your instructions for patterns written for older models.
- Treat each removal as a guess until you measure it. [Prompt 15](15-agent-eval-harness.md)
  helps you compare before and after.
- Good time to run it: right after you move to a new Claude model.

**Origin**

- Anthropic, [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md),
  version 2.1.335.
- The full instructions the command follows:
  [harness-audit.md](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/harness-audit.md).
- Found through [Daniel San's post](https://x.com/dani_avila7/status/2128567822985146737).
- Limit: not yet run and measured by this repo. Open a PR with your result.
