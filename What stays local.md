---
title: "What stays local before connecting a vault to a Space"
niv:
  version: 1
  icon: ph:lock-simple:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-obsidian-move.png
  properties:
    - id: title
      label: Title
      type: text
      value: "What stays local before connecting a vault to a Space"
---

> [!tip] How to use this note (delete this box)
> Fill this in before you connect the vault. When a vault with notes joins a new Space, every Markdown note goes up at once, for everyone, with no review.
> **Done when:** every folder in the vault has a line, and everything the team shouldn't see has been moved out or marked local only.
> **Common mistake:** doing it after connecting. Once a note is in the Space, Niv can't make it local only.

# What stays local

Vault: [name]
Filled in by: [name], on [date]

## Notes and folders

| Folder or note | Team should see it? | What we do |
|---|---|---|
| [Example: `Journal/`] | No | Move it out of the vault |
| [Example: `Clients/`] | Yes | Nothing |
| [Example: `Drafts/salaries.md`] | No | Right-click → **Keep local only** |
| [folder or note] | [yes or no] | [move out / Keep local only / Keep folder local only / nothing] |

- **Moving it out** is the safest: it leaves the folder completely.
- **Keep local only** (a note) and **Keep folder local only** (a folder) keep it in the folder, on your computer, and out of the Space. The list is kept on your computer only, so each person marks their own.

## Attachments the team needs

Images, PDFs, `.canvas` files and other attachments don't go up by default. They stay on your computer until an owner or editor turns on file sync. Until then, teammates see the notes without them.

| Folder | Has images or files the team needs? | Turn on file sync? |
|---|---|---|
| [Example: `Clients/`] | [Example: logos and photos] | Yes: right-click the folder → **Sync this folder's files…** |
| [folder] | [what] | [yes or no] |

To turn it on for everything: right-click an empty spot in the sidebar → **Sync all files in this Space…**.

## Never goes

`.obsidian`, and every other folder whose name starts with a dot. Your plugins, themes and settings stay on your computer.
