---
title: "Insights — MOC"
type: moc
tags: [moc, insights, workbench]
---

# 💡 Insights

> [!abstract] What this is
> *What **I** actually think* — my evergreen, voiced learnings, distilled from daily notes and reading. Distinct from the objective Library concepts: those are what the field knows; these are my evolving take, with a confidence and a maturity stage. Created by **`/distill`** as 🌱 seedlings; they grow as I revisit (or run **`/consolidate`** on them).

## Maturity
- 🌱 **seedling** — raw, just distilled, might be wrong.
- 🌿 **budding** — refined, linked, holding up.
- 🌳 **evergreen** — I'd defend it / teach it.

> Grow a seedling by re-reading it, `/consolidate`-ing it, or adding evidence — then bump its `status`.

## All insights (needs Dataview plugin)
````dataview
TABLE status AS "Stage", confidence AS "Confidence", domain AS "Domain", updated AS "Updated"
FROM #insight
SORT status DESC, updated DESC
````
````dataview
LIST FROM #insight WHERE status = "🌱 seedling" SORT created DESC
````
> First table = all my takes by maturity. Second = seedlings worth growing next. Until Dataview is installed, browse the Insights folder or the backlinks here.

## Related
- [[Home]]
