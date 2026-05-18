# Tray app

A WPF tray app that lives in your Windows notification area
and gives you admin control over the NoteControl server
without having to open the web UI. Also handles in-app
updates and shows live server status at a glance.

![Screenshot: the tray icon in the Windows notification area with the right-click menu open](images/tray-menu-full.png)

## Live status

The tray icon's colour and the top item in the menu show the
server's current state, polled every 4 seconds via `/health`:

| Icon | Label | Meaning |
|---|---|---|
| 🟢 green | `● Running` | Server up and `/health` answering 200. |
| 🔴 red | `● Stopped` | Service installed but not running, or no service and no matching process. |
| 🟠 amber | `◐ Starting…` | User-initiated Start in flight. |
| 🟠 amber | `◐ Stopping…` | User-initiated Stop in flight. |
| 🟠 amber | `◐ Restarting…` | User-initiated Restart in flight. |
| ⚫ grey | `⚠ Unreachable` | Process running but `/health` isn't answering — startup-in-progress, hung server, or zombie process. |
| ⚫ grey | `● Probing…` | Brief bootstrap state (first ~1 second after tray launch). |

Tray icon, status menu item, and tooltip update together.

## Left-click vs right-click

- **Left-click** the icon → opens NoteControl in your default
  browser at the tray's resolved URL (loopback by default).
- **Right-click** the icon → opens the admin menu.

## Menu items

```
● Running
─────────────────────────────
Open in Browser
─────────────────────────────
Users…
Vaults…
Server Settings…
Logs…
Backups…
─────────────────────────────
Start Server
Stop Server
Restart Server
─────────────────────────────
Check for updates…
About
Quit Tray
```

The bottom section's update item changes to **Update
available: vX.Y.Z** when a newer release is found.

## Admin windows

Each "…" entry opens a separate window.

### Users window

Lists all users with columns: username, email, role, status,
last login, sessions count. Buttons:

- **Add user** — opens the AddUser dialog (username, email,
  role, initial password).
- **Edit** — selected row → EditUser dialog (rename, email,
  role, status).
- **Reset password** — admin-driven password reset for any
  user. You pick a new password explicitly.
- **Sessions** — lists active sessions for the selected user
  with revoke buttons.
- **Delete** — removes the user. Refused for the last admin
  (server returns an error).

![Screenshot: tray Users window with at least 2-3 users in the list](images/tray-users.png)

### Vaults window

Lists all vaults the calling admin can see, with columns:
name, scope, owner, on-disk path, size, member count.
Buttons:

- **Create vault** — name, on-disk path, owner.
- **Register existing vault** — adopt an existing folder of
  markdown notes as a vault.
- **Members** — manage a vault's permissions: list, add,
  remove, change role.
- **Install sample data** — owner-only; populates a vault
  with starter content if it's empty.
- **Delete** — removes the vault row, permissions, and the
  on-disk folder. Confirmation requires typing the vault
  name exactly.

### Server Settings window

A tabbed window. Tab order is fixed because users navigate
by position:

1. **Storage** — DataRoot path (read-only display).
2. **Network** — Kestrel port, ExposeOnLan toggle, PublicUrl.
3. **HTTPS** — multi-line list of public hostnames Caddy
   should serve. See [HTTPS](Features-HTTPS).
4. **Authentication** — session timeouts, password rules,
   rate-limiting knobs, bootstrap admin (display-only after
   first start).
5. **Email (SMTP)** — SMTP host / port / security /
   credentials and a "Send test email" button.
6. **Backups** — backup target path, daily run time,
   retention counts. See [Backups](Features-Backups).
7. **Logging** — minimum log level, retention days for the
   rolling `notecontrol-*.log` files.

Most settings apply immediately on save without a service
restart. The exceptions (port change, ExposeOnLan toggle)
are called out in the tab's UI text.

### Logs window

Two tabs:

- **Audit (user actions)** — paginated list of audit events
  from the server DB. Filters by event type, user, vault,
  date range. Free-text filter on the JSON details payload.
- **Server log (Serilog)** — tails the latest
  `notecontrol-{date}.log` file. Last N lines visible with
  an auto-refresh button.

### Backups window

Three sections: status (current schedule, target path,
latest run, retention), Run now (kicks off an on-demand
backup with progress), and List (existing backups with
Restore vault and Delete buttons). Full details on the
[Backups page](Features-Backups).

### About window

Read-only. Shows: tray version, server version (probed via
`/health`), build date, .NET runtime version, the licence
notice, links to the project repo. The window has a
**Check for updates** button that runs the same flow as the
tray menu's "Check for updates…".

## Server lifecycle controls

Start / Stop / Restart Server in the tray menu use `sc.exe`
to drive the `NoteControlServer` Windows service.

If the tray isn't elevated (which by default it isn't), the
first `sc.exe` call hits "access denied" and the tray
relaunches itself elevated with a UAC prompt. **The
installer pre-configures the service to skip UAC** by
widening the service's DACL to allow members of
"Authenticated Users" to start and stop it. If that step
worked, lifecycle controls never prompt for UAC.

Restart is bounded to 60 seconds total. If something hangs,
the operation is cancelled and the status returns to
whatever the next poll reports.

## In-app updater

The tray polls GitHub Releases on a roughly-daily cadence
(first check fires a couple of seconds after tray startup).
When a new release is found:

- The **"Check for updates…"** menu item changes to
  **"Update available: vX.Y.Z"**.
- Clicking it opens an UpdateWindow with the release notes
  and an **Install** button.
- Install downloads the release zip, extracts to a temp
  folder, and spawns an elevated PowerShell to run
  `installer/install.ps1`. The installer takes over: stops
  the service, kills the current tray process, copies the
  new binaries, restarts the service, relaunches the new
  tray.

The updater itself only triggers; the actual self-replace is
done by `install.ps1`. Robust against most failures — if the
installer fails partway through, the tray autostart entry is
already updated, so the next sign-in will pick up the new
tray.

![Screenshot: the Update available window showing release notes for a version and an Install button](images/tray-update-available.png)

## Tray crash logs

If the tray itself crashes, it writes a diagnostic log to:

```
%LOCALAPPDATA%\NoteControl\tray-crash-{date}.log
```

Per-day rolling, 7-day retention. If something goes wrong
(missing icon, unresponsive menu, crash on launch), check
that path first.

## Quit Tray

**Quit Tray** stops the tray app **but does NOT stop the
server**. The server is a Windows service running as
LocalSystem; it keeps running whether you're signed in or
not, and the tray is just a UI in front of it.

To stop the server, use **Stop Server** before **Quit Tray**
(or use `services.msc` if the tray isn't open).

## Screenshots needed for this page

- `images/tray-menu-full.png` — the tray icon in the
  notification area with the full right-click menu open
  showing all items.
- `images/tray-users.png` — Users window with at least 2-3
  users in the list, ideally with different roles visible
  in the Role column.
- `images/tray-update-available.png` — the Update window
  open showing release notes for a version with an Install
  button. The release notes don't have to be real text —
  any version is fine.
