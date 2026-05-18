# Features

NoteControl's feature surface, one short page per topic. The
pages below describe **observable behaviour** — what you see
and what you can do. For how things are implemented, read the
[area docs in the repo](https://github.com/slqdk/NoteControl/tree/master/docs).

## Core concepts

- [Vaults](Features-Vaults) — the unit of access control. Each
  vault is a folder of `.md` files on disk plus a small index
  DB. Vaults can be personal or shared, with viewer / editor /
  owner roles per user.

## Working with notes

- [Editor](Features-Editor) — TipTap-based markdown editor with
  callouts, tables, images, videos, ST-aware code blocks, and
  inline image upload.
- [Slash menu](Features-Slash-Menu) — type `/` at the start of
  a paragraph to insert blocks. Includes Templates, SupportCall,
  Image, Code block, PLCOpen XML import, callouts, headings,
  lists, quote, divider, table.
- [Daily notes](Features-Daily-Notes) — one-click "Open today's
  note" with auto-organised folders by year and month, optional
  Daily template body.
- [Templates](Features-Templates) — per-vault markdown templates
  insertable from the slash menu. Special `Daily` template
  seeds new daily notes.

## Per-vault pages

- [Dashboards](Features-Dashboards) — free-floating canvas of
  widgets per vault. RSS feeds, sticky-note task areas, link
  blocks with auto-fetched previews, and a four-mode jerk-
  limited S-curve motion calculator.
- [Assignments](Features-Assignments) — per-vault to-do board
  with three fixed buckets: Short Term, Long Term, Development.

## Admin and ops

- [Tray app](Features-Tray) — Windows tray icon with live
  server status, admin windows for users / vaults / settings /
  logs / backups, and the in-app updater.
- [HTTPS with Caddy](Features-HTTPS) — optional public-
  hostname setup. One-time `setup-https.ps1`, then manage
  hostnames from the tray's HTTPS tab.
- [Backups](Features-Backups) — scheduled or on-demand zip
  backups of vaults, with restore.
- [Sample data](Features-Sample-Data) — starter content for
  new vaults so the editor and slash menu have something to
  poke at.

## What NoteControl deliberately does NOT do

A short honest list, so you know what you're getting:

- **No real-time collaboration.** One user writes a note at a
  time. Two browsers editing the same note will conflict on
  save; last-write-wins.
- **No version history beyond filesystem mtime.** Backups are
  how you go back to a previous version of a note.
- **No mobile-first features.** The web UI works on phones —
  the editor is usable, the tree collapses sensibly — but
  this is a desktop-first product. Dashboards in particular
  aren't designed for touch.
- **No browser extension, no native mobile app.** It's a web
  app and a tray app.
- **No cloud.** Self-hosted only. Your notes are on the
  Windows machine you installed it on, and nowhere else
  unless you put them there.
