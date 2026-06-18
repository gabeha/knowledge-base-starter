---
title: "Setup & Conventions"
type: guide
tags: [meta, setup]
---

# 📂 Using & running this vault

A general personal-knowledge vault (plain Markdown + `[[wikilinks]]`), organized by **domain**, with two halves: an objective **Library** and your own **Workbench**. Works in Obsidian, VS Code, or any editor. The structuring is done by three Claude Code skills (`/ingest`, `/distill`, `/consolidate`).

## 1. Open it
1. **[Obsidian](https://obsidian.md)** (free) → `Open folder as vault` → point it at this folder.
2. Open [[Home]], pin it — your launcher. Open **Graph view**: nodes are colored by section (📚 Library = blue, ✍️ Workbench = green, 🗺️ Maps = purple, 🚀 Projects = orange), so the structure is visible at a glance.

## 2. The structure
```
Home.md                ← cross-domain launcher
🗺️ Maps/               navigation — ONE FOLDER PER DOMAIN
   Example-Domain/         ← a worked example (delete once you get the pattern)
      Example-Domain.md       ← hub (start here for the field)
   People-and-Orgs.md      ← cross-domain maps live at Maps root
✍️ Workbench/          YOURS — the living half
   Daily/    ← daily notes (capture everything here)
   Insights/ ← your voiced learnings (🌱→🌿→🌳), via /distill
   Reading/  ← Reading-Queue
📚 Library/            REFERENCE — objective, agent-written, stays clean
   Sources/ (Web·Slides·Readings) · Concepts/ · People/ · Orgs/
🚀 Projects/           project hubs
_inbox/ · _archive/ · _templates/   ← infra
```
**The sidebar tells the story:** *my maps → my workbench → the library → my projects.* You live in **Workbench** and **Maps**; the **Library** is what you link *into*.

> [!important] How it scales to more domains (two axes)
> Knowledge is split on two independent axes that live in different places:
> - **Type** (source/concept/person/org) → `📚 Library/`, **shared across all domains** — never forked. Domains are separated *inside* the Library by the `domain:` property (+ graph color + Dataview filters).
> - **Domain** (your topic areas) → `🗺️ Maps/`, **one self-contained folder per domain**, each with a `<Domain>.md` hub.
>
> **Adding a domain = drop a folder under `Maps/`, add a `<Domain>.md` hub, and tag new notes `domain: x`.** The Library absorbs its sources/people/concepts; nothing reshuffles. Cross-domain maps (e.g. [[People-and-Orgs]]) stay at `Maps/` root.

### Recipe: adding a domain
1. `mkdir "🗺️ Maps/<Domain>"`.
2. Create `<Domain>/<Domain>.md` from **`_templates/domain-hub.md`** (set `domain:` slug). This hub is the **only required element**.
3. As notes arrive, tag them `domain: <slug>` and `/ingest`/`/distill` into the shared `📚 Library/` as usual.
4. Organize the domain's **sub-areas in its own words** — flat MOCs in the folder, or a subfolder if there are many. The hub + the two axes are the only contract; don't force one domain's shape onto another.

## 3. How the vault runs (the pipelines)
| You do | Command | Result |
|---|---|---|
| Jot anything (phone/desktop) | type in **today's daily note** | raw capture — thoughts, links, reactions |
| Make sense of it | **`/distill`** | harvests daily notes → **Insights** (your voice), updates Library, links all, marks lines done |
| Pull in a source | **`/ingest`** | paper/article/file → objective **Source** note (+ People/Orgs) |
| Article **+ your take** | link + thoughts in a daily note → **`/distill`** | ingests the source *and* distills your take, linked |
| Think an idea through | **`/consolidate`** | Socratic partner — questions a loose idea into a firmer Insight |

**The one habit:** live in the daily note. `/distill` and `/ingest` (run from Claude Code) do the structuring.

## 4. Plugins
- **Dataview** *(do this first)* — Settings → Community plugins → Browse → install + enable. Lights up the live tables in [[Home]], [[Insights-MOC]], and [[People-and-Orgs]].
- Core (already configured): Graph, Backlinks, Outgoing links, Tags, Templates (folder = `_templates/`), **Daily notes** (configured → `✍️ Workbench/Daily/`, template `_templates/daily-note`).
- Optional: **Obsidian Git** (for phone capture, below), Templater, Excalidraw, Iconize (folder icons), Omnisearch.

## 5. 📱 Phone capture (free, via git — async)
Goal: jot into the daily note from your phone; process at your desk later.

1. Push this repo to GitHub (your own private repo).
2. iPhone/Android → install **Obsidian** (free).
3. Install the **Obsidian Git** community plugin. In its settings, **clone** your repo into a new vault, authenticating with a **GitHub Personal Access Token** (github.com → Settings → Developer settings → Fine-grained PAT, repo read/write).
4. Set Obsidian Git to **auto-pull on start** and **auto-commit+push** every few minutes (or tap sync).
5. Capture on the go: open today's daily note, jot. It pushes to GitHub.
6. At your desk: `git pull` (or ask Claude Code to), then run **`/distill`**.

**Clipping articles on mobile:** use the **Obsidian Web Clipper** browser extension → it lands markdown in `_inbox/clips/` exactly like desktop; or select-copy the text into today's daily note (paste + a line of reaction) → `/distill`. For a quick read, just drop the link + your takeaway in the daily note — your *reaction* is what matters for `/distill`.

## 6. Conventions
- **Library = objective** (what the field knows); **Insights = your voice** (what *you* think, with `status:` 🌱/🌿/🌳 + `confidence:`). Don't blur them — Insights *link to* Library evidence.
- Every source is **attributed** (`authors:`/`org:` as links → People/Orgs notes); every note has a `domain:`.
- Templates live in `_templates/` (`source-note`, `insight-note`, `daily-note`, `person-note`, `org-note`, `domain-hub`).
- **Unresolved `[[links]]`** (faint graph nodes) are intentional — your "write this next" list.

## 7. Sample Dataview queries
````
```dataview
TABLE status, confidence, updated FROM #insight SORT updated DESC
```
````
````
```dataview
TABLE authors, published FROM "📚 Library/Sources" WHERE status = "unread"
```
````

## Related
- [[Home]] · [[README]] · [[Example-Domain]]
