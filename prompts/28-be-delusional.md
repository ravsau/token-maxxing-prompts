# 28. Be delusional

> Inspired by: [@poteto on X](https://x.com/poteto/status/2126754224843473374) (40,402 bookmarks) and [@mattshumer_ on X](https://x.com/mattshumer_/status/2132208873868292126) (5,147 bookmarks). Counts from Dec 23, 2026.

Ask for a result that sounds impossible, and add a guardrail and a way to prove it.
A small ask gets a small fix. A huge ask pushes the agent to rethink the slow part.

**Copy-paste:**

```
Make <my app / this page / this build> 100x faster.

Before you start, measure it 3 times and save the numbers. Then find what takes the
most time and rethink how that part works, instead of tuning around it.

Rules:
- Everything that works today must still work. Run <test command> after each change.
- Do not edit the tests or the benchmark to get a better number.
- Work on a separate branch, one commit for each change you keep.

Stop when you run out of ideas or hit a hard limit. Show me before and after, and if
you did not reach 100x, show me what is in the way.
```

**Swap the first line:**

- Cut the code in this repo by half, with the same behavior.
- Turn each bug in our closed issues into a test that would have caught it.
- Halve the number of steps a new user takes to reach <goal>.

**Notes**

- You will usually miss the big number. The point is the size of the change it tries.
- If the agent stops early, send this: "These are good wins, but none of them is the big
  one. Keep hunting." From [Theo](https://x.com/theo/status/2136193758953976207), who credits
  [@tobi](https://x.com/tobi) for the idea. Keep the stop rule, because the big win may
  not exist.
- For speed work with a full log of every attempt, use
  [prompt 9](09-benchmark-optimization-loop.md).

**Origin**

- [@poteto on X](https://x.com/poteto/status/2126754224843473374), Nov 28, 2026.
  **40,402 bookmarks.** The post says prompts should feel "a little delusional".
- [Matt Shumer on X](https://x.com/mattshumer_/status/2132208873868292126), Dec 13,
  2026. **5,147 bookmarks.** The same idea for games, with agents that build and judge
  in a loop.
- The guardrails above are ours. Bookmarks were read on Dec 23, 2026.
- Limit: this wording has not been run and measured by this repo. Open a PR with your
  result.
