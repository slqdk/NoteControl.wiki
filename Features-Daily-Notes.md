# Daily notes

A first-class concept for time-stamped journal entries. One
click opens today's note, auto-creating it if missing. Notes
are organised into a year / month folder structure that sorts
naturally and reads well.

![Screenshot: tree view showing the Daily Notes folder expanded with the year, month, and a day file visible — using the display-formatted names](images/daily-tree.png)

## On-disk layout

Daily notes live in a folder named `Daily Notes` at the root
of a vault. The structure is fixed:

```
Daily Notes/
  2026/
    04-April/
      2026-04-28.md
      2026-04-29.md
    05-May/
      2026-05-01.md
      2026-05-02.md
```

- The folder name `Daily Notes` is conventional. The
  "open today" action looks for this folder (case-sensitive)
  and creates it if missing.
- **Year** folders are just the year (`2026`).
- **Month** folders use a `MM-MonthName` prefix
  (`04-April`, `05-May`) so they sort correctly and read
  naturally.
- **Day** files use ISO date (`YYYY-MM-DD.md`).

## Display formatting

The tree re-formats these for display only — the on-disk
names stay canonical:

- The **year** displays as-is (`2026`).
- The **month** folder displays as the English month name
  without the prefix (`April` instead of `04-April`).
- The **day** file displays as the English weekday plus
  ` d. ` plus the day number (`Monday d. 28`).

The `d.` separator is a small nod to Danish convention
(`mandag den 28.`); the weekday and month names themselves
are English, so the format reads well in either language.

Search, links, and the index all use the canonical paths —
only the tree display is reformatted.

## Opening today's note

The topbar has an **Open today's daily note** action (also
present on the startpage / dashboard). One click:

- If today's file already exists, it opens.
- If it doesn't:
  - The `Daily Notes/{year}/{MM-MonthName}/` folder is
    created if missing.
  - A new `{YYYY-MM-DD}.md` file is created.
  - If the vault has a template named **`Daily`**, the new
    file is seeded with the template's body. Otherwise it
    starts empty.
  - The new note opens in the editor.

The `Daily` template is just a regular template — create or
edit it from the [Templates](Features-Templates) page. Common
content: a header with the date, recurring section headings
(Goals / Done / Notes), an empty checklist, whatever you
want to start every day with.

![Screenshot: a freshly created daily note showing the Daily template body filled in (headings, empty sections)](images/daily-from-template.png)

## What daily notes are NOT

Honest list:

- **Not a separate type.** A daily note is just a `.md` file
  in a specific folder structure with a specific filename
  format. You can drag one out of `Daily Notes/`, edit it
  like any note, link to it normally, delete it normally.
- **No auto-rollover.** If you don't open the app for three
  days, three daily note files are NOT created. Files are
  only created when you click "Open today" on a given day.
- **No reminders.** NoteControl won't nag you to write your
  daily note.

## Screenshots needed for this page

- `images/daily-tree.png` — tree view focused on the
  `Daily Notes` folder, expanded to show the year, month
  (displayed without the `04-` prefix), and at least 2-3 day
  files (displayed as `Monday d. 28`, etc.).
- `images/daily-from-template.png` — the editor open on a
  newly-created daily note that was seeded from a `Daily`
  template, so the template body is visible (headings, empty
  sections to fill in).
