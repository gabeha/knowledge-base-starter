---
title: "Home"
type: home
tags: [home]
---

# 🏠 Home

> [!abstract] What this is
> My personal knowledge vault. Two halves: a clean **📚 Library** of objective reference (what the field knows) and a **✍️ Workbench** where I think (what *I* know). Capture in daily notes → `/distill` into Insights; pull the world in with `/ingest`. Organized by **domain**, so it grows with me.

## 🌐 Domains
- **[[Example-Domain]]** — a worked example (behavioural economics) showing how all the layers connect. *Delete it once you've got the pattern* (see [[README]] / [[SETUP]]).
- _(a new domain = a new folder under `🗺️ Maps/` with its own `<Domain>.md` hub + tag its notes `domain:` — the `📚 Library/` is shared across all of them.)_

## ✍️ Workbench — where I work
- **Daily notes** — capture freely (thoughts, article links + reactions). The Daily Notes plugin opens today's.
- **[[Insights-MOC|Insights]]** — my evergreen, voiced learnings (🌱 seedling → 🌿 budding → 🌳 evergreen).
- **[[Reading-Queue]]** — what I want to read next.

## 🔄 How the vault runs
| Ritual | Command | Does |
|---|---|---|
| Capture | _(just type in today's daily note)_ | thoughts, links, reactions — anytime, phone or desktop |
| Make sense of my notes | **`/distill`** | harvests daily notes → **Insights** (my voice), updates the Library, links everything |
| Pull in a source | **`/ingest`** | a paper/article/file → objective **Source** note (+ People/Orgs) |
| Think an idea through | **`/consolidate`** | Socratic thinking partner — questions a loose idea into a firmer one |

## 🕒 Recently added *(live — needs Dataview)*
*Auto-built from the `added:` date `/ingest` stamps on every Source note — newest first. The running chronology of what's entered the vault; nothing to maintain by hand.*
````dataview
TABLE WITHOUT ID file.link AS "Source", domain AS "Domain", authors AS "By", added AS "Added"
FROM "📚 Library/Sources"
WHERE added
SORT added DESC
LIMIT 30
````
*(Links also keep their own newest-first log in `_archive/ingested-links.md`.)*

## 🗺️ Jump in
- **Maps** — [[Example-Domain]] (domain hub) · [[People-and-Orgs]]
- **Library** — the reference shelves: Sources · Concepts · People · Orgs (you mostly *link into* these, not browse them).
- **Projects** — [[Example-Project]].
- **Setup & conventions** — [[SETUP]] · [[README]].

---
> [!tip] The one habit
> Live in **today's daily note**. Everything else — Insights, Sources, the graph — grows out of `/distill` and `/ingest` reading from it. See [[SETUP]] for the phone-capture (git) setup.
