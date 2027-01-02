# 41. Build a feature in TDD waves with a blind verifier

Break a new feature into small waves where every parallel worker proves a failing test
first and a separate verifier reviews the diff before the next wave starts.

**Copy-paste:**

```
Build this feature in waves on a new branch using strict test-first slices:
[describe the feature and where it lives]

1. Write PLAN.md first. Split the work into 2 to 3 waves of disjoint file slices
   (no two workers in the same wave touch the same file). For every slice, write
   Given / When / Then acceptance criteria before any code is written.
2. Stop and check the plan with a second read-only reviewer agent for missing edge
   cases, race conditions, or overlapping file ownership. Fix PLAN.md first.
3. For each wave, spawn one worker per slice in its own worktree:
   - Write the acceptance tests first and run them to prove they fail for the right
     reason.
   - Implement the smallest change that makes them pass.
   - Run the full relevant test suite and record the exact command and output.
4. Before starting the next wave, run a blind verifier agent that reads only the
   diff and PLAN.md (not the worker's chat). It checks that every criterion has a
   real test and tries to break edge cases. Fix any proven defects before Wave N+1.
5. Merge wave branches into the feature branch and run the full test suite. Do not
   merge to main or push.

End with a wave-by-wave table: slice, failing test proof, passing test count, and
verifier findings fixed.
```

**Notes**

- [Prompt 3](03-test-debt.md) and [Prompt 10](10-mutation-test-hardening.md) harden
  existing code. This one uses TDD as the gate between parallel build waves.
- Keep `PLAN.md` in the repo so the run can resume cleanly if you hit a usage cap.

**Origin**

- Adapted from the community Plan → Cross-Model Review → TDD `/swarm` wave pattern
  (including open-source Antigravity swarm workflows like *Ignis Swarm* on
  `r/google_antigravity`).
- Limit: adds token overhead for the blind verifier between waves; best for billing,
  auth, state machines, or multi-file features where silent regressions are costly. This
  wording has not been run by this repo.
