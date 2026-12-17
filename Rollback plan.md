---
title: "Rollback plan: go back from a Space to Obsidian"
niv:
  version: 1
  icon: ph:arrow-counter-clockwise:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-obsidian-after-move.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Rollback plan: go back from a Space to Obsidian"
---

> [!tip] How to use this note (delete this box)
> How to go back to working in Obsidian alone. Read it before the move too, so you know nothing is locked in.
> **Done when:** the steps before you choose are ticked, you chose one of the three options, and every person has their notes in a folder Obsidian opens.
> **Common mistake:** deleting notes inside a connected folder to clean up. That can delete them for everyone. Unbind first.

# Rollback plan

Your notes are Markdown files on every computer, so Obsidian opens them again at any time. What needs care is the order.

## Before you choose: do these while the Space still opens

- [ ] **Replace the images added in Niv.** In the file, each one is an encrypted link. Export or replace them now. Deleting the Space erases them from Niv's servers.
- [ ] **Export your databases,** if you made any. They have no copy in the folder.
- [ ] **Check that every note has arrived** on the computer you'll keep. Niv can only leave on disk what had already arrived.
- [ ] Write down why you're going back, in [[One-week review]].

## Then choose one

All three are in **Settings › Space**. In all three, the Markdown files stay on disk.

| Option | Who | What happens |
|---|---|---|
| **Unbind**, under Space binding | Anyone, on their own computer | This folder stops syncing. You're still in the Space. |
| **Leave this Space**, under Danger zone (**Leave…**) | Anyone except the only owner (make someone else an owner first) or the only member | You lose the Space on every device. What you wrote stays in it. |
| **Delete this Space**, under Danger zone (**Delete Space…**) | Owners, by typing its name | The Space is erased from Niv for everyone, with its published pages. It can't be undone. The files stay in each person's own folder. |

- **One person goes back, the team stays:** that person chooses **Unbind** or **Leave this Space**.
- **The whole team goes back:** everyone checks their notes first, then an owner chooses **Delete this Space**.

## After

- [ ] Open the folder in Obsidian. Your `.obsidian` settings were never touched.
- [ ] Turn Obsidian Sync back on, if you used it, only now that the folder has stopped syncing with Niv. Use one sync per folder.
- [ ] If you don't want them, delete `AGENTS.md`, `CLAUDE.md` and the niv files in `.claude` and `.agents`. Niv never replaced files you already had.
- [ ] A folder that was unbound remembers its Space. It can join that Space again, but not another one. To try a different Space later, use a new folder.

## Don't

- Don't delete notes inside a folder that's still connected. Unbind first.
- Don't delete the Space before everyone has their notes and images.
