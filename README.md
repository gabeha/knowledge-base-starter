# 🧠 Knowledge Base Starter

A domain-organized **personal knowledge vault** — plain Markdown + `[[wikilinks]]`, driven by [Claude Code](https://claude.com/claude-code) skills. Open it in [Obsidian](https://obsidian.md), VS Code, or any editor.

The idea: you capture loosely in daily notes; two Claude Code skills do the structuring. One grows an **objective Library** (what the field knows), the other grows your **Workbench** (what *you* think). Everything is linked, so a graph of your understanding builds itself.

```
Home.md                ← your launcher (open this first)
🗺️ Maps/               navigation — ONE FOLDER PER DOMAIN, each with a <Domain>.md hub
✍️ Workbench/          YOURS — daily notes, Insights (your voice), reading queue
📚 Library/            REFERENCE — objective notes: Sources · Concepts · People · Orgs (shared across domains)
🚀 Projects/           project hubs
_inbox/ · _archive/ · _templates/   ← infra
```

## The two pipelines (run from Claude Code)

| You do | Command | Result |
|---|---|---|
| Jot anything (phone or desktop) | type in **today's daily note** | raw capture |
| Make sense of your notes | **`/distill`** | harvests daily notes → **Insights** in your voice, updates the Library, links everything |
| Pull in a source (paper, article, file) | **`/ingest`** | objective **Source** note (+ auto-attributed People/Orgs) |
| Think an idea through (Socratic, no answers) | **`/consolidate`** | helps you firm up a loose idea by asking questions |

**The one habit:** live in today's daily note. `/distill` and `/ingest` turn it into structure.

## Quickstart

1. **Open** the folder as an Obsidian vault (or open in VS Code). See [SETUP.md](SETUP.md) for the full walkthrough (plugins, phone capture via git, conventions).
2. **Install the Dataview plugin** (Settings → Community plugins → Browse). It lights up the live tables in [Home.md](Home.md) and the MOCs.
3. **Open [Home.md](Home.md)** and pin it — that's your launcher.
4. **Have a look at the worked example** (the `Example-Domain` and the 🧪 sample notes) to see how the layers connect, then delete it (below) and make it yours.
5. **Start your first domain:** `mkdir "🗺️ Maps/<Your-Domain>"`, copy `_templates/domain-hub.md` into it, tag new notes with that `domain:`. The recipe is in [SETUP.md](SETUP.md).

## Clearing the worked example

Every sample note is marked with an `example: true` frontmatter line and a `> [!example] 🧪 Sample note` callout at the top. To wipe them all and start clean (the `^example:` anchor matches only the frontmatter line, so this README is safe):

```bash
# preview what will go
grep -rlE '^example: true' . --include='*.md'
# then delete them, plus the now-empty example domain folder
grep -rlE '^example: true' . --include='*.md' | tr '\n' '\0' | xargs -0 rm
rm -rf "🗺️ Maps/Example-Domain"
```

(Or just ask Claude Code: *"delete the example notes"*.)

## What's a "domain"?

Knowledge splits on **two independent axes**, which live in different places:

- **Type** (source / concept / person / org) → lives in `📚 Library/`, **shared across every domain** — never forked.
- **Domain** (your topic areas) → lives in `🗺️ Maps/`, **one self-contained folder per domain**, each with a `<Domain>.md` hub.

So **adding a domain = drop a folder under `Maps/`, add a hub, tag notes `domain: x`.** The Library absorbs its sources/people/concepts; nothing reshuffles.

---
Built as a starting base — fork it, gut the example, and grow your own. Full conventions in [SETUP.md](SETUP.md).
