# NoteControl Wiki

A self-hosted, multi-user notes app for Windows. Every note is a
markdown file in a folder you own; the app is a WYSIWYG layer
on top, with full-text search, daily notes, callouts, code blocks
(including IEC 61131-3 Structured Text), RSS widgets, per-user
vaults, and a Windows tray for admin without a browser.

> _Add a screenshot of the main UI here once you have one._

## I just want to install it

→ **[Install and Update](Install-and-Update)**

Two minutes from "where's the zip?" to a running NoteControl on
http://localhost:8080.

## I want to use it

→ **[Usage](Usage)**

Editor, callouts, daily notes, the Startpage, RSS, vaults,
sharing.

## Something's broken

→ **[Troubleshooting](Troubleshooting)**

Common issues — port conflicts, SmartScreen, the updater not
finding releases, frontend cache weirdness, recovering deleted
notes.

## I want to build it from source

→ **[Build](Build)**

Clone the repo, get VS2022 + Node + .NET 8 set up, run the dev
loop with hot reload.

## I want to ship a new release

→ **[Release](Release)**

`publish.ps1 -Release`, what it does, gh CLI setup, what happens
on every installed instance afterwards.

---

## What is NoteControl, in one paragraph

A self-hosted notes app for Windows that stores everything as
plain markdown files on disk. One folder per vault, attachments
in `{name}.assets/` siblings, backups by copying folders. The
server runs as a Windows Service; a tray app handles admin; the
frontend is React + Vite + TipTap. If the project disappears
tomorrow, your notes are still readable in any text editor.

## Status

Actively developed, tested by one person. Solid for personal use,
not battle-tested across many machines. Bug reports welcome at
[GitHub Issues](https://github.com/slqdk/NoteControl/issues).

