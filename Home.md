# NoteControl

A self-hosted notes app for Windows. Markdown files on disk, a
small server process, a browser frontend, and a tray app for
admin. Vaults are the unit of access control; notes are plain
`.md` files you can read with any editor if NoteControl ever
goes away.

![Screenshot: NoteControl editor in dark mode showing a daily note with a callout and a code block](images/hero.png)

## What it is

- **Self-hosted.** One Windows machine runs the server, your
  notes never leave that machine unless you put them somewhere
  else yourself.
- **Markdown on disk.** Every note is a `.md` file in a regular
  folder. Plain text, no proprietary format, easy to back up.
- **Multi-vault.** Group notes into vaults; share each vault
  with specific users at viewer / editor / owner roles.
- **Browser frontend.** Open `http://localhost:8080` (or
  whatever hostname you set up) in any modern browser.

## Getting started

1. [Installation](Installation) — Windows requirements,
   download, install script, what the installer does.
2. [Server setup in the tray](Server-Setup) — first-launch
   admin login, opening the web UI, configuring port and
   optional HTTPS.
3. [Features](Features) — one short page per custom feature.
4. [Troubleshooting](Troubleshooting) — common problems and
   where the logs live.

## Project links

- Source: [github.com/slqdk/NoteControl](https://github.com/slqdk/NoteControl)
- Releases: [GitHub Releases](https://github.com/slqdk/NoteControl/releases)
- Issue tracker: [GitHub Issues](https://github.com/slqdk/NoteControl/issues)

## Screenshots needed for this page

- `images/hero.png` — the editor in dark mode with a daily note
  open, showing a callout and a code block. Whatever looks best
  as a one-image "this is the product" shot.
