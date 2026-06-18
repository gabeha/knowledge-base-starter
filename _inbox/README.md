---
title: "Inbox — drop zone"
type: meta
tags: [meta, inbox]
---

# 📥 Inbox

Drop new material here, then run **`/ingest`** (or just tell Claude *"process the inbox"*).

## How to add material
- **Files** — drop them straight into this `_inbox/` folder: `.pdf`, `.pptx`, `.docx`, `.md`, `.txt`, images (`.png/.jpg`), even screenshots.
- **Links & snippets** — paste them into [links.md](links.md) (one per line; a short note after a `—` is welcome but optional).

## What `/ingest` does
For each item it will:
1. Extract the text (PDF/PPTX/DOCX/image) or fetch the URL.
2. Write a source note into the right `Library/Sources/` subfolder using the [template](../_templates/source-note.md), with full provenance in the frontmatter (`added`, `source_file`, `archived_path`).
3. Link the note's concepts (`[[wikilinks]]`, reusing existing names) and surface it on the relevant **MOC**.
4. **Always attribute it**: set `authors:`/`org:` as links and create/update the matching notes in `Library/People/` and `Library/Orgs/` — so the new source shows up in those backlinks too (see [[People-and-Orgs]]).
5. **Archive the original**: files move to `_archive/YYYY-MM-DD/`; processed links move from `links.md` to [`_archive/ingested-links.md`](../_archive/ingested-links.md).
6. Report what was added and which MOCs/concepts/people/orgs changed.

So this folder should always be **empty-ish** = nothing pending. If something's sitting here, it hasn't been processed yet.

> [!tip]
> You can drop a batch and ingest them all at once. For anything ambiguous (unclear source/author, or where it belongs), Claude will ask rather than guess.
