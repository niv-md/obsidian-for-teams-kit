---
title: "What changes for each teammate after moving to Niv"
niv:
  version: 1
  icon: ph:user-switch:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-obsidian-after-move.png
  properties:
    - id: title
      label: Title
      type: text
      value: "What changes for each teammate after moving to Niv"
---

> [!tip] How to use this note (delete this box)
> Send this note to everyone before the first session. Each person reads their own section and the one about copies.
> **Done when:** each person has read their section and knows their role in the Space.
> **Common mistake:** joining in an old copy of the vault. Everyone joins in a new, empty folder.

# What changes for each teammate

All three roles can write in every note. There's no view-only role. Everyone needs the Niv app on their computer: Niv is desktop only for now.

## The owner: [name]

- **Before:** cleans the vault with [[What stays local]], and turns Obsidian Sync off for the folder.
- **Makes the Space:** **Settings › Space** → **Space binding** → **New** → **Create Space**.
- **Invites everyone,** picks their role, and chooses **Let in…** once each person has set up their passphrase.
- **Turns on file sync** if the team needs images, PDFs or Canvas files.
- **Can delete the Space.** That erases it for everyone and can't be undone. See [[Rollback plan]].
- To leave the Space, the only owner makes someone else an owner first.

## An editor: [name]

- Writes in every note, publishes, invites people and lets them in with **Let in…**.
- Can turn on file sync for a folder.

## A member: [name]

- Writes in every note. Doesn't invite or publish.

## Everyone who joins

1. Accept the invitation in the Niv app, signed in with the address that was invited.
2. Set up your encryption passphrase. Keep it, and the recovery file Niv offers, somewhere safe: it can't be reset.
3. Wait for an owner or editor to let you in.
4. Open the Space in a **new, empty folder** and choose **Sync here**. The notes arrive within about a minute.
5. Your plugins, themes and settings stay in your own `.obsidian` folder. Nobody else gets them, and you don't get theirs.

## Anyone who already has a copy of the vault

Keep the old copy as a backup, outside Niv, and don't connect it to the Space. A copy doesn't merge cleanly:

- Same title and same text: linked, nothing is duplicated.
- Same place, different text: Niv holds the file until you choose a version, one by one. "Use shared note" keeps no copy of yours.
- Same title in another folder, different text: it becomes a second note in the Space, for everyone.
- Notes the team removed before the move: they come back as new notes.

## Someone who keeps writing in Obsidian: [name]

You can keep Obsidian open on the folder Niv syncs, with Obsidian Sync off for it.

- **Not live.** Your edits reach the Space as file changes, while Niv is open or the next time you open it. If you and someone else change the same passage, read it again afterwards.
- **Images added in Niv don't show in Obsidian.** The file holds an encrypted link. Images already in the vault keep their links.
- **Your plugins run only for you.** What Dataview shows you as a table is a code block for everyone in Niv.
- **If Niv's sidebar doesn't show your change:** right-click an empty spot in the sidebar and choose **Refresh**.
