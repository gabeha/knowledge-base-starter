---
name: distill
description: Harvest the user's daily notes (or an ad-hoc thought/article) into structured Insight notes in their own voice — triage jots, a light Socratic sharpening pass, draft Insights, update the Library, and link everything. The Workbench counterpart to /ingest. Triggers on "/distill", "distill my notes", "harvest my daily notes", "make sense of these notes", "distill this".
---

# Distill my thinking into Insights

This is the **Workbench** pipeline: it grows *what I know* (my voice) from loose capture, mirroring how `/ingest` grows the objective Library. Medium intensity — sort and a few sharpening questions, then draft. Don't run a long interrogation; the user wants this fast.

> Folders (quote in bash): daily notes `✍️ Workbench/Daily/` · insights `✍️ Workbench/Insights/` · library `📚 Library/{Sources,Concepts,People,Orgs}/` · maps `🗺️ Maps/`.

## 0. Gather input
- **Default:** the unharvested daily notes — `grep -rL 'distilled: true' "✍️ Workbench/Daily/"` (or notes with `distilled: false`), most recent first. Read them.
- **Ad-hoc:** if `args` is a thought, paste, or link, distill that instead (still file the outputs the same way).
- If nothing to distill, say so and stop.

## 1. Triage every jot
Read each bullet/line and sort it:
- 🗑️ **ephemeral** (logistics, mood, todo) → leave it in the daily note, ignore.
- 🔗 **a link + reaction** (read/clipping) → the link goes to `/ingest` (objective Source note, `type: source/clipping` for news); the reaction is a candidate Insight (step 3).
- 📚 **a fact about the world** (not the user's opinion) → update/create the relevant Concept or Source in the Library (call `/ingest` conventions; reuse existing notes).
- 💡 **a genuine take / question / connection** (the user's own thinking) → becomes an **Insight** (step 3).
Show the user the triage briefly before drafting.

## 2. Pull in any sources first
For each 🔗 link/file: run the `/ingest` routine to create the objective Source note (+ People/Orgs, `domain:`), so the Insight has something to anchor to. (Reuse `/ingest`; don't duplicate an existing source.)
- **Paywalled link:** don't fetch it (you'll only get the paywall, and we don't use bypass tools). If the daily note pairs the link with **pasted article text / a clipped note / a PDF**, build the Source note from that. If there's only a bare paywalled link, still capture the user's *reaction* as the Insight, leave the Source note as a stub with the URL, and note that the full text is needed to flesh it out.

## 3. Sharpen, then draft Insights (medium Socratic)
For each 💡 take, ask **1–3 sharpening questions max** — pick from: *What do you actually mean? What's it in tension with? What changed your mind? How confident, and what would change it?* Then write an Insight to `✍️ Workbench/Insights/<kebab-claim>.md` from `_templates/insight-note.md`:
- `status: 🌱 seedling`, `confidence:` from their answer, `created`/`updated: <today>` (`date +%F`), `domain:`.
- Body in **their voice** (first person, their words — not encyclopedic).
- **Anchor it:** link the Sources/Concepts/People/MOCs it rests on (`[[wikilinks]]`); reuse existing names (`ls` the Library first). Add the reciprocal link from the relevant MOC or Concept if it's a strong fit.
- Merge, don't duplicate: if an Insight on this claim exists, deepen it and bump `status`/`updated` instead of making a new one.

## 4. Update the Library for facts
For each 📚 fact, create/extend the Concept or Source note (objective voice, `domain:`), so one ritual keeps both halves current. Attribute authors/orgs per `/ingest` rules.

## 5. Close the loop on the daily notes
For every harvested line, mark it processed in the daily note: append `✅ → [[insight-or-source]]`. Set the daily note frontmatter `distilled: true`. Never double-harvest.

## 6. Report
List: Insights created/grown (with maturity), Sources ingested, Library updates, which daily notes were marked `distilled`. Note any take you left as a seedling needing more thought, and suggest 1–2 seedlings worth `/consolidate`-ing to grow (the Socratic thinking-partner skill — it questions a seedling into a firmer Insight).

## Guardrails
- Insights are the user's **subjective voice**; keep them out of the objective Library (Concepts/Sources stay encyclopedic). The Insight *links to* the evidence, doesn't replace it.
- Medium intensity: a few questions, then write. Don't stall in Q&A.
- NO FABRICATION when ingesting sources (verify authors/orgs or flag `Unverified`).
- Reuse canonical concept/people/org names; `ls` before creating.
- Set `domain:` on everything you create.
