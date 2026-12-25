# Turn the settings up

The prompt decides what gets built. These settings decide how much work the agent puts
into it, and how fast you use up your plan. Checked against the official docs on
Dec 24, 2026 (Claude Code 2.1.358, Codex CLI 0.177.4). Names change often, so follow the
links if a command fails.

Start at the top and stop when the work is good enough. Steps 1 to 4 use more tokens per
job. Step 5 makes each job cheaper, so you can run more of them.

## 1. Raise the effort

Higher effort means the model thinks longer before and between steps.

| | Claude Code | Codex |
|---|---|---|
| Levels | `low`, `medium`, `high`, `xhigh`, `max` | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` |
| Turn it up | `/effort xhigh`, or `/effort max` for this session only | `/model`, pick a model, then **More reasoning…** |
| One prompt only | Put `ultrathink` in the prompt | Raise it in `/model`, then lower it after |
| Check it | `/effort status` | `/status` |
| Go back to the default | `/effort auto` | `/model`, pick a lower level |

The newest Claude models start at `medium`, so most people have room to go up. Not every
model has every level.

Docs: [Claude Code](https://code.claude.com/docs/en/model-config) · [Codex](https://learn.chatgpt.com/docs/models)

## 2. Let it split the work

**Claude Code: ultracode.** Claude plans a workflow for each large task and runs many
agents on it.

- One task: put the word `ultracode` in your prompt.
- Whole session: `/effort ultracode`. Turn it off with `/effort ultracode off`.
- More agents per run: `/config workflowSizeGuideline=large` (under 50 agents). The default
  is `medium` (under 10), or `small` (under 5) on Pro.
- Watch the agents: `/workflows`.
- On Pro, first turn on dynamic workflows in `/config`.

**Codex: Ultra.** Pick **Ultra** under `/model` → **More reasoning…**. Codex then uses
subagents for separate parts of the task. GPT-6 Luna doesn't have it.

Docs: [Claude Code workflows](https://code.claude.com/docs/en/workflows) · [Codex models](https://learn.chatgpt.com/docs/models)

## 3. Ask for more subagents

This works in both tools without changing a setting. Add it to the end of any prompt in
this repo:

```
Use at least 10 subagents in parallel. Give each one a separate folder, question or
hypothesis, so no two do the same work. Then have a fresh subagent try to disprove each
finding before you report it.
```

Change the 10 to the number of separate pieces you have. Twenty agents on five pieces of
work mostly repeat each other.

| | Claude Code | Codex |
|---|---|---|
| How many at once | 64 by default (32 on machines with 4 GB of memory or less) | Codex picks the default |
| Raise the limit | `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS=100 claude` | In `~/.codex/config.toml`, under `[agents]`: `max_concurrent_threads_per_session = 8` |
| See them | `/tasks` | `/subagents` |

Docs: [Claude Code](https://code.claude.com/docs/en/sub-agents) · [Codex](https://learn.chatgpt.com/docs/agent-configuration/subagents)

## 4. Use a larger model

- **Claude Code:** `/model opus`, or `/model fable` for the most capable one. Fable bills
  extra on some plans, so check yours first.
- **Codex:** `/model`, then `gpt-6.3-astra` if your account has it.

## 5. Large model in charge, small models doing the work

This is the orchestrator pattern. The large model plans, hands out the work and checks
the results. Smaller, faster models do the searching and the simple edits. Each job costs
less, so you can run more jobs before the reset.

**Claude Code:** set the main model with `/model opus`, then save this as
`.claude/agents/scout.md`:

```markdown
---
name: scout
description: Searches files and reports what it finds. Use for all lookups and first-pass reviews.
model: sonnet
effort: medium
---
Search what you are asked to search. Report each finding with its file and line. Do not edit files.
```

**Codex:** pick a large model with `/model`, then add this to `~/.codex/config.toml`:

```toml
[agents]
default_subagent_model = "gpt-6-luna"
default_subagent_reasoning_effort = "high"
```

Then tell either tool: "You are the orchestrator. Plan the work, give the searching and
simple edits to subagents, and check their results yourself."

OpenAI suggests starting subagents on the same model as the main one when that is GPT-6.3
Astra or GPT-6.2 Sol, so compare the results before you keep the smaller model.

Claude Code also has an advisor, where a second model reviews the main one's work. We left
it out because [it turns off on January 5, 2027](https://code.claude.com/docs/en/advisor)
for Claude subscriptions.

## 6. Keep it running

- **Until a goal is met (both tools):** `/goal all tests pass and the lint is clean`. Stop it with
  `/goal clear`.
- **On a timer (Claude Code):** `/loop 30m <prompt>`.
- **Several jobs at once:** give each its own worktree with `claude -w <name>` or
  `codex --worktree`.

Read the [rules for big and unattended runs](../README.md#rules-for-big-and-unattended-runs) first.

Docs: [Claude Code goals](https://code.claude.com/docs/en/goal) · [Codex long-running work](https://learn.chatgpt.com/docs/long-running-work)

## What can cost extra

These can charge you on top of your plan, or use it up without doing more work.

| Setting | What happens |
|---|---|
| Claude Code `/fast` | Always bills usage credits, even with plan usage left |
| Claude Code `/code-review ultra` | Bills usage credits after 3 free runs on Pro and Max. `/code-review max` uses your plan |
| Codex `/fast` | Uses your plan 2 to 2.5 times as fast, for speed and not for more work |
| Usage credits (Claude) | If they are on, work continues past your limit and is billed. Turn them off in [settings](https://claude.ai/settings/usage) |
| Credits (Codex) | Codex can spend credits you already hold. Turn off automatic reload under Settings → Usage |
| API keys (both) | Bill per token. Sign in with your subscription instead |

One large run can use up your weekly limit before the 5-hour window resets. Check
`/usage` in Claude Code or `/status` in Codex before you start.

Docs: [Claude Code costs](https://code.claude.com/docs/en/costs) · [fast mode](https://code.claude.com/docs/en/fast-mode) · [Codex pricing](https://learn.chatgpt.com/docs/pricing) · [Codex speed](https://learn.chatgpt.com/docs/agent-configuration/speed)
