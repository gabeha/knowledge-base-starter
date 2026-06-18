---
name: ingest
description: Process new material dropped in _inbox/ (files + links.md) into the vault — extract, write a templated Source note in the Library, link concepts, ALWAYS attribute authors/orgs (creating/updating People & Orgs notes), set the domain, surface on MOCs, then archive the originals. Triggers on "/ingest", "process the inbox", "ingest these", "add this to the vault".
---

# Ingest new material into the vault

You maintain a domain-organized Obsidian PKM vault at the project root. `/ingest` grows the **objective Library** (what the world knows). Process everything pending in `_inbox/` into well-linked Source notes and archive the originals. **Match existing conventions exactly** — read a couple of existing notes plus `_templates/source-note.md` first if unsure.

> Folder map (note the emoji prefixes; quote paths in bash): `📚 Library/Sources/{Web,Slides,Readings}/` · `📚 Library/Concepts/` · `📚 Library/People/` · `📚 Library/Orgs/` · `🗺️ Maps/<Domain>/` · `🚀 Projects/`.

## 0. Setup
- Today's date: `date +%F` (for `added` and `_archive/<DATE>/`).
- Pending **files**: everything under `_inbox/` (recursively, incl. `_inbox/clips/`) except `README.md` and `links.md`. **Clips** (`_inbox/clips/*.md`) are Obsidian Web Clipper saves — already-extracted article markdown with metadata; treat the file content as the source text (no fetch needed, even for paywalled sites).
- Pending **links**: lines under `## Pending` in `_inbox/links.md` (ignore the comment examples).
- If `args` named a specific file/URL, do just that. If nothing pending, say so and stop.

## 1. Extract each item
- **PDF** → `pdftotext -layout "<file>" -`. Long PDFs: read TOC/first pages, then `grep` key sections.
- **PPTX/DOCX** → unzip & pull XML text (pptx: `ppt/slides/slideN.xml` `<a:t>`; docx: `word/document.xml` `<w:t>`).
- **Images** (`.png/.jpg`) → Read tool. **`.md/.txt`** → Read directly.
- **Links** → WebFetch (re-call on cross-host redirects; WebSearch if blocked). Many links → fan out parallel Agent calls.
- **Paywalled sources:** WebFetch will only get the paywall, and we **don't use bypass services**. If the user is a subscriber, expect the *content* to arrive as **pasted text, an Obsidian Web Clipper note, or a saved PDF** (from their logged-in session). Build the Source note from that; keep the original `url:` for provenance. If a paywalled link arrives with **no** accompanying text/PDF, don't fetch-and-guess — ask the user to paste the text or clip it.

## 2. Write a Source note
- Destination by type: web → `📚 Library/Sources/Web/`; slides → `📚 Library/Sources/Slides/`; report/paper → `📚 Library/Sources/Readings/`. Filename = kebab-case title.
- Use `_templates/source-note.md`. Fill all sections substantively (TL;DR · Key claims · Key concepts · Notable data · Relevance · Critiques · Related).
- Frontmatter: set `added: <DATE>`, `domain:` (infer from the material; ask if genuinely unclear), and provenance — dropped files get `source_file` + `archived_path: "_archive/<DATE>/<file>"`; links set `url:`.
- News/opinion articles → `type: source/clipping` (lighter; keeps the graph clean).
- **Concepts:** kebab-case `[[wikilinks]]`. REUSE existing names — `ls "📚 Library/Concepts/"` first. New load-bearing concept → also create the atomic note there.

## 3. Update the entity layer (people & orgs) — ALWAYS, NOT OPTIONAL
Every source MUST be attributed, and every author/org MUST have an entity note. No source ships with empty `authors`+`org`; no `[[Person]]`/`[[Org]]` link left dangling.
1. **Attribute in frontmatter** as link-lists: `authors: ["[[Jane Doe]]"]`, `org: ["[[Some Org]]"]`. Split bylines into people; publisher/venue → `org`. Big multi-author papers: link lead authors, name the rest in the body.
2. **For every person/org**, `ls "📚 Library/People/"` and `ls "📚 Library/Orgs/"`, then:
   - **Exists** → reuse its EXACT canonical filename (no duplicate spellings). **Update it** with anything new you learned.
   - **Missing** → CREATE from `_templates/person-note.md` / `_templates/org-note.md` with a one-line *verified* description, `domain:`, and a `## Sources` line (person: `role` + `org:` link + `met: false`; org: `kind`). Create the person's affiliation org note too if new.
3. **NO FABRICATION:** only web-verifiable facts; else keep light + `> [!warning] Unverified — confirm later.`

## 4. Surface on the right MOC(s)
- Add a one-line link under "Sources in this vault" (or equivalent) on the most relevant MOC in `🗺️ Maps/<Domain>/`, and any project hub in `🚀 Projects/` it relates to.

## 5. Archive the original
- **Files:** `mkdir -p "_archive/<DATE>"` and `mv` the original from `_inbox/` in. Never delete.
- **Links:** remove processed lines from `## Pending` in `_inbox/links.md`; append to `_archive/ingested-links.md`: `<DATE> · [[source-note]] · <url>`.

## 6. Report
List: new Source notes (+ MOC home), new Concepts, **every person/org created or updated**, what archived where. Flag skips, unverified entities, or guessed attributions. Run the link-integrity check; confirm no author/org link is broken.

## Guardrails
- **Never leave a source unattributed** — `authors`/`org` + their entity notes are required every time.
- Set `domain:` on every note. Reuse canonical entity names; don't duplicate (`ls` first).
- One note per source; if it already exists, update rather than duplicate.
- If type/author/placement is genuinely ambiguous, ask rather than guess.
- Keep `_inbox/README.md` and `_inbox/links.md` in place (only edit `links.md`'s Pending section).
- For *your own* thoughts/takes, that's `/distill`, not this skill — but if a daily note pairs a link with commentary, `/distill` will call this skill for the objective layer.
