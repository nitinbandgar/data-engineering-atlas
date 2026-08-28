# Data Engineering Atlas

A first-principles, interactive map of enterprise data engineering and management —
built for the people who fund it as much as the people who build it.

**Live artifact:** https://claude.ai/code/artifact/a3e0625c-477b-4c05-9d2b-38799cbf480f

## What it is

A single self-contained HTML page (no build step, no dependencies) that explains the
whole practice of data engineering across **twelve stages**, grouped into four arcs:

| Arc | Stages |
|---|---|
| Capture | 00 Purpose & Data Products · 01 Sources & Ingestion · 02 Storage Foundations |
| Refine & trust | 03 Modelling & Transformation · 04 Metadata, Catalog & Lineage · 05 Quality & Observability · 06 Governance, Security & Privacy |
| Meaning | 07 Semantic Layer · 08 Ontology & Knowledge Graph |
| Use & run | 09 Serving & Consumption · 10 AI & Agent Readiness · 11 Operating Model & Economics |

Every stage carries the same structure:

- **What it is** in plain English, and **why the stage has to exist** from first principles
- A clickable **five-level maturity ladder** — what "best in class" actually means for that stage
- **Diagnostic symptoms** — how to tell you are behind, without needing to be technical
- **What it means for AI and agents** — on every stage, not just the AI one
- A collapsible **technical layer** for practitioners
- **Tooling** with where each option helps, where it hurts, and an opinionated read

Plus three cross-cutting sections:

- **Stacks compared** — a 12-stage × 7-stack coverage matrix (Databricks, Snowflake,
  Microsoft Fabric/Azure, AWS, Google Cloud, Palantir Foundry, composable open source)
  with cost shape, lock-in, and a recommendation per enterprise archetype
- **Maturity check** — score all twelve stages, get a profile against a target of 4 and
  your three biggest gaps with the next concrete step for each
- **Glossary** — 27 terms, defined plainly, with a live filter

## Audience

Two-speed by design. The surface layer reads as a business explainer for executives and
transformation leads; the "technical layer" drill-downs go deep enough to stay credible
with data architects and engineers.

## Running it

Open `atlas.html` in any browser. That is the entire deployment story — the page has no
dependencies beyond Google Fonts, and degrades to system fonts without them.

## Design notes

Technical-drawing identity: prussian ink on cool vellum in light mode, inverting to a
blueprint ground in dark mode (follows the OS, with a manual toggle). Type is two-speed
to match the content — Archivo for headings and machinery, Newsreader for plain-English
prose, IBM Plex Mono for labels and data. The left rail is the pipeline itself, so the
navigation encodes the process rather than decorating it.

## Editing

`atlas.html` is one file, in three parts:

1. **Tokens and CSS** (top) — the palette is defined once as CSS custom properties, in
   three theme states: `:root` (light), `prefers-color-scheme: dark`, and
   `[data-theme="dark"]`. Change a colour in all three or in none.
2. **Content data** (`STAGES`, `STACKS`, `ARCHETYPES`, `GLOSSARY`, `PRINCIPLES`) — all
   copy lives in these JavaScript objects. Adding a stage, a tool or a glossary term is
   a data edit, not a markup edit.
3. **Render functions** — plain vanilla JS, no framework, no build.

## Status

v3 — twelve stages, an end-to-end narrative, guided entry paths and cost bands.

**v2 added:**

- **Collapsible stage rail.** Hide the left navigation for a full-width read; the choice
  persists across visits. On mobile it stays a drawer.
- **An interactive figure per stage.** Three reusable renderers drive all twelve:
  a *switcher* (tabbed panels with comparison bars, data tables or specs), a *pipeline*
  (the same rows of data transforming layer by layer) and a *graph* (clickable node-link
  diagrams for lineage and the ontology).
- **Side-by-side tooling.** Options are compared as aligned columns rather than stacked
  accordions, so "where it helps / where it hurts / our read" reads across in one glance.
- **"What great actually looks like"** — a foldable worked example on every stage, all
  following one fictional company (Meridian Retail), with the artefacts they would really
  have: data contracts, policy-as-code, metric definitions, agent manifests, scorecards.

**v3 added:**

- **The Meridian story** — one storm, one morning, traced through all twelve stages in
  sequence. A single toggle replays the same twelve moments as they happen *with* the
  foundations in place and *without* them, ending in the same decision made at 08:58
  versus 14:20 on the wrong data.
- **Guided entry paths.** Four situations ("starting from scratch", "our AI pilot is not
  trustworthy", "choosing a platform", "nobody trusts our data") each suggest an order
  through five stages, plus what to deliberately leave alone for now.
- **Shareable maturity profiles.** Scores encode into the URL fragment, so a profile can
  be sent to a colleague. Nothing is stored on a server and nothing is transmitted.
- **Indicative cost bands** per stage — technology run-rate, team commitment, what drives
  the cost, and the cost nobody budgets for, against one stated reference company.

Possible next steps: deep-dive sub-pages behind the technical layers, and a printable or
exportable maturity result for workshop use.

## GitHub Pages

The atlas is served publicly at **https://nitinbandgar.github.io/data-engineering-atlas/**

`index.html` is generated, not hand-edited. `atlas.html` is the single source of truth:
it is also published as a Claude artifact, whose host wraps it in its own
`<!doctype html><head>...<body>` skeleton, so the file must not carry those tags itself.
Served raw by Pages that absence would trigger quirks mode, so `build-pages.sh` wraps the
same content in a proper standards-mode document.

After any change to `atlas.html`:

```bash
./build-pages.sh
```

then commit both files. Never edit `index.html` directly — it is overwritten.
