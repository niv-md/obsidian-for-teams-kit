---
title: "Dataview example: what a plugin looks like in Niv"
niv:
  version: 1
  icon: ph:table:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-obsidian-team-vault.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Dataview example: what a plugin looks like in Niv"
---

> [!note] Example vault (delete this box)
> This note needs the Dataview plugin to show a table, and only Obsidian runs it. In Niv, the query below shows as a code block. The text around it stays.

# Active clients

In Obsidian with Dataview, this is a table of every note in `Clients/` and its status:

```dataview
TABLE status
FROM "Clients"
```

Without the plugin, the same list by hand: [[Clients/Harbor Café|Harbor Café]] (active).
