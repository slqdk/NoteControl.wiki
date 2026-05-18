# Server setup

This page picks up where [Installation](Installation) left off.
The installer has finished, the service is running, and the
tray icon is in your notification area. From here it's all
done in the tray and the web UI.

## First login

NoteControl creates one **bootstrap admin user** the first
time the server starts against an empty database. The default
username is `admin` and the password is generated randomly
and printed once to the server log.

To find the password:

1. Right-click the tray icon → **Logs…**
2. Switch to the **Server log (Serilog)** tab.
3. Look for a line like:
   `Bootstrap admin password generated: <password>`

   It's logged at **Information** level on first boot, and
   only on first boot. If you miss it, the password is
   gone — but the log file is on disk at
   `C:\ProgramData\NoteControl\logs\notecontrol-{date}.log`
   so you can grep it there.

You can also pre-set the password before the first start by
editing `appsettings.json` and putting a value in
`Auth.BootstrapAdmin.Password`. Recommended only for
unattended installs; for a normal install the random
password is easier.

![Screenshot: tray Logs window with the Server log tab open, showing the bootstrap password line](images/logs-bootstrap-password.png)

## Opening the web UI

Left-click the tray icon. Your default browser opens at the
tray's resolved URL (loopback by default, e.g.
`http://127.0.0.1:8080`).

Log in as `admin` with the bootstrap password. **Change it
immediately** — Account menu → Change password.

![Screenshot: NoteControl login screen at http://127.0.0.1:8080](images/login.png)

## The tray menu

Right-click the tray icon to see the admin menu:

```
● Running                       (live status, see Features-Tray)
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

The status item at the top updates live as the server's
state changes. Full details of each menu item are on the
[Tray feature page](Features-Tray).

![Screenshot: tray menu open, showing all items](images/tray-menu.png)

## Creating your first vault

The bootstrap admin can use any vault they create or have
been granted access to, but **does not** automatically have
access to other users' vaults — every vault has explicit
permissions.

1. Tray menu → **Vaults…**
2. Click **Create vault**.
3. Pick a **name** (human-readable label, e.g. "Work notes").
4. Pick an **on-disk path** — this is the folder where your
   `.md` files will live. Default is under your DataRoot.
5. Pick an **owner** — usually yourself.
6. Click **Create**.

The new vault has zero notes. If you want to start with some
example content to play with, select the vault and click
**Install sample data**. This drops a small "Welcome" and
"Examples" folder structure into the vault. See the
[Sample data feature page](Features-Sample-Data) for what's
included.

![Screenshot: tray Vaults window after creating one vault](images/vaults-window.png)

## Configuring the network

By default the server listens on `http://127.0.0.1:8080`
(loopback only). To reach NoteControl from another machine
on your LAN, you have to either expose Kestrel directly or
put a reverse proxy in front of it.

**Option 1: expose Kestrel on the LAN**

1. Tray menu → **Server Settings…**
2. **Network** tab.
3. Tick **ExposeOnLan**. Kestrel will rebind to all
   interfaces on the next service restart.
4. Optionally set **PublicUrl** to whatever hostname / port
   you'll use to reach the server from elsewhere (used only
   for display and for outbound links in emails).
5. Save, then **Restart Server** from the tray menu.

**Option 2: use Caddy in front for HTTPS**

This is the better option if you want a public hostname with
TLS. Setup is a one-time `setup-https.ps1` run, after which
you manage hostnames from the **HTTPS** tab in Server
Settings. The [HTTPS feature page](Features-HTTPS) walks
through it.

![Screenshot: Server Settings window, Network tab](images/server-settings-network.png)

## Other Server Settings tabs

Server Settings is a tabbed window. Tab order matters because
users navigate by position:

1. **Storage** — DataRoot path. Read-only display
   (configurable only via `appsettings.json`).
2. **Network** — Kestrel port, ExposeOnLan toggle, PublicUrl.
3. **HTTPS** — multi-line list of public hostnames Caddy
   should serve. Requires `setup-https.ps1` to have been
   run once.
4. **Authentication** — session timeouts, password rules,
   rate-limiting knobs, bootstrap admin (display-only after
   first start).
5. **Email (SMTP)** — SMTP host/port/credentials and a
   "Send test email" button.
6. **Backups** — backup target path, daily run time,
   retention counts.
7. **Logging** — minimum log level, retention days for the
   rolling log files.

Most settings apply immediately on save without a service
restart. The exceptions (port change, ExposeOnLan toggle)
are called out in the tab's UI text.

## Screenshots needed for this page

- `images/logs-bootstrap-password.png` — Logs window, Server
  log tab, with the "Bootstrap admin password generated"
  line visible. **Blur the actual password.**
- `images/login.png` — the web UI login screen.
- `images/tray-menu.png` — right-click tray menu fully open.
- `images/vaults-window.png` — tray Vaults window with at
  least one vault created.
- `images/server-settings-network.png` — Server Settings
  window, Network tab.
