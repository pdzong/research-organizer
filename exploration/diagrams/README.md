# Diagrams

Rendered diagrams that cards embed with a `diagram` block:

````markdown
```diagram
{"name": "looped-transformers-mechanism",
 "title": "Shown as alt text and link label",
 "caption": "One line under the figure (Markdown allowed)."}
```
````

Each diagram `<name>` has four committed files:

- `<name>.json`: the source, an [Archify](https://github.com/tt-a1i/archify)
  candidate. Edit this, never the outputs.
- `<name>.html`: the interactive page (click a box for its explanation).
- `<name>.light.svg`, `<name>.dark.svg`: stills for the viewer. `build.py`
  strips their animations when it copies them into `viewer/site/diagrams/`.

The card stays the source of truth: every node and arrow must state something
the card already says, with the same sources.

## Tool

Archify v3.3.4, installed from the release zip into `.claude/skills/archify`
(not committed; reinstall from
https://github.com/tt-a1i/archify/releases/tag/v3.3.4). Requires Node 18+ and
Chrome. Set `ARCHIFY_UPDATE_CHECK_DISABLED=1` to keep the pinned version quiet.

## Regenerate (from the exploration folder)

```bash
A=.claude/skills/archify/bin
node $A/archify.mjs finalize <type> diagrams/<name>.json diagrams/<name>.html \
  --quality showcase --out-dir diagrams/.receipts/<name> --json
rm -f diagrams/<name>.light.svg diagrams/<name>.dark.svg   # export never overwrites
node $A/export-svg.mjs diagrams/<name>.html diagrams/<name>.light.svg light
node $A/export-svg.mjs diagrams/<name>.html diagrams/<name>.dark.svg dark
py viewer/build.py
```

Notes from the pilot:

- `architecture` and `dataflow` suit mechanisms and lineage graphs.
- `timeline` does not suit lineage: its axis is a clock (times of day), not
  years.
- Its node types are software roles (backend, database...). Rename them per
  diagram with `meta.legend.entries`.

## Concept map

`concept-map.json` is the home-page map: one box per card, grouped by theme,
with an arrow only for links a card states in a sentence. Box positions are
set by hand (`pos`), because automatic layout crossed 9 arrows. After
re-rendering, `build.py` reads each box's position from the SVG and lays a
link to the card over it, and it warns when the map has drifted from the
cards.
