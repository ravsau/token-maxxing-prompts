# Token Maxxing: prompts to run before your AI usage resets

You pay a flat monthly fee for Codex, ChatGPT, Claude Code, Claude, Gemini or Cursor.
The tokens don't roll over. When a reset lands, the leftover capacity is gone.

**Start with the meta prompt below, or pick a ready-made prompt.** Paste one into
Claude Code, Codex, or Antigravity (including `/swarm`) so leftover tokens before a
reset leave behind durable work.

If you use Claude Code or Codex, [sign up on Maven with your email](https://maven.com/cloudyeti/o/38f52c?utm_source=github&utm_content=token-maxxing-prompts) to get a free prompt that scores your repo's setup out of 100 in about 5 minutes, plus a 5-page PDF kit for fixing the weak spots.

## The TokenMaxxing meta prompt

```
I have a lot of AI tokens left before my usage resets, and I want to spend them on
high-leverage work instead of wasting them.

Based on what you know about me — my recent work, projects, notes, files, logs and
goals — give me 10-15 substantial tasks that would genuinely benefit from a lot of
tokens and a large context window.

Think along these lines:
  - mine old or unfinished projects for valuable ideas or assets
  - analyse past work or content and find patterns, opportunities, things worth reviving
  - evaluate whether an existing workflow or "factory" actually produces good results,
    before I optimise it
  - audit my recurring systems, agents, automations and processes; find what is broken,
    duplicated, or produces output nobody uses
  - synthesise scattered notes and logs into reusable knowledge, decisions, or
    source-of-truth documents
  - find recurring mistakes, bottlenecks, and things I keep relearning
  - stress-test an important project or plan
  - turn repeated manual work into a system
  - find contradictions or neglected opportunities across everything I am working on
  - take something partly built and do the heavy work needed to get it near finished

Do not give me generic productivity tasks or random brainstorming. Favour work where
you can read a lot, compare a lot, synthesise deeply, and leave me with something
reusable or actionable.

For each idea, say briefly what you would actually do and what output I would get.

Prioritise ideas that turn things I already have into more leverage.
```

If the short one returns shallow ideas, use the
[longer version](prompts/00-token-maxxing-meta-prompt.md).

## How to run it

1. Run the prompt where your history lives: ChatGPT web, Claude web, or a local agent
   in your project folder. In a fresh chat with no context you get generic output.
2. Hand the ideas to a coding agent on your machine (Codex CLI, Claude Code, Cowork)
   and build them before the reset.

## Turn the settings up

The prompt decides what gets built. These settings decide how much work the agent puts into it.

| To do this | Claude Code | Codex |
|---|---|---|
| Think harder | `/effort xhigh` or `/effort max` | `/model` → **More reasoning…** |
| Split big tasks across agents | `/effort ultracode` | Pick **Ultra** in the same menu |
| Run more subagents | Add "use at least 10 subagents in parallel" to the prompt | Same |
| Use a larger model | `/model opus` | `/model` → `gpt-6.3-astra` |
| Run more jobs per reset | Large model plans, Sonnet subagents do the work | Large model plans, Luna subagents do the work |

[The full guide](guides/turn-it-up.md) shows how to set up, check and turn off each one, and which settings bill you extra.

## The rule

Only spend leftover tokens on work that leaves a **durable artifact**: something
committed, documented, decided, or reusable after the reset.

Prefer outcome maxxing over token maxxing. Spending 500k tokens redesigning five
websites is token maxxing. Spending them on a tested method that keeps improving
fifty websites is outcome maxxing.

## Ready-made prompts

The meta prompt often points at a repo. These are the jobs it usually names. Prompts
1-11, 22-24 and 27-36 cite a published method or the person who ran it, with the limit of
that evidence. 12, 15 and 16 came from an AI assistant's answer and are not yet tested
here; a PR with a real source or your results is welcome. Prompts that were too niche
or overlapped with another one are in [archive/](archive/), so some numbers are skipped.

### Most bookmarked on X

Prompts whose source post has more than 1,000 bookmarks, highest first. Each page links
the post and its author. Counts were read on Dec 23, 2026.

| Bookmarks | # | Prompt | Posted by | What you get back |
|---:|---|--------|-----------|-------------------|
| 40,402 | 28 | [Be delusional](prompts/28-be-delusional.md) | [@poteto](https://x.com/poteto/status/2126754224843473374) | A much bigger change than you would have asked for, with proof |
| 25,673* | 29 | [Never correct it twice](prompts/29-corrections-into-rules.md) | [@trq212](https://x.com/trq212/status/2061907337154367865) | Rules made from the corrections you keep giving |
| 22,612 | 11 | [Find the implicit state machines](prompts/11-implicit-state-machines.md) | [@Voxyz_ai](https://x.com/Voxyz_ai/status/2119444845890617507), after [@steveruizok](https://x.com/steveruizok/status/2116552016218710389) | A map of hidden lifecycles + the bugs they allow |
| 7,895 | 6 | [Mine sessions into a reusable skill](prompts/06-mine-into-skill.md) | [@reach_vb](https://x.com/reach_vb/status/2058538305872949490) | The smallest reusable skill/CLI/subagent |
| 7,610 | 31 | [Pre-launch security check](prompts/31-pre-launch-security-check.md) | [@suraj_sharma14](https://x.com/suraj_sharma14/status/2131313038560989213) | Common holes with a file, a line and a fix |
| 7,561 | 30 | [Delete first](prompts/30-delete-first.md) | [@Voxyz_ai](https://x.com/Voxyz_ai/status/2124548469540974596) | A smaller codebase + a list of doubts to decide |
| 2,900* | 32 | [Find what your agents wait on](prompts/32-agent-wait-audit.md) | [@theo](https://x.com/theo/status/2136193757372686745) | Hours lost to slow commands, polling and sleep + timed fixes |
| 1,805 | 4 | [Code archaeology](prompts/04-code-archaeology.md) | [@emanueledpt](https://x.com/emanueledpt/status/2111457244311347691) | A module map + evidence-backed cleanup candidates |

\* For the whole article or thread. This prompt is one of its examples. The count for 32 is
rounded and was read on Dec 24, 2026.

### All the others

| # | Prompt | What you get back |
|---|--------|-------------------|
| 1 | [Parallel read-only repo audit](prompts/01-parallel-repo-audit.md) | A ranked bug/risk report from specialist reviewers |
| 2 | [Fix one bounded bug category](prompts/02-fix-bug-category.md) | A clean PR with a definition of done + verification |
| 3 | [Test-debt pass](prompts/03-test-debt.md) | Missing tests written, flaky tests isolated |
| 5 | [ADRs from real code](prompts/05-adrs-from-code.md) | Decision records with cited files and commits |
| 7 | [Repo maintenance sweep](prompts/07-repo-maintenance.md) | Triaged issues/PRs + next high-value actions |
| 8 | [Large legacy refactor](prompts/08-large-refactor.md) | A phased plan, then verified steps with a commit each |
| 9 | [Make it faster (benchmark loop)](prompts/09-benchmark-optimization-loop.md) | Measured speed gains + a ledger of every variant |
| 10 | [Mutation-guided test hardening](prompts/10-mutation-test-hardening.md) | Tests proven to catch one class of bug |
| 33 | [Make your CI faster and cheaper](prompts/33-faster-ci.md) | Ranked PRs with step times before and after |
| 34 | [Delete tests that never catch anything](prompts/34-delete-useless-tests.md) | A smaller, faster suite with a reason for each deleted test |
| 35 | [Cut what costs money or makes users wait](prompts/35-cut-costs-and-waits.md) | Small PRs for the ideas that survived a second agent |
| 36 | [Turn your past bugs into CI checks](prompts/36-ci-checks-from-past-bugs.md) | CI checks proven against the commit before each old fix |
| 37 | [Audit in rounds until nothing new turns up](prompts/37-audit-in-rounds.md) | Fixed bugs, each with a test, + a report for each area |
| 38 | [Test whether your skills help](prompts/38-test-your-skills.md) | A keep or remove verdict for each skill, from your own merged PRs |
| 39 | [Break your agent's tools on purpose](prompts/39-break-your-agents-tools.md) | A repeatable fault test + fixes for false claims of success |
| 40 | [Roll one upgrade across many repos in parallel](prompts/40-multi-repo-upgrade-wave.md) | Isolated worktree PRs + verifier table across N repos/services |
| 41 | [Build a feature in TDD waves with a blind verifier](prompts/41-tdd-wave-swarm.md) | Acceptance tests first + blind-verified wave commits |
| 42 | [Build a flow in parallel with a live browser verifier](prompts/42-fullstack-build-with-browser-verifier.md) | Parallel API/UI/copy build + live desktop/mobile browser QA |

For your site and your agents:

| # | Prompt | What you get back |
|---|--------|-------------------|
| 12 | [UI design tournament](prompts/12-ui-design-tournament.md) | 8-12 page versions scored, best ideas merged into one PR |
| 15 | [Evaluation harness for your agents](prompts/15-agent-eval-harness.md) | The cheapest model/setup that passes each task type |
| 16 | [Customer journey testing](prompts/16-customer-journey-testing.md) | Friction points from persona runs + fixes in a PR |

For your plan itself, from people who measured their own usage:

| # | Prompt | What you get back |
|---|--------|-------------------|
| 22 | [Usage autopsy: what ate your limit](prompts/22-usage-autopsy.md) | Your 20 costliest sessions, the cause of each, a rerunnable script |
| 23 | [Price your month at API rates](prompts/23-api-price-receipt.md) | API-equivalent cost by model and project, next to what shipped |
| 24 | [Overnight question queue](prompts/24-overnight-question-queue.md) | 10 research reports by morning, each resumable |

For Claude only:

| # | Prompt | What you get back |
|---|--------|-------------------|
| 27 | [Audit your agent harness](prompts/27-claude-harness-audit.md) | Workarounds built for older Claude models, with a proposed diff |

## Rules for big and unattended runs

- **Write the plan first.** Most plans have a rolling ~5-hour cap and a weekly cap. A
  cap can stop a job mid-run. A `PLAN.md` lets you resume instead of restart.
- **Use a worktree or a branch.** Unattended changes never land in your working tree.
- **Allowlist tools.** A job scoped to read, edit and test cannot delete things.
- **Open PRs, don't merge.** The review is the point.
- **Run the tests between phases** and stop on failure.
- **Use smaller subagents.** Run the grunt work (search, per-file edits, first-pass
  review) on a smaller model with fast mode off. Keep the large model for the plan,
  the verification of findings, and the final report.
- **Give each subagent its own piece of work.** Past about 6 on the same question, they
  mostly duplicate each other.

Further reading on overnight runs:
[playbook](https://trystandby.com/guides/run-claude-code-overnight) ·
[what breaks](https://medium.com/@evekhm/running-claude-code-autonomously-overnight-what-breaks-and-how-to-fix-it-3bee3bd958b5) ·
[60 PRs in one night](https://www.developersdigest.tech/blog/12-tools-in-one-night-with-claude-code) ·
[spec-queue runner](https://github.com/igdutra/claude-overnight)

## Contribute

Ran it and got a job worth stealing? Open a PR with a new file under `prompts/`, or an
issue with the prompt, the tool, and a before-and-after table of what you measured. The job must leave a durable artifact.

## Sources

- r/codex — [ideas on what to do with resets](https://www.reddit.com/r/codex/comments/1up0622/)
- r/codex — [how do you use resets](https://www.reddit.com/r/codex/comments/1uh20ru/)

Video walkthrough coming on [CloudYeti](https://www.youtube.com/@CloudYeti).
Write-up: [cloudyeti.io/blog](https://cloudyeti.io/blog).

## License

MIT — see [LICENSE](LICENSE).
