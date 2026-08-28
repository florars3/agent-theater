# Guide for agents

This repo's public product is **agent-theater**. Do not turn it into a test runner or a diagram skill. Keep README focused on what the skill is, who it is for, and how to use it. Do not define it by other skills.

## Layout

- Root `SKILL.md` is agent-theater (slash command `/agent-theater`).
- `skills/sketchy-flowchart/` is a separate, earlier skill. Do not merge it into the root prompt.
- `.claude-plugin/` describes the root skill only.

## Rules

- Keep 20 numbered patterns in sync between `SKILL.md` and the README short list.
- Version: `SKILL.md` metadata, README history, `plugin.json`.
- If you add a pattern, number it, add a before/after, update the README table, bump the version.
- Do not tell the agent to run Playwright or CI as the core loop. Other skills own execution. This skill owns **status language**.
- Do not use the YAML name `prove-it`. That name is taken.

## Writing

Plain language. Lead with the rule. Keep receipts concrete (command, exit code, file).
