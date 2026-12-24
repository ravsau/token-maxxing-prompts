# 30. Delete first

> Inspired by: [@Voxyz_ai on X](https://x.com/Voxyz_ai/status/2124548469540974596) (7,561 bookmarks) and [@anthonyriera on X](https://x.com/anthonyriera/status/2119870644514893997) (2,475 bookmarks). Counts from Dec 23, 2026.

Have the agent question what your project still needs, and remove it before anyone
spends time improving it.

**Copy-paste:**

```
Go through this whole project and question whether each part still needs to exist:
features, files, dependencies, settings, abstractions and scheduled jobs.

For each part you doubt, give me the evidence: what uses it, when it last changed,
and which assumption it was built on. Say if that assumption is still true.

Work in this order: delete what is not needed, simplify what is left, and only then
make anything faster.

Before you remove anything, have a second agent try to prove it is needed. Imports
are not the only callers: check config, entry points, build scripts and dynamic
loading.

Remove what you can prove is unused, on a separate branch, one commit for each
removal. Run the tests after each one. List everything you are unsure about and let
me decide.
```

**Notes**

- Code can be used from places the agent cannot see, such as another repo, a cron job
  or a customer script. Read the list before you merge.
- To map a codebase without changing it, start with
  [prompt 4](04-code-archaeology.md).

**Origin**

- [Vox on X](https://x.com/Voxyz_ai/status/2124548469540974596), Nov 22, 2026.
  **7,561 bookmarks.** Suggests a full clean-up pass each time a new model comes out.
- [Anthony Riera on X](https://x.com/anthonyriera/status/2119870644514893997), Nov 9,
  2026. **2,475 bookmarks.** Audits the codebase for weak assumptions, and deletes
  before simplifying.
- [Theo on X](https://x.com/theo/status/2136193762397438207), Dec 24, 2026. The second agent that tries to prove
  the code is needed comes from his "slop audit" prompt.
- The evidence rule and the branch rule are ours. Bookmarks were read on Dec 23, 2026.
- Limit: this wording has not been run and measured by this repo. Open a PR with your
  result.
