---
title: "Obsidian plugin audit before moving to a Space"
niv:
  version: 1
  icon: ph:puzzle-piece:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-obsidian-move.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Obsidian plugin audit before moving to a Space"
---

> [!tip] How to use this note (delete this box)
> Before the move, list every plugin and Obsidian feature your team relies on, what it does for you, and what you'll do instead. Niv runs none of Obsidian's plugins.
> **Done when:** every plugin the team uses has a line, and each line has an answer in the last column.
> **Common mistake:** listing plugins nobody uses. Ask what each one does for the team, not what's installed.

# Plugin and feature audit

Plugins, themes and settings live in `.obsidian`, which stays on each computer. In the Space, everyone sees the notes, not the plugins.

| Plugin or feature | What it does for us | What happens in Niv | What we'll do instead |
|---|---|---|---|
| Dataview | [Example: lists active clients] | The query shows as a code block. The text of the note stays. | [Example: a list of links by hand, or keep using it in Obsidian] |
| Canvas | [what for] | Niv lists `.canvas` files but doesn't open them. They stay on your computer until someone turns on file sync. | [what] |
| Bases | [what for] | Niv lists `.base` files but doesn't open them. | [what] |
| Templates | [what for] | Niv reads Obsidian's templates folder setting and uses the same folder. | Nothing to change. |
| Daily notes | [what for] | Niv reads Obsidian's daily notes settings when you set up your daily note. | Nothing to change. |
| Properties (your own keys, such as `status`) | [what for] | They stay in the file. Niv's Properties panel doesn't show them. | [what] |
| [plugin] | [what for] | Doesn't run in Niv. | [what] |

## The answer

Is there a plugin the team can't work without?

- **No:** go on with the [[Migration checklist]].
- **Yes, for one person:** that person can keep writing in Obsidian on the same folder. See [[What changes for each teammate]].
- **Yes, for everyone:** the move may not fit yet. Write down which plugin and why, and check again later.
