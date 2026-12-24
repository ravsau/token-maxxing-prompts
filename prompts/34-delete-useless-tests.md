# 34. Delete tests that never catch anything

> Inspired by: [@theo on X](https://x.com/theo/status/2136193767246094538), from a [thread of prompts](https://x.com/theo/status/2136193752117252340) with about 2,900 bookmarks. Counts from Dec 24, 2026.

Find the tests that cannot fail or only repeat what another check proves, and remove
them with evidence.

**Copy-paste:**

```
Find the tests in this repo that slow us down without protecting anything.

1. Baseline: run the full suite 5 times. Record total time, the 20 slowest
   tests, and any test that both passes and fails.
2. Read the last 30 days of CI failures and my local agent logs. List every test
   that caught a real mistake. Those are protected: do not touch them.
3. Mark each remaining test keep, trim or delete. Delete only when the test
   cannot fail, repeats what the types already prove, tests the framework
   instead of our code, or checks that a removed feature is still gone.
4. For each delete, break the code it covers on purpose. If this test is the
   only one that fails, keep it.

Do it on one branch and don't merge. Show me each deleted test with its reason,
and suite time and CI time before and after.
```

## Before and after

Not measured yet. Compare the number of tests, suite time, CI time, and
how many bugs added on purpose are still caught.

**Notes**

- A test that has never failed is not proof that it is useless. Step 4 is the check.
- To add missing tests, use [prompt 3](03-test-debt.md). To check that your tests catch
  a class of bug, use [prompt 10](10-mutation-test-hardening.md).

**Origin**

- [Theo on X](https://x.com/theo/status/2136193767246094538), Dec 24, 2026. The
  baseline, the 30-day search for tests that caught mistakes, and the delete reasons
  are his.
- Breaking the code on purpose before a delete is ours.
- Limit: not yet run and measured by this repo. Open a PR with your result.
