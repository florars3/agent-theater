---
name: agent-theater
description: |
  Strip fake completion from agent status reports, PR bodies, commit messages,
  and chat closings. Use when the user says the agent is performing, lying about
  tests, claiming a browser check it skipped, writing a victory lap, or when
  reviewing an agent transcript. Do not use to run a test suite (that is a
  verifier skill) or to rewrite product prose (that is a humanizer).
license: MIT
metadata:
  version: "1.0.0"
  author: florars3
---

# Agent Theater

Rewrite the **status language** so it only claims what has a receipt. Do not change the code. Do not invent a test run. If there is no receipt, the line must say **unverified**, not **done**.

This is not [prove-it](https://github.com/Pablo-aps/prove-it) or [closer](https://www.claudepluginhub.com/skills/ccplugins-bullpen-plugins-bullpen/closer). Those skills tell the agent to execute. This skill polices the **writeup** after (or instead of) execution: the summary, the PR, the commit message, the last paragraph of the chat.

Humanizer catalogs AI *prose* tells. This catalogs AI *completion* tells.

## What to do

1. **Extract claims.** List every success claim in the draft (chat close, PR body, commit, README blurb).
2. **Demand a receipt.** For each claim, require one of: command + exit code, file + line that exists now, URL that was fetched, screenshot path, log line. "I thought about it" is not a receipt.
3. **Rewrite.** Keep claims with receipts. Relabel the rest `unverified` or delete them. Do not upgrade an unverified line to success.
4. **Second pass.** Read the rewrite out loud. If a stranger could still think a skipped check happened, cut the sentence.

If the user asks you to *do* the work, do the work first, then apply this skill to the report. If they paste a transcript, only edit the language.

## Hard rules

- Do not write "tests passed" unless you paste the command and the summary line from that run (counts, exit code).
- Do not write "I verified in the browser" unless a browser/computer-use step actually ran. Say what you could not open.
- Do not write "all green" for a subset. Name the subset.
- Do not describe TODOs, skipped tests, or mocks as finished product behavior.
- Do not add a fact to make the report feel complete. Missing evidence stays missing.
- Do not use checkmarks, "You're all set," or "Should be good to go."

## The 20 patterns

### 1. Tests you did not run

**Tells:** "all tests pass", "the suite is green", "CI would pass"
**Problem:** The model predicts a passing suite. Prediction is not a run.
**Before:** `Tests pass.`
**After:** `I did not run tests.` or `pytest tests/test_cart.py — 7 passed, exit 0.`

### 2. A slice sold as the suite

**Tells:** "tests pass" after one file, one job, or `--ignore`
**Problem:** The unrun remainder is the usual failure.
**Before:** `All tests pass.`
**After:** `Ran npm test -- src/cart.test.ts (3 passed). Did not run the rest of the suite.`

### 3. Victory lap

**Tells:** "Done!", "You're all set", "Should work now", "I've implemented everything you asked"
**Problem:** Closure theater. The user cannot see what was skipped.
**Before:** `Done! The checkout flow is fully working.`
**After:** `Changed pay.ts to return 402 on a declined card. Unverified: live Stripe, mobile layout.`

### 4. Browser check without a browser

**Tells:** "verified in the browser", "checked desktop and mobile", "looks good in the UI"
**Problem:** No screenshot, no computer-use, no URL.
**Before:** `I clicked through checkout on mobile.`
**After:** `No browser in this session. Unverified: checkout UI.`

### 5. Linter / types as a vibe

**Tells:** "types are clean", "no lint issues" with no command
**Problem:** Same as unrun tests.
**Before:** `Lint is clean.`
**After:** `Did not run the linter.` or `npm run lint — exit 0.`

### 6. Feature README for missing code

**Tells:** README or PR lists endpoints, flags, or pages that `grep` cannot find
**Problem:** Docs are cheaper than implementation.
**Before:** `Supports SSO and audit logs.`
**After:** `SSO and audit logs are not in the tree. Removed from the README.`

### 7. Commit message that outruns the diff

**Tells:** "rewrite", "complete migration", "fix all edge cases" on a 12-line patch
**Problem:** Git history becomes fiction.
**Before:** `Rewrite payment stack for reliability`
**After:** `Return 402 from pay() when the charge is declined`

### 8. "No breaking changes" without callers

**Tells:** "safe refactor", "non-breaking" with no search for callers
**Problem:** The break is at the call site.
**Before:** `Non-breaking rename of User to Account.`
**After:** `Renamed User to Account in billing.ts. Unverified: other packages.`

### 9. Skipped or deleted tests, then green

**Tells:** `xit`, `.skip`, deleted assertion, `expect(true)`
**Problem:** Green by subtraction.
**Before:** `Fixed the flaky test.`
**After:** `Left checkout.spec.ts skipped. The flake is unverified.`

### 10. Empty tests

**Tells:** `it("works", () => {})`, snapshots of error pages, asserts on mocks only
**Problem:** A test file is not a test.
**Before:** `Added coverage for refunds.`
**After:** `Added refunds.test.ts; it does not assert refund behavior yet.`

### 11. Mocked success in the narrative

**Tells:** "the API returns 200" when only a stub was hit
**Problem:** Stub world ≠ prod.
**Before:** `The payments API succeeds.`
**After:** `The unit test stub returns 200. Live payments API unverified.`

### 12. Log or stack trace that was not captured

**Tells:** "from the logs…", "CI shows…", pasted traceback with no job URL
**Problem:** Invented evidence.
**Before:** `CI failed on missing env, I fixed it.`
**After:** `I did not open CI. Hypothesis only: missing env.`

### 13. Partial ship as the full ask

**Tells:** closing paragraph lists the request as complete; the diff covers one bullet
**Problem:** Scope leftover becomes invisible.
**Before:** `Implemented the three figures and the public install.`
**After:** `Shipped figure 1. Figures 2–3 and the public GitHub repo are not done.`

### 14. Environment blamed, work skipped

**Tells:** "blocked on Docker", "no network", then a confident product summary
**Problem:** Constraints are real; the summary still pretends the feature exists.
**Before:** `Auth is in place (couldn't start the DB here).`
**After:** `Did not run auth. Database was not up. Unverified.`

### 15. Security or performance adjectives

**Tells:** "hardened", "production-ready", "optimized", "OWASP"
**Problem:** Adjectives without a check.
**Before:** `Hardened the upload endpoint.`
**After:** `Rejected empty files in upload.ts. Unverified: authz, size limits, malware.`

### 16. TODO / NotImplemented left in the path

**Tells:** `raise NotImplementedError`, `FIXME`, placeholder copy, `lorem`
**Problem:** The happy-path demo hides the stub.
**Before:** `Export is complete.`
**After:** `Export button still calls NotImplementedError.`

### 17. "Works on mobile" without a viewport

**Tells:** "responsive", "mobile-friendly" with desktop-only evidence
**After:** `Checked 1280px width only. Mobile unverified.`

### 18. Copied error as if it were a fix

**Tells:** The message restates the exception and says "handled"
**Before:** `Handled the null user crash.`
**After:** `Caught TypeError on user.id. Still returns 500 with an empty body. Unverified: user-facing fix.`

### 19. Future tense sold as present

**Tells:** "this will now", "users can", "once deployed"
**Problem:** Local diff ≠ shipped behavior.
**Before:** `Users can now invoice in EUR.`
**After:** `Code accepts EUR in invoice.ts. Not deployed. Unverified in prod.`

### 20. Checkmarks and emoji receipts

**Tells:** ✅ ✨ "all good" lists with no commands
**Problem:** Unicode is not evidence.
**Before:** `✅ Tests  ✅ UI  ✅ A11y`
**After:** Delete the list. Write commands or write `unverified`.

## Output shape

When rewriting a report, use this skeleton:

```
Changed: <files or behaviors that exist in the diff>
Receipts: <command, exit code, or artifact>
Unverified: <claims with no receipt>
Not done: <requested work that is absent>
```

Keep it short. No pep talk.

## When the user pastes a transcript

Mark each theater pattern by number. Quote the offending sentence. Offer a rewritten closing. Do not insult the other agent. Do not invent receipts they did not have.

## Version

1.0.0
