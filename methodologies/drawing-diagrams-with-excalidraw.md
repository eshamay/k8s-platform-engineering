---
title: Drawing diagrams with Excalidraw for ramp-up outputs
type: methodology
status: active
created: 2026-11-28
updated: 2026-11-28
sources: []
aliases: [diagram methodology, figure methodology]
tags: [outputs, diagrams, excalidraw, figures, method]
---

# Drawing diagrams with Excalidraw for ramp-up outputs

> **Audience:** People and agents who add diagrams to documents in `outputs/`.<br>
> **Purpose:** Give a repeatable way to find where a diagram helps, turn the text into a diagram, label it, and publish it so it looks like every other figure.<br>
> **Status:** Active<br>
> **Created:** 2026-11-28<br>
> **As of:** 2026-11-28<br>
> **Companions:** [methodologies/writing-ramp-up-outputs](writing-ramp-up-outputs.md) covers the prose; `bin/figure_gen.py` is the generator; `workflows/inventory-diagram-opportunities.js` and `workflows/draw-figures.js` run the process.<br>

## 1. Purpose

A diagram is the quickest way to give a Kubernetes-fluent reader a picture of a design: which components exist, who talks to whom, in which direction, in which order, and what owns what. The ramp-up documents explain designs in prose, and a figure placed right after the paragraph that describes the design lets the reader check the picture they built in their head. A figure shows structure and never values. It carries no versions, dates, flags, defaults, intervals or release stages, for the same reason the prose does not (see the content filter in the writing methodology).

## 2. The kinds of diagrams wanted

| Kind | What it shows | Typical shape |
|---|---|---|
| Architecture or components | The pieces of a system and how they connect | Boxes in a row or grid, framed regions for clusters, arrows between neighbors |
| Flow | A data or control path with direction | Left to right or top to bottom, arrows labeled with the verb |
| Lifecycle or state sequence | Stages an object or process moves through, exits and loops | A chain of stages with the exits branching off |
| Comparison of designs | How two or more tools or approaches arrange the same responsibilities | Side-by-side panels with the same inner structure, or one row per design mapping a tool to a mechanism to an outcome |
| Layering or ownership | What sits on top of what, who owns whom | Stacked boxes with the owner on top, or an owner box with dependents beneath |

Skip these: lists of configuration values, version or release timelines, passages that are pure argument with no structure to draw, and anything that would need invented components to look complete. A document with ten argumentative paragraphs and one clear architecture gets one figure.

## 3. Reading a document to decide where diagrams go

1. Read the whole document once, then each H2 section again with one question in mind: where does the reader have to hold a structure in their head?
2. Mark passages with several named components in one sentence, words that describe position or direction ("above", "below", "reaches into", "reports back", "connects out"), sequence words ("then", "first", "after"), contrast words ("versus", "differs", "whereas"), and ownership words ("owns", "layer", "parent", "dependent").
3. Pick the paragraph, or the short run of adjacent paragraphs, that completes one description. The figure goes directly after it. It never goes in the middle of an argument or between a claim and its evidence.
4. Keep the count down: usually at most one figure per H2 section, spread across the document, about four to eight per document. When two candidates describe the same idea, keep the one a picture helps most.
5. Skip passages that are lists of values, pure reasoning, or a single actor with nothing to connect.
6. Record every candidate with a slug, the section heading, the kind, one sentence saying what the diagram would show, and the driving text copied verbatim. A person reviews that list and deletes what they do not want before anything is drawn.

## 4. Interpreting the text into a diagram

Draw from the driving text, never from memory. The translation is mechanical enough to follow step by step.

| In the text | In the diagram |
|---|---|
| A noun that is a component or actor | A box; its style follows its role (see the palette) |
| A verb of fetching or reading | A dashed gray `pull` arrow from the reader to the source |
| A verb of writing or commanding | A solid blue `apply` arrow toward the party acted on |
| "connects out to", "reaches back to" | An orange `connect` arrow from the one that initiates |
| "watches", "is notified of" | A dashed purple `watch` arrow toward the watcher |
| "reports status", "writes back" | A green `write` arrow toward the object that holds the result |
| Teardown, deletion | A red `delete` arrow |
| A plain hand-off or data flow | A dark `flow` arrow |
| "inside", "in each cluster", "within" | A frame drawn behind the boxes it contains |
| "then", "after", a numbered sequence | Position left to right or top to bottom in that order |
| "versus", "differs", "while X does Y" | Side-by-side panels with the same inner structure, or one row per design |
| "layers", "sits on top of" | Stacked boxes, owner on top |
| "three clusters", "each cluster" | Three boxes (never more than three; say "each" in a label) |

Rules for the translation: every box and arrow traces to a phrase in the driving text or the same section; if the text does not support a link, do not draw it; the arrowhead points to the party acted on or receiving; label each arrow with the verb in one or two words; and label boxes with nouns, not sentences.

Worked example, from Figure 1.2 in Part 1. The text reads: "GitOps controllers reconcile Git into the Kubernetes API, and domain controllers such as Crossplane or Cluster API reconcile the API into reality. Each layer is level-triggered, and the pitfalls mostly occur at the seams: custom-resource health, pruning, drift against controllers that mutate fields, and credentials." Nouns become boxes (Git repository as `git`, GitOps controllers as `controller`, Kubernetes API as `hub`, domain controllers as `controller`, external reality as `neutral`); the verbs "reconcile ... into" become a `pull` from Git, an `apply` into the API, a `watch` from the API by the domain controllers, and a `reconcile` apply into external reality; the four pitfalls become four `danger` boxes in a row beneath the arrows they sit between. The spec is saved at `outputs/figures/p1-two-layer-loop.spec.json`.

