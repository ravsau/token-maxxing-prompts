# 31. Pre-launch security check

> Inspired by: [@suraj_sharma14 on X](https://x.com/suraj_sharma14/status/2131313038560989213) (7,610 bookmarks). Counts from Dec 23, 2026.

Check an app you own for the simple holes people try first, before you launch it.

**Copy-paste:**

```
Check this codebase for the security holes that are common in quickly built apps. Use
one read-only subagent for each group:

1. Access: admin pages without a check, records you can open by changing an ID, and
   sign-up fields that let a user choose their own role.
2. Money: prices or quantities trusted from the browser, payment webhooks that are not
   verified, and coupons that can be used more than once.
3. Secrets: keys in frontend code, and public .env or .git files.
4. Input: SQL injection, scripts in user text, unsafe file uploads, and prompt
   injection in any AI feature.
5. Limits: login, one-time codes and paid API calls without a rate limit.

For each finding, give me the file and line, how someone would abuse it, and the
smallest fix. Check each one against the code again and drop what you cannot show.
Also list what you checked and found safe.

Do not change code, and do not test against a live site.
```

**Notes**

- A clean report does not mean the app is secure. Get a real review if you handle
  payments or personal data.
- For a wider review of the whole repo, use
  [prompt 1](01-parallel-repo-audit.md).

**Origin**

- [Suraj Sharma on X](https://x.com/suraj_sharma14/status/2131313038560989213), Dec 11,
  2026. **7,610 bookmarks.** A list of 14 holes to check before launch.
- The grouping, the re-check and the read-only rule are ours. Bookmarks were read on
  Dec 23, 2026.
- Limit: this wording has not been run and measured by this repo. Open a PR with your
  result.
