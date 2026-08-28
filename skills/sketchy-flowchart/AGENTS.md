# Guide for agents

This file explains how to change Sketchy Flowchart without turning it into a clone of an Excalidraw JSON skill.

## What this repo contains

Sketchy Flowchart is Markdown. `SKILL.md` is the prompt. There is no build step and **no renderer**.

The product is PNG figure packs via the host agent’s image tool. It is not `.excalidraw` JSON, Playwright, Kroki, or an MCP canvas.

## Key files

- `SKILL.md` — metadata, hand-off table, complexity caps, pack workflow
- `README.md` — positioning vs Cole / awesome-copilot / hand-drawn-diagrams
- `references/prompt-template.md` — locked style prefix
- `assets/reference-flowchart.png` — visual target
- `.claude-plugin/` — Claude plugin + marketplace

## Rules for changes

- Keep `SKILL.md` and `README.md` in sync (name, version, limits, hand-off links).
- Version lives in `SKILL.md` `metadata.version`, README history, and `plugin.json`.
- Do **not** add an Excalidraw JSON schema, Playwright loop, or “evidence artifact” code-on-canvas. Those skills exist; copying them erases the point of this one.
- If you change colors or layout, update the prompt template and regenerate the reference PNG.
- Keep install instructions agent-neutral.

## Editing the skill

- Keep YAML `name` as `sketchy-flowchart` (repo and slash command must match).
- Prefer a hard cap (12 nodes, 4 diamonds) over a long exception list.
- When someone asks for Excalidraw files, the skill must refuse and point at Cole or awesome-copilot.
