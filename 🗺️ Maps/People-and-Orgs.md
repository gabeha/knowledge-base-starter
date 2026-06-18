---
title: "People & Orgs (Actors) — MOC"
type: moc
tags: [moc, people, orgs, actors]
---

# People & Orgs 👥🏢

> [!abstract] What this is
> The **actors layer**, shared across every domain. Every source note links its authors (`authors:`) and publisher (`org:`) as `[[wikilinks]]`, so each person or org note's **backlinks panel = everything by/from them**. Use this to follow a thinker or an institution across the whole vault.

> [!tip] How to "pull all content by X"
> Open the person/org note → open the **backlinks** pane (right sidebar, or ⌥⌘-click the title). That list is every source attributed to them. The local graph (the orbit icon) shows the same visually.

## Key organizations
- [[Farrar, Straus and Giroux]] *(publisher — sample)*

## People to know
- [[Daniel Kahneman]] *(sample)*

## Live views (need the Dataview plugin)
````dataview
TABLE role AS "Role", org AS "Org" FROM "📚 Library/People" SORT file.name ASC
````
````dataview
TABLE kind AS "Type", length(file.inlinks) AS "# links in" FROM "📚 Library/Orgs" SORT length(file.inlinks) DESC
````
> Without Dataview these render as code blocks — install it (Settings → Community plugins) to get live tables. Until then, use the backlinks panel.

## Conventions
- **People** live in `📚 Library/People/` (`type: person`, `org:` link, `role:`, `met:` for networking). **Orgs** in `📚 Library/Orgs/` (`type: org`, `kind:`).
- This index is cross-domain — it sits at the `🗺️ Maps/` root, not inside any one domain folder.

## Related
- [[Home]] · [[Example-Domain]]
