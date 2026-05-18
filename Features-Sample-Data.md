# Sample data

Vault owners can install a starter pack of notes into an
**empty** vault to get a feel for the editor, the slash menu,
and the daily-notes folder layout without having to author
anything from scratch first.

![Screenshot: tree view of a vault after sample data is installed, showing the Welcome, Examples, and Daily journal folders expanded](images/sample-data-tree.png)

## When you can install it

- The vault must be **empty** (no notes yet). This is a guard
  against overwriting your own content.
- You must be the **owner** of the vault.
- Available from: tray → **Vaults…** → select the vault →
  **Install sample data**.

If the vault has any notes, the button is refused and the
server returns an error message explaining why. Empty the
vault first (delete the notes) or create a fresh vault.

## What gets installed

A small set of starter notes and folders demonstrating
common content types:

```
Welcome/
  Start here.md
  Slash menu reference.md
Examples/
  Code blocks.md
  Tables and lists.md
  Images and links.md
Daily journal/
  2026-05-03.md
```

The notes are designed to showcase:

- **Callouts** in all five variants.
- **Code blocks** including a Structured Text example with
  highlighting.
- **Tables** of various shapes.
- **Bullet and numbered lists**, including nested.
- **Inline images and links** with sensible alt text.
- A **daily-journal-style** entry as an example layout (note
  that the folder is named `Daily journal` here, not the
  canonical `Daily Notes` — sample data is deliberately
  *content*, not a folder-structure prescription).

The whole set is small — under a megabyte total. The goal is
"things to poke at", not a comprehensive tutorial.

## What it's good for

- **First-time exploration.** Install it into a throwaway
  vault, open the slash menu over various blocks, see how
  callouts render, paste an image and watch it upload.
- **Sanity-checking after install.** If sample data installs
  cleanly and renders correctly, you know the basic editor
  pipeline is working end-to-end.
- **Demos and screenshots.** The content is intentionally
  generic so it's safe for screenshots and screen recordings
  without revealing real-world data.

## What it's NOT

- **Not a tutorial.** It's content, not instructional text.
  The Start here note is a one-page intro at most.
- **Not editable in place.** Sample data is a one-time
  install. There's no "reset to sample data" button — once
  installed, the notes are just regular notes you can
  edit, rename, or delete.
- **Not in your daily workflow.** Treat sample data the way
  you'd treat shipped example projects: useful once, then
  delete and start writing your own notes.

## Removing it

There's no "uninstall sample data" button. The notes are
regular `.md` files; delete them like any others:

- Right-click the `Welcome` / `Examples` / `Daily journal`
  folders in the tree → Delete.
- Or just delete the underlying folders from Windows
  Explorer (the index DB will catch up on the next vault
  open).

If you want a fresh, clean vault and the sample data button
won't run because notes exist, that's the workaround:
delete the notes, then the button comes back.

## Screenshots needed for this page

- `images/sample-data-tree.png` — tree view of a vault
  immediately after sample data is installed, with the
  `Welcome`, `Examples`, and `Daily journal` folders
  expanded so the individual note names are visible.
