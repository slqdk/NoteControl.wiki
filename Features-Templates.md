# Templates

Per-vault markdown snippets you can insert into any note from
the [Slash menu](Features-Slash-Menu). Shared at the vault
level — every user with viewer-or-better access on the vault
sees the same template list.

![Screenshot: Templates page showing 2-3 templates in the list and one open in the template editor](images/templates-page.png)

## On disk

Templates live in `{vault}/.notesapp/templates/` as plain
markdown files. The filename minus `.md` is the template's
display name in the slash-menu picker.

For example:

```
{vault}/.notesapp/templates/
  Daily.md
  Meeting notes.md
  Bug report.md
```

shows up in the slash menu as:

- Daily
- Meeting notes
- Bug report

## The Templates page

Each vault has a dedicated **Templates** page reachable from
the vault's menu / topbar. It has its own full-width layout
(not the shared tree-and-properties layout). The page shows:

- **Left**: list of templates by name. New / rename / delete
  controls.
- **Right**: a stripped-down version of the note editor
  showing the selected template.

### What's different in the template editor

The editor on the Templates page is the same TipTap editor as
the main note editor, with two slash-menu items hidden:

- **Image** — templates have no asset folder, so image inserts
  would have nowhere to upload.
- **Templates** — to avoid recursion (a template referencing
  another template).

Everything else — callouts, code blocks, tables, headings,
lists, quote, divider — is available.

## Permissions

- **Viewers** can read templates (they show up in the slash
  menu for them too).
- **Editors and owners** can create, edit, rename, and delete
  templates.

Since templates are vault-scoped, every member of the vault
sees the same set. There are no per-user private templates.

## How a template gets used

In any note in the vault:

1. Type `/` at the start of a paragraph.
2. The **Templates** item appears at the top of the slash
   menu (only if the vault has at least one template).
3. Click Templates — the menu swaps in-place to a submenu of
   template names with a "← Back" row at the top.
4. Pick a template — the body is inserted verbatim at the
   cursor position.

The template body is **inserted as-is** — markdown text becomes
formatted content via the editor's normal parsing rules.
There's no parameter substitution, no variables, no template
language. If you want today's date in a template, you'll have
to type it after insert.

## The Daily template

A template named exactly **`Daily`** has a special role: it's
used as the body for newly-created daily notes (see
[Daily notes](Features-Daily-Notes)). If a vault has a
`Daily.md` template, every new daily note starts with its body.
If not, daily notes start empty.

This is the only "magic name" — every other template is just
an entry in the slash menu.

## Caveats

- **No live preview.** Edits in the template editor save
  exactly what you wrote. Insert in a note to see it
  rendered in context.
- **Templates are not transactional.** If you change a
  template, existing notes that previously inserted that
  template don't change — only future inserts see the new
  body.

## Screenshots needed for this page

- `images/templates-page.png` — the Templates page with 2-3
  templates visible in the left list (suggest naming them
  "Daily", "Meeting notes", and one other) and one template
  open in the editor on the right.
