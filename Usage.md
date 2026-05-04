# Usage

Everything below assumes NoteControl is installed and you're
signed in at http://localhost:8080.

> _Screenshot the main UI: tree on the left, editor in the middle,
> properties rail on the right._

## The interface in one diagram

```
┌────────────────────────────────────────────────────────────────┐
│  Topbar: vault picker · search · 📁 ℹ️ ⚙️ · username · sign out │
├──────┬─────────────────────────────────────────────────┬───────┤
│      │                                                 │       │
│ Tree │                  Editor                         │ Props │
│      │                                                 │       │
│      │                                                 │       │
└──────┴─────────────────────────────────────────────────┴───────┘
```

The 📁 / ℹ️ / ⚙️ buttons at the top right toggle the tree, the
properties rail, and the global settings popover.

## Vaults

A vault is a folder of markdown notes. By default each user has
their own personal vault. Shared vaults can have multiple users
with different roles (owner / editor / viewer).

### Creating a vault

Right-click the tray icon → **Vaults…** → **Create vault…**.
Pick a path and a name. The on-disk folder is created
immediately; the search index initialises in the background.

### Sharing a vault

Tray → Vaults → select a vault → **Share…**. Pick a username
and a role.

### Installing sample data

Tray → Vaults → select a vault → **Install Sample Data…**. This
drops three folders (`Welcome`, `Examples`, `Daily journal`)
with curated sample notes that demonstrate every editor feature.
A useful "kick the tires" tour, or a permanent reference.

**Re-running overwrites the sample notes** so you can use it to
reset to demo state if you've been editing them. The confirmation
dialog explains this. Notes you've created with different
filenames are not touched.

> _Screenshot the Vaults window with the Install Sample Data button._

## The editor

Click any note in the tree to open it. The editor auto-saves on
a 2-second debounce. The toolbar handles the basics (bold,
italic, headings, lists, links). Everything else is in the
**slash menu**.

### Slash menu

Press `/` anywhere in the editor. A floating menu appears with
filterable options:

- Headings 1 / 2 / 3
- Bullet / numbered lists
- Code block (with editable language label)
- Quote
- Divider
- Table (3×3 with header row)
- Callouts: Error, Warning, Info, Tip, Note
- Image (file picker)
- Templates (if any are defined for this vault)

Type to filter (`/he` → headings), arrows or mouse to pick.

### Code blocks

Default language is **Structured Text** (IEC 61131-3, used in
TwinCAT 3 and most PLC environments). Click the language label
above a code block to change it — common languages have syntax
highlighting, including ST with PLC keywords.

> _Screenshot a code block with ST keywords highlighted._

### Callouts

Five variants:

- **Error** (red) — for errors, exceptions, broken behaviour
- **Warning** (yellow) — footguns, "be careful here"
- **Info** (blue) — neutral context, supporting detail
- **Tip** (green) — solutions, best practices
- **Note** (gray) — general observations, follow-ups

### Images

Two ways to add images:

1. **Paste** (`Ctrl+V`) — works for any clipboard image including
   `Win+Shift+S` screenshots. Saved next to the note in
   `{note-name}.assets/` with a timestamped filename.
2. **Slash menu → Image** — file picker. Same destination folder.

Click an image to select it; drag the right edge to resize.

### Renaming notes

Renames are safe. If a note has an `.assets/` sibling folder
with images, both the folder AND the markdown's image references
get updated automatically. No broken images.

### Per-note appearance

The properties rail (ℹ️ button) has Width / Font / Font size
fields per note. Empty = use the global default (set in ⚙️).
Per-note values override the global.

> _Screenshot the properties rail with Width set._

## Daily notes

A specially-handled folder per vault, accessed via the **📅** icon
at the top of the tree. Click it and today's note opens (creating
it if it doesn't exist yet), pre-filled from the vault's daily-
note template if one is configured.

The date heading uses local-language formatting — e.g.
"Mandag 28, April" in Danish.

> _Screenshot a daily note with the Danish date heading._

## The Startpage

Per-vault dashboard, accessed via the **🏠 Startpage** entry
pinned to the top of the tree. Two block types:

### RSS blocks

Free-floating, drag-to-move, drag-to-resize. Click the gear icon
on a block for settings:

- Feed URL
- Title (override)
- Headline size
- Preview words (description excerpt length)
- Max items shown

5-minute fetch cache; 10-second timeout per fetch; private IP
ranges blocked. RSS 2.0 and Atom 1.0 both supported.

### Task areas

Free-floating containers with a vertical stack of sticky-note
items. Each item has a colour (7-colour palette), a "done" toggle
(strikethrough + fade), and is reorderable via drag-and-drop.
Useful for ad-hoc todo lists per vault.

> _Screenshot the Startpage with both block types in use._

## Search

The search box in the topbar searches the current vault's notes
(full-text). Results show in a dropdown; click to jump.

## The global settings popover (⚙️)

Click the cog at the top right. Sections, top to bottom:

- **Tree style** — Compact (Win7) or Comfortable (Win11)
- **Tree font** — same fonts as the per-note picker
- **Tree font size** — 10–32 px
- **Note width** — default note width when frontmatter doesn't
  specify (default 1000 px)
- **Note font** — global default note font
- **Note font size** — global default size (default 15 px)
- **Click to expand folders** — Whole row or Chevron only
- **App width** — outer frame width (1000–2400 px)
- **Background** — gradient swatches

All settings are per-browser, in `localStorage`. Per-note
frontmatter values still override the global note defaults.

> _Screenshot the settings popover._

## The tray

Right-click the NoteControl tray icon (system tray, near the
clock):

- **Open in browser** — opens http://localhost:8080
- **Server status** — start / stop / restart the Windows Service
- **Server Settings** — port, log level, etc.
- **Users** — list / create / delete users; reset passwords
- **Vaults** — list / create / register / share / delete; install
  sample data
- **Backups** — manual backup, list, restore, delete
- **Audit log** — recent admin events
- **Server logs** — tail today's log file
- **About** — version, check for updates, links

> _Screenshot the tray menu fully expanded._

## Backups

Each vault is just a folder. To back it up: copy the folder.
To restore: paste it back.

The tray's Backups window automates this — it copies the entire
data folder to a configured destination on a schedule (or on
demand). Restore is a per-vault operation; the window lists
available backups and lets you restore a single vault from any
of them without touching the others.

## Sign-in / sign-out

The header has a "Sign out" link in the top right. Sessions are
cookie-based; closing the browser doesn't sign you out unless
you click the link. The session cookie expires in 30 days by
default.

To change a password: tray → Users → select user → "Change
password…" (admin can change anyone's; non-admins can change
their own).

## Plain markdown on disk

If anything goes wrong with NoteControl, your notes are still
readable. Open `C:\ProgramData\NoteControl\NotesData\users\<you>\<vault>\`
in Windows Explorer. Every `.md` file is just markdown; folders
are folders. Open them in Notepad, VS Code, Obsidian, or any
markdown editor. The app is a friendly UI on top of plain files,
not the other way around.
