# Slash menu

Type `/` at the start of a paragraph in the editor to open a
menu of block-insertion shortcuts. Filter by typing — the menu
matches title prefix first, then title infix, then keyword.

![Screenshot: editor with the slash menu open, showing the top items (Templates / SupportCall / Image / Code block / PLCOpen XML)](images/slash-menu-open.png)

## Items in order

The menu is ordered so high-value insertable assets sit at the
top — one tap away — and structural blocks sit at the bottom
where markdown shortcuts (`#`, `-`, `1.`) cover most of the same
ground anyway.

1. **Templates** — opens a submenu of the vault's templates by
   name. Only shown if the vault has at least one template.
   See [Templates](Features-Templates).
2. **SupportCall** — inserts a customer-support intake
   skeleton. Details below.
3. **Image** — opens a file picker, uploads to the note's
   asset folder, inserts at the cursor.
4. **Code block** — inserts an ST runtime-ready
   Declaration + Implementation pair, the same shape the
   PLCOpen XML import emits.
5. **PLCOpen XML** — imports a TwinCAT 3 PLCopenXML export,
   one POU at a time, as paired Declaration + Implementation
   code blocks.
6. **Error callout**
7. **Warning callout**
8. **Info callout**
9. **Tip callout**
10. **Note callout**
11. **Heading 1**
12. **Heading 2**
13. **Heading 3**
14. **Bullet list**
15. **Numbered list**
16. **Quote**
17. **Divider**
18. **Table** — 3×3 with header by default.

## Filtering

Start typing after the `/` to filter. Examples:

- `/h1` — Heading 1
- `/img` — Image
- `/table` — Table
- `/err` — Error callout
- `/plc` — PLCOpen XML
- `/sup`, `/kunde`, `/customer`, `/ticket`, `/intake` — all
  surface SupportCall

## SupportCall

One slash-menu pick inserts a pre-built customer intake
skeleton: an info callout labelled "Kunde" stacked above a
6-row, 2-column labelled table.

The table layout:

```
┌──────────────────────────────────────────────┐
│  Kunde                            [i] Info   │  (info callout)
└──────────────────────────────────────────────┘
┌──────────────────────┬───────────────────────┐
│  Project :           │                       │
│  Kontakt person :    │                       │
│  Hardware :          │                       │
│  Software :          │                       │
│  Remote ID/Password :│                       │
│  Problem beskrivelse:│                       │
└──────────────────────┴───────────────────────┘
```

**Dimensions and behaviour:**

- Total table width: **720 px** (180 label + 540 value).
  Column widths are explicit on the first row's cells so the
  layout is deterministic on insert.
- Label column is sized to fit the longest label
  (`Remote ID / Password :`) without wrapping.
- Cells have no fixed height — press Enter inside any value
  cell to insert a hard break; the cell grows downward.
- Drag the column divider to shift the split.
- Drag the table's right edge to widen or narrow the whole
  thing.

**Known limitation:** bold marks inside cells are dropped on
save when the cell has a custom `colwidth`. This is a broader
table-serializer limitation, not SupportCall-specific. Visible
effect: "Project :" is bold immediately after insert but
renders plain after a save-and-reload. The label text itself
round-trips fine; only the bold mark is lost.

![Screenshot: a SupportCall block right after insert, before any data is entered](images/slash-supportcall.png)

## PLCOpen XML import

For TwinCAT 3 users specifically. Export a POU from TwinCAT
as PLCopenXML, then in the editor:

1. Type `/plc` and pick **PLCOpen XML**.
2. Pick the `.xml` file.
3. If the XML contains multiple POUs, you'll be prompted to
   pick one.

The import inserts a paired **Declaration** and
**Implementation** code block, both with the ST language tag
and the POU's name as the code block title. From there it
behaves like any other code block.

## Code blocks with titles

The Code block slash item (and PLCOpen import) inserts a
**code block with an editable title row** above the actual
code. The title is a separate line that round-trips through
markdown using a comment-style marker. Useful for labelling
related blocks in a long note ("Declaration for
fbServoMotor", "Implementation for fbServoMotor").

## Image upload from the slash menu

The Image item opens a native file picker. Pick an image,
and it uploads to the current note's asset folder
(`<NoteName>.assets/`) and inserts as an `<img>` tag at the
cursor. Drag and drop into the editor and paste from
clipboard work the same way.

## In templates, two items are disabled

The template editor (Templates page) uses the same slash
menu with two items hidden:

- **Image** — templates have no asset folder.
- **Templates** — avoids template-of-template recursion.

Everything else (callouts, code blocks, tables, headings,
lists, quote, divider) is available.

## Screenshots needed for this page

- `images/slash-menu-open.png` — editor with the slash menu
  open at the top of the list, showing at least Templates,
  SupportCall, Image, Code block, PLCOpen XML, and the first
  callout.
- `images/slash-supportcall.png` — a SupportCall block right
  after insert (empty fields, no data filled in yet).
