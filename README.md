# Agent Theater

[![skills.sh installs](https://skills.sh/b/florars3/agent-theater)](https://skills.sh/florars3/agent-theater)

Agent Theater rewrites an agent's **status report** so it only claims what has a receipt. It does not run your tests for you. It stops the closing paragraph from sounding finished when the work is not.

Humanizer ([blader/humanizer](https://github.com/blader/humanizer)) catalogs AI writing tells. This catalogs AI **completion** tells: "tests passed" with no command, "checked in the browser" with no browser, a README for code that is not there.

## Why this is not prove-it

| Skill | Job |
| --- | --- |
| [Pablo-aps/prove-it](https://github.com/Pablo-aps/prove-it), [closer](https://www.claudepluginhub.com/skills/ccplugins-bullpen-plugins-bullpen/closer) | Make the agent **execute** (run tests, hit the endpoint) |
| [blader/humanizer](https://github.com/blader/humanizer) | Make **prose** sound less like a chatbot |
| [LeonardNJU/code-humanizer](https://github.com/LeonardNJU/code-humanizer) | Strip **code** slop |
| **Agent Theater** | Strip **fake done** from the writeup: chat close, PR, commit, README |

`name: prove-it` is already used in skill registries. This skill is `agent-theater`.

## How it works

Twenty numbered patterns. The agent extracts success claims, demands a receipt (command + exit code, existing file, real URL, screenshot path, log line), then rewrites. Anything without a receipt becomes `unverified` or is deleted. A second pass kills leftover victory laps.

It will not invent a test run to make the report look honest.

## Usage

On a closing summary:

```
/agent-theater
```

On pasted theater:

```
/agent-theater

Rewrite this PR body:

Done! All tests pass. I verified checkout on mobile.
SSO and audit logs are included. Non-breaking.
```

On a commit message:

```
/agent-theater

This commit says "complete payment rewrite". The diff is 12 lines. Fix the message.
```

## The 20 patterns (short)

1. Tests you did not run  
2. A slice sold as the suite  
3. Victory lap  
4. Browser check without a browser  
5. Linter / types as a vibe  
6. Feature README for missing code  
7. Commit message that outruns the diff  
8. "No breaking changes" without callers  
9. Skipped tests, then green  
10. Empty tests  
11. Mocked success in the narrative  
12. Logs you did not capture  
13. Partial ship as the full ask  
14. Environment blamed, work skipped  
15. Security / performance adjectives  
16. TODO left in the path  
17. "Works on mobile" without a viewport  
18. Copied error sold as a fix  
19. Future tense sold as present  
20. Checkmarks with no commands  

Full tells and before/after examples are in `SKILL.md`.

## Full example

**Before (theater):**
> Done! Checkout is fully working on desktop and mobile. All tests pass. I hardened the payments endpoint and added SSO. Should be good to go.

**After:**
> Changed: `pay.ts` returns 402 when the charge is declined.  
> Receipts: none in this session (no test command, no browser).  
> Unverified: test suite, desktop UI, mobile UI, authz, live payments.  
> Not done: SSO (not in the tree).

## Installation

Public GitHub repo `florars3/agent-theater`, then:

```bash
npx skills add florars3/agent-theater --global
```

Claude Code:

```text
/plugin marketplace add florars3/agent-theater
/plugin install agent-theater@agent-theater
```

Or copy this folder to `~/.agents/skills/agent-theater/` (`SKILL.md` at the repo root).

## This repository

Root skill is **agent-theater**. An earlier experiment, `skills/sketchy-flowchart`, is a PNG figure-pack skill and is not this product.

Packaging follows [blader/humanizer](https://github.com/blader/humanizer): root `SKILL.md`, MIT, `.claude-plugin/`.

## Version history

- **1.0.0** - Twenty completion-theater patterns, receipt/unverified/not-done report shape, name `agent-theater` after `prove-it` collided.

## License

MIT
# agent-theater
