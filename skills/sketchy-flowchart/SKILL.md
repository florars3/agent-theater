---
name: sketchy-flowchart
description: |
  Produce a pack of readable sketch-style flowchart PNGs (green steps, yellow
  decisions, light-blue intermediates) for talks, posts, and docs. Use when the
  user wants slide/article figures, several related diagrams in one turn, or a
  classic process map as an image. Do not use when they need an editable
  .excalidraw file, a live canvas, Mermaid source, or a Playwright-validated
  JSON diagram — send them to those tools instead.
license: MIT
metadata:
  version: "1.1.0"
  author: florars3
---

# Sketchy Flowchart

Ship **PNG figure packs** for talks and posts: sketchy ink, a fixed three-color legend, vertical flow, labels short enough to read. This is not an Excalidraw exporter.

Existing skills already own `.excalidraw` JSON, Playwright render loops, hosted editors, and animated SVG. Do not copy them. Do the job they skip: **image-model figures that stay legible, consistent across a set, and ready to drop into a slide or README.**

Match `assets/reference-flowchart.png`. Put the prefix from `references/prompt-template.md` at the top of every image prompt. Pass the reference image when the tool allows it.

## When to use

- Talk, blog, or README needs flowchart **images**, not a whiteboard file
- User wants **several related figures** in one request (overview, happy path, failure path)
- User wants a **classic process map** (boxes, diamonds, yes/no) rather than a freeform visual argument
- Agent has an image tool and **no** Python/Playwright/Excalidraw pipeline

## When not to use (hand off)

| User wants | Hand off |
| --- | --- |
| Editable `.excalidraw` JSON | [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill) or [github/awesome-copilot](https://github.com/github/awesome-copilot) `excalidraw-diagram-generator` |
| Hosted editor, animated SVG | [muthuishere/hand-drawn-diagrams](https://github.com/muthuishere/hand-drawn-diagrams) |
| Live canvas / MCP | An Excalidraw MCP server, not this skill |
| Source they can diff in git | Mermaid (or the Excalidraw JSON skills above) |
| Precise architecture with real payloads on the canvas | Cole’s “evidence artifacts” path |

If they ask for Excalidraw source, say this skill only makes PNGs, then either generate Mermaid or tell them which skill to install. Do not invent `.excalidraw` JSON here.

## What “real value” means here

1. **Legible type.** Image models smear long labels. Cap complexity so words survive.
2. **A set, not a hero shot.** Talks need 2–6 figures with the **same legend**.
3. **Classic flowchart grammar.** Green = step, yellow = decision, blue = intermediate. Same grammar on every figure.
4. **Zero setup.** No `uv`, Chromium, Kroki, or API key beyond the agent’s image tool.
5. **Publish metadata.** Filename, one-line teaching point, alt text, optional caption. Authors can paste into a post.

## Distill first

Before drawing, compress the user’s notes into a flowchart:

- One start, one end
- Decisions only where the path actually splits
- Drop decoration, slogans, and duplicate boxes
- If two figures would show the same boxes, keep one

Then list the figure pack (title + job). Skip a figure that is only a bullet list redrawn.

## Complexity limits (hard)

Per figure:

- At most **12 labeled nodes** (including start/end)
- Labels: **1–5 words**, no sentences, no URLs, no JSON blobs
- At most **4 decision diamonds**
- One column of flow; side branches only as YES/NO off a diamond
- No nested diagrams, no tiny footnotes, no logos, no screenshots-in-boxes

If the process is larger, **split into more figures** (happy path vs errors vs setup) instead of packing one image.

## Visual language (locked)

| Shape | Color | Use |
| --- | --- | --- |
| Rounded box | Green | Start, end, main steps |
| Diamond | Yellow | Decisions; label YES/NO on the arrows |
| Rounded box | Light blue | Intermediate or supporting steps |

Wobbly ink, off-white paper, top-to-bottom. Not clean vector. Not dark-mode architecture posters. Not “isomorphism / visual argument” layouts (those belong to Cole).

Every figure in a pack uses this same legend. Do not invent a new palette mid-set.

## Generate the pack

Default: if the request implies more than one flow, generate the full set in **one turn**.

1. List figures (title + job).
2. One image call per figure, **in parallel**. Same style prefix. Distinct filenames (`checkout-happy.png`, `checkout-refund.png`).
3. Aspect **3:4**. Use **16:9** only when the user needs a wide slide and the graph is a short sequence, not a deep tree.
4. Cap **6** figures per turn. Say so if more remain.
5. After they land: inventory table (filename, what it teaches, alt text, caption).

One image call = one flowchart. Never two flows in one PNG.

Single relationship → one call, full node list in the prompt, 3:4.

## Image prompt rules

- Prefix from `references/prompt-template.md`, then title, then every node (shape, color, **exact** label), then every arrow including YES/NO.
- Never write “etc.” or “similar boxes.”
- Say: large hand-lettered labels, high contrast, no microscopic text, generous gaps so arrows do not cover words.
- Attach `assets/reference-flowchart.png` as a reference when the tool supports it.
- Do not put code, JSON, or table data in the drawing. Those belong in the caption, not the pixels.

## After generation

- Do not paste the image again as markdown if the client already shows it.
- Give the inventory. Offer Mermaid only if they asked for source.
- If a figure’s labels look unreadable, regenerate **that** figure with fewer nodes and shorter words. Do not regenerate the whole pack unless the legend drifted.

## Version

1.1.0 — positioned as PNG figure packs, not Excalidraw.
