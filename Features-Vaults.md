# Vaults

A **vault** is one folder of markdown notes plus a small index
database. Vaults are the unit of access control — you grant or
remove permissions on a whole vault, not on individual notes.

![Screenshot: vault picker dropdown showing a personal vault and two shared vaults, each with its icon and colour](images/vault-picker.png)

## On disk

Each vault is a folder you pick the location of. Inside it,
notes are plain `.md` files in whatever folder structure you
create. Alongside the notes, NoteControl maintains a hidden
`.notesapp/` subfolder that contains:

- `index.db` — SQLite + FTS5 metadata index (paths, titles,
  modification times, full-text body index).
- `templates/` — per-vault markdown templates.
- `startpage.json` — dashboard layouts for this vault.
- `assignments.json` — the vault's assignment board.

The `.notesapp/` folder is regenerable; you can lose it and
NoteControl will rebuild the index from the markdown files on
the next vault open. The notes themselves are the source of
truth.

## Scope: personal vs shared

When you create a vault, you pick a scope:

- **Personal** — visible only to the owner unless they choose
  to share it later.
- **Shared** — semantically the same, just labelled
  differently in the UI for grouping.

There's no behavioural difference between the two; share /
unshare works the same way for both. The label is a hint to
the user about how the vault is being used.

## Roles

A user's role on a vault, lowest to highest privilege:

| Role | Can do |
|---|---|
| **viewer** | Read notes, run searches, see dashboards. Cannot write. |
| **editor** | Viewer + create / update / delete notes and folders, edit templates, add / edit dashboards. |
| **owner** | Editor + share / unshare with other users, change appearance, delete the vault, rebuild the search index, install sample data. |

A site-wide **server admin** (the role on the User row) does
**not** automatically have access to all vaults. Admins manage
users, see audit events, and can run backups — but to actually
*open* someone else's vault they need an explicit role on it.

## Visual identity

Each vault has a visible icon and colour. Both come from fixed
palettes:

- **Icons** (12 options): 📁 📓 🛠 🔧 💼 ✏️ 📊 🏠 🎓 🎨 🔬 📐
- **Colours** (8 options): blue, green, orange, purple, red,
  teal, amber, pink

If a vault doesn't have an explicit icon and colour set, the
UI auto-picks one based on a hash of the vault's id so every
vault always has *some* visual identity. The owner can change
both from the vault's properties panel.

## Creating a vault

From the tray's **Vaults…** window, click **Create vault**:

- **Name** — human label.
- **On-disk path** — where the folder lives. Pick anywhere
  the server process can read and write. Defaults to a
  subfolder under your DataRoot.
- **Owner** — the user who'll get the `owner` role.

Click Create. The new vault has zero notes.

There's also **Register existing vault** for adopting a
folder that already has notes — useful if you're restoring
from a backup or migrating data from another machine. Point
it at the existing folder and pick an owner. NoteControl
indexes whatever's there.

![Screenshot: tray Vaults window with the Create vault dialog open](images/vault-create.png)

## Sharing a vault

The vault's owner can grant other users a role on it:

1. Tray menu → **Vaults…**
2. Select the vault → **Members**.
3. **Add member** → pick the user → pick the role.

To revoke access: select the member row → **Remove member**.
To change a role: select the row → **Change role**.

## Deleting a vault

Tray Vaults window → select → **Delete**. Confirmation
requires typing the vault's name exactly — this is destructive
and removes the row, the permissions, and the on-disk folder.

There's no soft-delete and no "deleted vaults" recycle bin.
If you might want it back, take a backup first
(see [Backups](Features-Backups)).

## Screenshots needed for this page

- `images/vault-picker.png` — the web UI's vault picker open,
  showing at least three vaults with different icons and
  colours so the visual identity is obvious.
- `images/vault-create.png` — the tray Vaults window with the
  Create vault dialog open and a name typed in.
