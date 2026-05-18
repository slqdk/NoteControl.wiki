# Editor

The note editor is TipTap-based, working on plain markdown
under the hood. Notes are real `.md` files on disk — you can
open and edit them with any text editor and NoteControl will
pick up your changes on next open.

![Screenshot: a note open in the editor with a heading, a callout, a code block, and a table — showcasing the formatting surface](images/editor-overview.png)

## What it supports

- **Headings** — H1, H2, H3.
- **Lists** — bullet, numbered, nested. Tab / Shift-Tab to
  indent and outdent.
- **Inline marks** — bold, italic, underline, strikethrough,
  inline code, links.
- **Blocks** — blockquote, horizontal rule, paragraph.
- **Code blocks** with editable language tag, syntax-
  highlighted via lowlight. Includes a custom **Structured
  Text (TwinCAT 3 ST)** language registration — ST keywords
  are highlighted case-insensitively.
- **Tables** — 3×3 default with a header row, plus a toolbar
  for adding and removing rows and columns. Column widths
  are resizable by dragging the dividers.
- **Callouts** in 5 variants: **error**, **warning**, **info**,
  **tip**, **note**. Each is a colour-coded box with an icon.
- **Images** — inline, with hover controls for resize, replace,
  delete, and alt text.
- **Videos** — inline, with hover controls similar to images.

![Screenshot: the five callout variants stacked, each showing its colour and icon](images/editor-callouts.png)

## Keyboard shortcuts

TipTap defaults plus a few NoteControl additions:

- **Ctrl+B** — bold
- **Ctrl+I** — italic
- **Ctrl+U** — underline
- **Ctrl+K** — link
- **Ctrl+S** — force save (auto-save runs in the background
  anyway)
- **Tab / Shift-Tab** in a list — indent / outdent
- **/** at the start of a paragraph — open the [Slash menu](Features-Slash-Menu)
- **Ctrl+Backspace** in a table cell — delete the row if the
  cursor is at start of cell, otherwise delete the word
  (TipTap default)

## Paste handling

The editor cleans up pasted content from common sources:

- **From browsers and Office apps** — formatting marks are
  preserved (bold, italic, links) but unnecessary inline
  styles are stripped.
- **Images** — pasted directly from clipboard or as part of
  a rich-text paste get uploaded to the note's asset folder
  automatically. The `<img>` tag's `src` becomes a relative
  path; the editor displays via a server-resolved
  `/api/.../asset` URL.
- **Code blocks** copied from another NoteControl code block
  paste back as a code block (not as a wall of plain text).
  Copying out copies the *content only*, without the language
  tag, so you can paste it into a terminal or IDE.

## Drag and drop

Drop image files onto a note to insert them — they upload to
the note's asset folder and insert as inline images at the
drop position. Same for video files.

## Save semantics

Auto-save runs about 1 second after the last keystroke. The
file is written atomically (temp file + rename), so a crash
mid-save won't corrupt the markdown file. The properties
panel shows the last saved time.

If the server can't write the file (permissions, disk full,
file open elsewhere), you get a **Save failed** dialog with
the error and a Retry button. The note stays in the editor
with your unsaved changes; nothing is lost in the UI.

## Bubble menu (selection toolbar)

Select text and a small floating toolbar appears with the
common inline marks (bold, italic, underline, strikethrough,
link, code). It's a faster path than the keyboard for short
edits.

## What the editor does NOT do

Honest list of limitations:

- **No collaborative editing.** One user writes a note at a
  time. Two browsers editing the same note will conflict on
  save; the last save wins.
- **No version history beyond the file's filesystem mtime.**
  Backups are how you go back to an earlier version.
- **No outline view or minimap.** Use Ctrl+F in the browser
  for in-note search.
- **No math / LaTeX rendering** out of the box. You can write
  LaTeX in a code block, but it won't render.

## Screenshots needed for this page

- `images/editor-overview.png` — a single screenshot of a
  note that shows: an H1 heading, a paragraph, a callout, a
  code block with a language tag, and a small table. Goal:
  one image that says "here's what notes look like."
- `images/editor-callouts.png` — the five callout variants
  (error, warning, info, tip, note) stacked vertically so
  the colours and icons are clear.
