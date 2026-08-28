# Sketchy Flowchart

[![skills.sh installs](https://skills.sh/b/florars3/sketchy-flowchart)](https://skills.sh/florars3/sketchy-flowchart)

Sketchy Flowchart is an agent skill for **PNG figure packs**: sketchy process maps you can drop into a talk, post, or README. Green steps, yellow decisions, light-blue intermediates. Several related figures in one turn. No Python, no Playwright, no `.excalidraw` file.

It exists because the Excalidraw skill category is already full. This one does the leftover job.

<p align="center">
  <img src="assets/reference-flowchart.png" alt="Sketchy flowchart: list figures, branch on one vs many, generate in parallel, then inventory" width="420" />
</p>

## Why this is not another Excalidraw skill

| Need | Use |
| --- | --- |
| Editable `.excalidraw` JSON, “diagrams that argue,” layout self-check | [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill) |
| Nine diagram types as Excalidraw JSON | [github/awesome-copilot](https://github.com/github/awesome-copilot) `excalidraw-diagram-generator` |
| Hosted editor + animated SVG | [muthuishere/hand-drawn-diagrams](https://github.com/muthuishere/hand-drawn-diagrams) |
| Slide/article **images**, shared legend, zero setup | **This skill** |

Image models fail when you ask them to pack architecture posters or dump JSON onto the canvas. This skill **caps nodes, shortens labels, and splits overflow into more figures** so the PNG stays readable.

## What it does

1. Distills messy notes into a classic flowchart (one start, real decisions only).
2. Builds a **pack** (up to six) when you asked for more than one flow.
3. Locks the three-color legend across the pack.
4. Calls the agent’s image tool (no extra install).
5. Returns filename, teaching point, alt text, and caption so you can paste into a post.

## Usage

```
/sketchy-flowchart

Checkout: cart → pay → success. Refunds if the charge fails.
```

Talk pack:

```
/sketchy-flowchart

Three figures for the talk:
1. Factory process
2. Where MCP sits
3. Failed tool call
```

If you need source to commit, say so:

```
Mermaid only, no PNG.
```

If you need an Excalidraw file, install Cole’s skill instead. This one will not fake `.excalidraw` JSON.

## Visual language

| Shape | Color | Use |
| --- | --- | --- |
| Rounded box | Green | Start, end, main steps |
| Diamond | Yellow | Decisions |
| Rounded box | Light blue | Intermediate steps |

Limits per figure: 12 nodes, 4 diamonds, labels of 1–5 words. Split bigger processes.

## Installation

Needs a **public** GitHub repo `florars3/sketchy-flowchart`, then:

```bash
npx skills add florars3/sketchy-flowchart --global
```

Claude Code:

```text
/plugin marketplace add florars3/sketchy-flowchart
/plugin install sketchy-flowchart@sketchy-flowchart
```

Or copy this folder to `~/.agents/skills/sketchy-flowchart/`.

The agent must have an image-generation tool. There is no renderer to install.

## Packaging

Same layout as [blader/humanizer](https://github.com/blader/humanizer): root `SKILL.md`, MIT, `.claude-plugin/`.

## Version history

- **1.1.0** - Repositioned away from Excalidraw JSON skills. Named `sketchy-flowchart`. Added hand-off table, node/label caps, figure-pack captions, and an explicit “do not clone Cole” rule.
- **1.0.0** - First slice (then named `excalidraw-diagram`; retired that name after GitHub showed a collision).

## License

MIT
