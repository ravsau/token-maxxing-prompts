# 42. Build a flow in parallel with a live browser verifier

Split a user-facing flow across backend, UI, and copy workers, then have an independent
browser verifier click through the live app before opening a PR.

**Copy-paste:**

```
Build this end-to-end user flow on a separate branch using parallel workers plus a
live browser verifier:
[describe the user flow, routes, and expected outcome]

1. Write a short contract in PLAN.md: routes, API request/response shapes, state
   transitions, and the exact user journeys to verify at desktop (1280px) and
   mobile (390px) widths.
2. Fan out parallel workers with disjoint ownership:
   - Worker 1 (backend/API): build endpoints, validation, and unit tests against the
     contract.
   - Worker 2 (frontend/UI): build the pages, states (loading, empty, error), and
     component tests.
   - Worker 3 (copy & instrumentation): write plain-English UI copy, error messages,
     and analytics/event hooks.
3. Integrate the slices on the feature branch and start the app locally.
4. Run a separate browser-verifier worker that did not write the code. It clicks
   through every journey in PLAN.md on desktop and mobile, checks the browser
   console and network tab for errors, and captures screenshots of key states.
5. Fix every console error, broken flow, or layout overlap the verifier proves,
   re-run the browser check, and stop. Do not merge or push.

End with: routes built, test output, verifier screenshots/findings, and any open
decisions for me.
```

**Notes**

- [Prompt 16](16-customer-journey-testing.md) audits an existing site. This one pairs
  parallel full-stack generation with a live browser gate before a PR is opened.
- If your harness has no browser tool, substitute Playwright or Cypress E2E scripts in
  step 4.

**Origin**

- Adapted from Antigravity `/swarm` full-stack + browser-verifier workflows where
  separate workers handle API, UI, and copy while a browser agent stress-tests the live
  flow for unhandled exceptions.
- Limit: requires a runnable local dev server and browser automation tool (or
  Playwright). This wording has not been run by this repo.
