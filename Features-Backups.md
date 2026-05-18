# Backups

Scheduled or on-demand snapshots of your vaults and the
server's metadata. Backups are **plain folder copies** — no
proprietary archive format — so you can browse them with
Explorer, restore individual files by hand, or copy a single
note out of an old backup without going through the app.

![Screenshot: tray Backups window showing schedule info at top and a list of existing backups](images/backups-window.png)

## What gets backed up

Each backup is a folder containing:

- `backup.manifest.json` — JSON metadata: run id, source
  DataRoot, total bytes, vault list, timestamps.
- `server.db` — the server-wide SQLite database (users,
  vaults, sessions, permissions).
- `.server/` — server configuration files.
- One folder per **vault**, copied verbatim including its
  hidden `.notesapp/` subfolder (so the index DB and templates
  go along for the ride).

The layout under the target path:

```
{TargetPath}/
├── 2026-05-04T03-30-00Z/
│   ├── backup.manifest.json
│   ├── server.db
│   ├── .server/
│   ├── Work notes/        (one of your vaults)
│   └── Personal/          (another vault)
└── 2026-05-05T03-30-00Z/
    └── ...
```

Folder names are ISO-8601 timestamps with colons replaced
by dashes (so they're valid Windows folder names).

## Where backups go

The target path is set in the tray:

1. Tray menu → **Server Settings…**
2. **Backups** tab.
3. Set **TargetPath** to wherever you want backups written.

The target can be:

- **A local path** (`D:\Backups\NoteControl\`).
- **A UNC path** (`\\nas\backups\notecontrol\`) — useful for
  network-attached storage. The Windows service runs as
  LocalSystem, so the UNC has to be reachable as that
  identity. For a domain NAS, that usually means anonymous /
  guest access on the share, or pre-configured share
  permissions for the machine account.

## Schedule

In the same **Backups** tab:

- **Enabled** — toggle scheduled backups on or off.
- **DailyTime** — time of day to run (e.g. `03:30`). 24-hour
  clock.
- **RetainDailyCount** — how many recent daily backups to
  keep.
- **RetainWeeklyCount** — how many weekly backups to keep
  (these get promoted from the daily set).

When a backup runs, pruning happens at the **end** of a
successful run — never at the start. So if a backup fails,
your previous backups are untouched.

## On-demand backups

From the tray's **Backups…** window:

1. Status section shows: current schedule, target path,
   latest run timestamp, retention settings.
2. **Run now** kicks off a one-off backup. A progress bar
   and status text update via polling. The run finishes
   independently of whether you keep the window open.

The on-demand backup is identical in shape to a scheduled
one — same folder structure, same manifest. It's not a
"snapshot" mode separate from regular backups.

## Restoring

Below the status section is a **List** of existing backup
folders under the target path, one row per backup with:

- ID (the timestamp folder name)
- Date
- Size
- Vault count

For each row:

- **Restore vault** — opens a dialog: pick a vault from the
  backup's manifest, choose a target name and parent folder,
  and the vault is restored as a new entry. Existing vaults
  are not overwritten — the restored vault gets a new path
  and a new database row. If you want to replace an existing
  vault, delete the current one first, then restore.
- **Delete** — recursive folder remove. Confirmation
  required.

There's no "restore everything" button. Restore is per-vault
because that's the safe granularity — you don't want a
schedule snapshot to silently overwrite a vault you've been
editing today.

![Screenshot: the Restore vault dialog open showing a vault picker, target name input, and parent folder selector](images/backups-restore.png)

## A backup is just a folder

This is worth restating because it's the design's main
strength: **a NoteControl backup is a regular folder of files
on disk**. There's no proprietary format, no archive to
extract, no encryption layer. You can:

- Open the backup folder in Explorer and read any note.
- Copy one `.md` file out of an old backup if you need a
  specific version.
- Use any third-party backup tool (Restic, Duplicati,
  Time Machine via SMB) to *also* back up your backup folder
  — it's just files.
- Hand-restore a single vault by copying the folder out and
  re-registering it from the tray's **Vaults… → Register
  existing vault** flow.

If NoteControl ever goes away, your backups remain readable
markdown files in regular folders.

## Caveats worth knowing

- **Mid-edit window.** Backups are file-level copies. A
  concurrent save of a note during the backup *could*
  produce a backup containing a half-written `.md` file.
  The window is small (file copy is fast on local disks)
  and the markdown file is the user's data, so this is
  considered acceptable — losing one in-flight edit in a
  backup row beats the complexity of a coordinated
  point-in-time snapshot.
- **Index DB consistency.** The per-vault `.notesapp/index.db`
  is taken under a per-vault read lock so it's never
  half-written into a backup, even if writes are in flight.
- **Backups don't include logs.** Server logs and tray
  crash logs are separate. If a backup is going to also be
  your evidence trail for "what happened on day X", you
  need to copy the logs folder yourself.

## Screenshots needed for this page

- `images/backups-window.png` — tray Backups window showing
  the Status section at top (schedule, target path, latest
  run, retention) and a List section with 3-4 backups
  listed.
- `images/backups-restore.png` — the Restore vault dialog
  open showing a vault picker dropdown, a target name input
  field, and a parent folder selector. Both screenshots
  should use clearly-fake paths/vault names if you'd rather
  not show real ones.
