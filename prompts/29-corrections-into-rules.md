# 29. Never correct it twice

> Inspired by: [@trq212 on X](https://x.com/trq212/status/2061907337154367865) (25,673 bookmarks). Counts from Dec 23, 2026.

Find the corrections you keep giving your agent and turn them into rules it reads at
the start of every session.

**Copy-paste:**

```
Read my last 50 sessions with you (for Claude Code, ~/.claude/projects; for Codex,
~/.codex/sessions). Find each time I corrected you, rejected your work, or repeated
an instruction. Use only messages I typed.

1. Group the corrections that mean the same thing. Count the separate sessions for
   each group and quote one example.
2. Drop anything that came up only once, or that one of my rules already covers.
3. For each group left, write one short rule. Have a fresh subagent check it: would
   this rule have prevented the real mistake?
4. If a rule already exists and you still broke it, say so. That rule needs better
   wording, a better place, or an automatic check.

Show me the rules with their counts before you change CLAUDE.md or AGENTS.md. Leave
private details out of the rules.
```

**Notes**

- Keep the final list short. A long rules file costs tokens in every session.
- [Prompt 6](06-mine-into-skill.md) does the same for work you repeat, and gives you a
  skill instead of rules.

**Origin**

- [Thariq (Anthropic) on X](https://x.com/trq212/status/2061907337154367865), Jun 2,
  2026. **25,673 bookmarks** for the whole article on dynamic workflows. Mining past
  sessions for corrections is one of its examples.
- The counting, the "already broken" step and the approval step are ours. Bookmarks
  were read on Dec 23, 2026.
- Limit: this wording has not been run and measured by this repo. Open a PR with your
  result.
