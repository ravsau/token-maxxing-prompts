# 40. Roll one upgrade across many repos in parallel

Apply one shared change (a library bump, schema update, security patch, or shared widget)
across several repos or services at once, with one isolated worktree and one PR per target.

**Copy-paste:**

```
Roll out this single change across the repos or services listed below:
[describe the exact upgrade, target version, or shared snippet]

Targets:
- [repo or service 1]
- [repo or service 2]
- [repo or service 3]

Run this as a parallel swarm with one worker per target:

1. Before editing anything, write a short MIGRATION.md listing the exact change,
   the test or build command each target must pass, and any known edge cases.
2. Put each target on its own branch or worktree. Do not edit two targets in the
   same worker.
3. Each worker applies the change, updates callers or configs in that target only,
   and runs that target's build and test suite. If tests fail, fix or report BLOCKED
   with the exact error — do not skip tests.
4. Assign one separate verifier worker to review every diff against MIGRATION.md,
   checking for missed call sites, version drift, or accidental edits outside scope.
5. Open one draft PR per passing target (or leave one clean branch per target).
   Do not merge or push without my say-so.

End with one table: target, branch/PR, test result, and any blocked targets with the
exact blocker.
```

**Notes**

- [Prompt 8](08-large-refactor.md) refactors one legacy repo in phases. This one fans a
  single bounded change out across many repos or microservices in parallel.
- Works best when every target already has a fast local build or test command.

**Origin**

- Adapted from enterprise and community Antigravity `/swarm` multi-service upgrade
  workflows (e.g. rolling shared library or API schema upgrades across dozens of services
  in isolated worktrees with a dedicated `@verifier`).
- Limit: not yet benchmarked in this repo; keep the first run to 3–5 repos to verify your
  verification gate before scaling up.
