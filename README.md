# Agent Theater

[![skills.sh installs](https://skills.sh/b/florars3/agent-theater)](https://skills.sh/florars3/agent-theater)

Agent Theater is an agent skill that rewrites **status reports** so they only claim work that has a receipt.

It edits chat closings, pull-request bodies, commit messages, and README blurbs. It does not run tests, open a browser, or change product code. If there is no command, log, file, or screenshot, the line must say **unverified**, not **done**.

## Who it is for

Anyone who ships with a coding agent (Cursor, Claude Code, Codex, Copilot, and other tools that load `SKILL.md`):

- You want honest wrap-ups instead of “Done! All tests pass.”
- You review agent transcripts, PRs, or commit messages and need the fiction stripped out
- You write the agent’s last message and want it limited to what actually happened

You need an agent that can load skills. You do not need Python, Playwright, or an API key.

## What it does

1. Pulls every success claim out of the draft.
2. Asks for a **receipt** on each one: command + exit code, a file that exists now, a URL that was fetched, a screenshot path, or a log line.
3. Keeps claims that have receipts. Relabels the rest `unverified` or deletes them.
4. Reads the rewrite once more and cuts leftover victory laps (“You’re all set”, checkmark lists, “should work now”).

It will not invent a test run to make the report look complete.

Reports use this shape:

```
Changed: <what exists in the diff>
Receipts: <command, exit code, or artifact>
Unverified: <claims with no receipt>
Not done: <requested work that is absent>
```

## How to use it

Install, then call it by name or in plain language.

**On the agent’s own closing summary**

```
/agent-theater
```

**On a PR body or transcript you paste**

```
/agent-theater

Rewrite this PR body:

Done! All tests pass. I verified checkout on mobile.
SSO and audit logs are included. Non-breaking.
```

**On a commit message**

```
/agent-theater

This commit says "complete payment rewrite". The diff is 12 lines. Fix the message.
```

**In plain language**

```
This wrap-up looks like theater. Rewrite it so every claim has a receipt.
```

## Example

**Before**
> Done! Checkout is fully working on desktop and mobile. All tests pass. I hardened the payments endpoint and added SSO. Should be good to go.

**After**
> Changed: `pay.ts` returns 402 when the charge is declined.
> Receipts: none in this session (no test command, no browser).
> Unverified: test suite, desktop UI, mobile UI, authz, live payments.
> Not done: SSO (not in the tree).

## What it catches

Twenty patterns, with tells and before/after in `SKILL.md`:

1. Tests you did not run
2. A slice sold as the suite
3. Victory lap
4. Browser check without a browser
5. Linter / types as a vibe
6. Feature README for missing code
7. Commit message that outruns the diff
8. “No breaking changes” without callers
9. Skipped tests, then green
10. Empty tests
11. Mocked success in the narrative
12. Logs you did not capture
13. Partial ship as the full ask
14. Environment blamed, work skipped
15. Security / performance adjectives
16. TODO left in the path
17. “Works on mobile” without a viewport
18. Copied error sold as a fix
19. Future tense sold as present
20. Checkmarks with no commands

This skill does **not** execute your test suite or click through the UI. It only polices the writeup. If you need the agent to run the code, say that separately.

## Install

```bash
npx skills add florars3/agent-theater --global
```

Leave off `--global` to install only in the current project. Reload the agent’s skills after install.

Claude Code:

```text
/plugin marketplace add florars3/agent-theater
/plugin install agent-theater@agent-theater
```

Manual: copy this repository into `~/.agents/skills/agent-theater/` so `SKILL.md` is at that folder’s root.

The GitHub repo must be **public** for `npx skills add` to work.

## Version

- **1.0.1** - README states what the skill is, who it is for, and how to use it.
- **1.0.0** - Twenty completion-theater patterns and the receipt / unverified / not-done report shape.

## License

MIT