## 5. Uniform figure style

Every figure follows one house style so the set reads as one.

- One canvas of about 1000 pixels wide, up to about 700 tall, white background. The page shows figures about 800 pixels wide, so anything larger shrinks the text.
- Rounded boxes with fixed meanings: `git` yellow (a source of truth), `hub` blue (a control plane, hub, API server of record or external API), `cluster` green dashed (a cluster or namespace region), `controller` purple (an active component), `agent` orange, `store` teal (a data store or object in the API), `danger` red (a failure or hazard), `ok` green (a healthy or finished state), `note` light yellow, `neutral` white, `panel` gray (a large background frame).
- Arrow kinds with fixed colors and dash patterns: `pull` gray dashed, `apply` blue, `connect` orange, `flow` dark, `write` green, `delete` red, `watch` purple dashed.
- Helvetica text. Box labels and arrow labels 15 pixels or larger (arrow labels 14), at most about 14 boxes, two to four words per box with a second line for detail, generous spacing.
- A legend only when more than one arrow kind appears. No title inside the picture: the caption carries it.
- No version, date, flag, default value, interval or release stage anywhere in a figure, and none of the voice-rules banned words.

## 6. Tooling

`bin/figure_gen.py` turns a JSON spec into an Excalidraw file and an SVG that match.

- **Spec:** `slug`, `title`, `alt`, `width`, `height`, `elements`, and an optional `legend`. Elements are `box` (x, y, w, h, label, style), `text` (x, y, text, fs, color) and `arrow` (from, to, kind, label, optional `via` waypoints, `from_side`, `to_side`, `double`). `bin/figure_example.spec.json` is a small worked spec; `python3 -I bin/figure_gen.py --help` documents every field.
- **Command:** `python3 -I bin/figure_gen.py outputs/figures/<slug>.spec.json --out outputs/figures --preview`. It writes `<slug>.excalidraw` and `<slug>.svg` and prints the path of a preview PNG.
- **Checks it makes:** boxes that partly overlap, labels that overflow their box, free text or arrow labels that sit on a box edge, arrows that cross a box that is neither endpoint nor a container, arrows with unknown endpoints, and content outside the canvas. Errors fail the run; warnings are listed. Aim for none of either.
- **Preview:** the preview step wraps the drawing in a square canvas so macOS `qlmanage` renders all of it. Look at the PNG: overlapping text, an arrow through a box, crowded corners and labels sitting on lines show up here and not in the checker.
- **Files per figure** in `outputs/figures/`: `<slug>.spec.json` (the source you edit), `<slug>.excalidraw` (opens at excalidraw.com or in Obsidian for hand edits), and `<slug>.svg` (what the document embeds). Edit the spec and regenerate rather than editing the SVG.

## 7. Labeling figures

- **Title:** sentence case, at most nine words, saying what the picture explains ("Two layers of drift detection"). No number and no trailing period in the stored title.
- **Number:** by order of appearance in the document. A series part uses `Figure <part>.<n>` (Figure 3.2 is the second figure in Part 3); a stand-alone document such as a product guide or a topic uses `Figure <n>`.
- **Caption:** one or two full sentences in the document's timeless voice telling the reader what to look at, on the line after the image, in italics: `*Figure 3.2. Title. Caption sentence.*`
- **Alt text:** one descriptive sentence naming the components and the relationship the picture shows.
- **Lead-in:** a sentence in the prose that refers to the figure by number ("Figure 3.2 shows ..."), unless the paragraph before already does.
- **File stem:** the slug, `<doc-key>-<short-topic>` (`p3-reconcile-exits`), unique across the repository.

## 8. Inserting figures so they publish like the others

1. The three files live in `outputs/figures/`.
2. In the document, directly after the driving paragraph, add the lead-in sentence, the image line `![alt](../figures/<slug>.svg)` and the caption line. The path is relative so GitHub's own markdown view of the document shows the figure too.
3. No further registration is needed. The site build copies every embedded image into the published site under `assets/figures/` and links it with the site base address, and a shared style rule scales figures to the content width.
4. Check: `python3 -I bin/lint_outputs.py <document>`, `python3 -I bin/gh_links.py --check`, `python3 bin/build_site.py --strict`, then a local Jekyll build to confirm each `<img>` points at an existing file. After a push, a figure's address under `/assets/figures/` should return 200 with an SVG content type.

## 9. Process and workflows

1. **Inventory:** `workflows/inventory-diagram-opportunities.js` scans a document read-only and returns candidates with verbatim driving text. Pass `docs` as a list of `{key, label, file}`; the default is Parts 1 to 5. The result is written to a markdown file for review: delete a section to drop a candidate, edit its idea line to steer it.
2. **Draw:** `workflows/draw-figures.js` takes the slugs and, for documents other than the series parts, a `docs` map from slug prefix to `{file, number}`. One agent designs each figure (spec, generator, preview, up to four rounds), an independent agent reviews the rendered picture against the quoted text, and a repair round follows when needed.
3. **Insert:** one agent per document places each figure after its paragraph with the lead-in, image and numbered caption, and renumbers any earlier figures.
4. **Verify and publish:** the checks above, a look at a sample of the rendered figures, then a signed commit and a push, which rebuilds the site.

## 10. Common review findings

Drafts from the first full run failed review for the same few reasons, so check for them before asking for a review: a box style that does not match its role (an API server drawn as a store); alt text in the spec that disagrees with the alt text in the document; legend wording that does not match the arrow labels; a canvas taller or wider than needed; a box labeled with a product setting instead of a concept; a missing label on an arrow; a dashed `cluster` frame wrapped around things that are not in a cluster; an arrow that implies a mechanism the text does not state; and a banned word in a label ("gates", used as a verb).
