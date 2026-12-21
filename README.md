# Token Maxxing: the prompt to run before your AI usage resets

You pay a flat monthly fee for Codex, ChatGPT, Claude Code, Claude, Gemini or Cursor.
The tokens don't roll over. When a reset lands, the leftover capacity is gone.

**This repo is one prompt.** Paste it into the tool that holds your context, and it
tells you what is worth building with the tokens you are about to lose.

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

## The rule

Only spend leftover tokens on work that leaves a **durable artifact**: something
committed, documented, decided, or reusable after the reset.

Prefer outcome maxxing over token maxxing. Spending 500k tokens redesigning five
websites is token maxxing. Spending them on a tested method that keeps improving
fifty websites is outcome maxxing.

## Ready-made prompts

The meta prompt often points at a repo. These are the jobs it usually names. Prompts
1-11 and 22-26 cite a published method or the person who ran it, with the limit of
that evidence. 21 builds on 15. 12-20 came from an AI assistant's answer and are not
yet tested here; a PR with a real source or your results is welcome.

| # | Prompt | What you get back |
|---|--------|-------------------|
| 1 | [Parallel read-only repo audit](prompts/01-parallel-repo-audit.md) | A ranked bug/risk report from specialist reviewers |
| 2 | [Fix one bounded bug category](prompts/02-fix-bug-category.md) | A clean PR with a definition of done + verification |
| 3 | [Test-debt pass](prompts/03-test-debt.md) | Missing tests written, flaky tests isolated |
| 4 | [Code archaeology](prompts/04-code-archaeology.md) | A module map + evidence-backed cleanup candidates |
| 5 | [ADRs from real code](prompts/05-adrs-from-code.md) | Decision records with cited files and commits |
| 6 | [Mine sessions into a reusable skill](prompts/06-mine-into-skill.md) | The smallest reusable skill/CLI/subagent |
| 7 | [Repo maintenance sweep](prompts/07-repo-maintenance.md) | Triaged issues/PRs + next high-value actions |
| 8 | [Large legacy refactor](prompts/08-large-refactor.md) | A phased plan, then verified steps with a commit each |
| 9 | [Make it faster (benchmark loop)](prompts/09-benchmark-optimization-loop.md) | Measured speed gains + a ledger of every variant |
| 10 | [Mutation-guided test hardening](prompts/10-mutation-test-hardening.md) | Tests proven to catch one class of bug |
| 11 | [Find the implicit state machines](prompts/11-implicit-state-machines.md) | A map of hidden lifecycles + the bugs they allow |

For a whole portfolio of projects, not one repo:

| # | Prompt | What you get back |
|---|--------|-------------------|
| 12 | [UI design tournament](prompts/12-ui-design-tournament.md) | 8-12 page versions scored, best ideas merged into one PR |
| 13 | [Revenue leak investigation](prompts/13-revenue-leak-investigation.md) | Ranked leaks with sources + the top fix on a branch |
| 14 | [Best-in-class product challenge](prompts/14-best-in-class-challenge.md) | A rubric, 10 competitors scored, one dimension you win |
| 15 | [Evaluation harness for your agents](prompts/15-agent-eval-harness.md) | The cheapest model/setup that passes each task type |
| 16 | [Customer journey testing](prompts/16-customer-journey-testing.md) | Friction points from persona runs + fixes in a PR |
| 17 | [Go-to-market research](prompts/17-gtm-research.md) | Buyer, channels, 25 sourced prospects, draft messages |
| 18 | [Video back-catalog optimization](prompts/18-video-back-catalog.md) | 15 ranked revival experiments with draft metadata |
| 19 | [Portfolio investment committee](prompts/19-portfolio-investment-committee.md) | Scale / maintain / pivot / shut down, with evidence |
| 20 | [Improve the machine](prompts/20-improve-the-machine.md) | 10 compounding improvements, tested and packaged |
| 21 | [Turn old agent sessions into evals](prompts/21-agent-trace-evals.md) | A private benchmark built from your logs and before-and-after results |

For your plan itself, from people who measured their own usage:

| # | Prompt | What you get back |
|---|--------|-------------------|
| 22 | [Usage autopsy: what ate your limit](prompts/22-usage-autopsy.md) | Your 20 costliest sessions, the cause of each, a rerunnable script |
| 23 | [Price your month at API rates](prompts/23-api-price-receipt.md) | API-equivalent cost by model and project, next to what shipped |
| 24 | [Overnight question queue](prompts/24-overnight-question-queue.md) | 10 research reports by morning, each resumable |
| 25 | [Reset-day oracle](prompts/25-reset-day-oracle.md) | One-page memos on your five hardest open questions |
| 26 | [Run a job only when quota is spare](prompts/26-quota-gated-background-runs.md) | A scheduler that turns expiring quota into small PRs |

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
- **Cap parallel subagents at ~6.** More mostly duplicates.

Further reading on overnight runs:
[playbook](https://trystandby.com/guides/run-claude-code-overnight) ·
[what breaks](https://medium.com/@evekhm/running-claude-code-autonomously-overnight-what-breaks-and-how-to-fix-it-3bee3bd958b5) ·
[60 PRs in one night](https://www.developersdigest.tech/blog/12-tools-in-one-night-with-claude-code) ·
[spec-queue runner](https://github.com/igdutra/claude-overnight)

## Contribute

Ran it and got a job worth stealing? Open a PR with a new file under `prompts/`, or an
issue with the prompt, the tool, and the result. The job must leave a durable artifact.

## Sources

- r/codex — [ideas on what to do with resets](https://www.reddit.com/r/codex/comments/1up0622/)
- r/codex — [how do you use resets](https://www.reddit.com/r/codex/comments/1uh20ru/)

Video walkthrough coming on [CloudYeti](https://www.youtube.com/@CloudYeti).
Write-up: [cloudyeti.io/blog](https://cloudyeti.io/blog).

## License

MIT — see [LICENSE](LICENSE).
