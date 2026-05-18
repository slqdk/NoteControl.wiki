# Troubleshooting

Common problems and where to look. The two log locations
worth memorising are at the top — most issues are visible
there before they surface in the UI.

## Where the logs live

| Log | Path | What it has |
|---|---|---|
| **Server log** | `C:\ProgramData\NoteControl\logs\notecontrol-{date}.log` | Server-side Serilog events: HTTP requests, database operations, audit events, error stacks. Rolling daily, 30-day retention by default. |
| **Tray crash log** | `%LOCALAPPDATA%\NoteControl\tray-crash-{date}.log` | Tray app's own diagnostic log: startup, auth path results, unhandled exceptions. Rolling daily, 7-day retention. |
| **Caddy access log** | `C:\ProgramData\NoteControl\logs\caddy-access.log` | Caddy's HTTP access log if you've run `setup-https.ps1`. |
| **Install log** | `install.log` in the installer folder | Streamed during `install.ps1` runs; stays for review after. |

The fastest way to read the server log is from inside the
app: tray → **Logs…** → **Server log** tab.

## Installer issues

### "install.ps1 cannot be loaded because running scripts is disabled"

PowerShell's execution policy is blocking the script. From an
elevated PowerShell:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Or run the script with an explicit bypass:

```powershell
powershell -ExecutionPolicy Bypass -File .\installer\install.ps1
```

### "The file is blocked because it was downloaded from the internet"

Windows marked the downloaded zip as "blocked" and PowerShell
won't run scripts inside it. Either right-click `install.ps1`
→ Properties → tick **Unblock**, or run from PowerShell:

```powershell
Get-ChildItem -Recurse | Unblock-File
```

Run that from the extracted folder before retrying the
installer.

### "File copy failed: file is locked"

The previous tray is still holding open binaries in the
install folder. The installer waits 15 seconds for the tray
to exit, then gives up. To recover:

1. Open Task Manager.
2. Find any `NoteControl.Tray.exe` processes and end them.
3. Re-run `install.ps1`.

This sometimes happens when you have Visual Studio open
against the source tree — VS holds locks on `bin/` files.
Close VS and retry.

### "Service fails to start" warning at the end of install

The installer copies files and registers the service
successfully, but the post-install `sc start` doesn't make
`/health` answer within 30 seconds. Usually a configuration
problem — most commonly an invalid port in `appsettings.json`
(e.g. port already in use).

1. Open `C:\Program Files\NoteControl\server\appsettings.json`
   in a text editor.
2. Check `Network.Port` — pick a port nothing else uses.
3. From an elevated PowerShell: `sc.exe start NoteControlServer`.

If `sc start` succeeds but `/health` still doesn't answer,
read the server log:

```powershell
Get-Content "C:\ProgramData\NoteControl\logs\notecontrol-$(Get-Date -Format yyyyMMdd).log" -Tail 50
```

The exception or warning at the bottom usually says exactly
what's wrong.

## Server issues

### Tray status is "Stopped" and Start Server does nothing

Most often: the service isn't installed (e.g. you uninstalled
but didn't reinstall) or the service is in an error state.

1. Open an elevated PowerShell.
2. Run `sc.exe query NoteControlServer`.
3. If the service doesn't exist, re-run `install.ps1`.
4. If it exists but is in `STOPPED` state, try
   `sc.exe start NoteControlServer` and check the server log
   for what went wrong.

### Tray status is "Unreachable" (grey icon)

The process is visible per detection but `/health` isn't
answering. Common causes:

- **Long startup** — the server takes a few seconds to apply
  EF Core migrations on first boot or after upgrades. Wait
  15-30 seconds, the status should flip to green.
- **Port conflict** — Kestrel bound but isn't actually serving
  on the expected port. Check the server log for `Now listening
  on:` and confirm it matches the URL in
  `C:\ProgramData\NoteControl\NotesData\.server\server.url`.
- **Hung server** — the process is up but stuck. Last
  resort: tray → **Restart Server**.

### Bootstrap admin password was missed

If you missed the password line on first boot:

1. Stop the service: tray → **Stop Server**, or
   `sc.exe stop NoteControlServer` from elevated PowerShell.
2. Open `C:\Program Files\NoteControl\server\appsettings.json`.
3. Set `Auth.BootstrapAdmin.Password` to a known value.
4. **Delete `server.db`** at `C:\ProgramData\NoteControl\NotesData\server.db`.
   This is destructive — you lose all user accounts and
   permissions, but **not your notes** (those are markdown
   files on disk).
5. Start the service. A fresh bootstrap admin will be created
   with the password you set.
6. Re-create users and re-grant vault permissions. Notes
   are still on disk; use tray → **Vaults… → Register
   existing vault** to re-attach each vault.

This is the documented recovery path. There's no admin
password reset that doesn't require either stopping the
service or editing the SQLite file directly.

### Lost access — last admin was deleted

If you deleted the last admin user, you're locked out of
admin functionality. Recovery requires editing the SQLite
database by hand:

1. Stop the service.
2. Open `C:\ProgramData\NoteControl\NotesData\server.db`
   with any SQLite tool (DB Browser for SQLite is free).
3. In the `Users` table, find an existing user row and set
   their `Role` column to `admin`. Or insert a new admin
   user row by hand.
4. Restart the service.

This is intentionally clunky — the app's "you can't delete
the last admin" guard exists to make this an extremely
unusual situation.

## Web UI issues

### "ERR_CONNECTION_REFUSED" on localhost

Server isn't running, or it's running on a different port
than the URL you tried.

1. Check tray status — green icon means server's running.
2. Tray menu → **Server Settings… → Network** to see the
   actual port.
3. If you recently changed the port, you need to **restart
   the server** for it to take effect.

### "Can't reach the server from another machine on the LAN"

Default Kestrel binding is loopback only. To open it up:

1. Tray menu → **Server Settings… → Network**.
2. Tick **ExposeOnLan**.
3. Save, then **Restart Server**.
4. Check Windows Firewall isn't blocking the port — if
   needed, add an inbound rule for TCP on the port (default
   `8080`).

### Login fails with "Invalid credentials"

- **First login**: username is `admin` and the initial
  password is in the server log on first boot. See
  [Server setup](Server-Setup#first-login). If you missed
  the log line, see "Bootstrap admin password was missed"
  above.
- **Locked out from too many failures**: the server
  rate-limits login attempts and locks accounts after too
  many failures. Default lockout is 30 minutes. Either wait,
  or as another admin, go to tray **Users… → Edit** for the
  affected user, set Status to enabled and save.
- **Wrong password**: another admin can reset it from
  Users → **Reset password**.

## HTTPS / Caddy issues

### Caddy isn't getting a certificate

- **DNS not pointing here yet.** Use `nslookup hostname` or
  an online DNS checker to confirm the A record resolves to
  your machine's public IP.
- **Port 80 not reachable from the internet.** Let's Encrypt
  uses HTTP-01 challenges on port 80. From outside your
  network, try `curl http://hostname/` — you should reach
  Caddy (probably a redirect to HTTPS). If you don't, your
  router / firewall is blocking port 80.
- **Caddy not running.** Check Windows Services for the
  `caddy` service. If it's not running, start it. If it
  refuses to start, check the Application event log under
  Event Viewer.
- **Caddy access log**: `C:\ProgramData\NoteControl\logs\caddy-access.log`
  shows what hits are reaching Caddy.

### After adding a hostname, HTTPS works but the app is broken

Cookies are configured with `Secure` and `SameSite=Lax`. If
the browser is hitting a mixed scheme (some assets HTTP,
some HTTPS), the session cookie won't survive. Make sure
**RequireHttps** is on in Server Settings → Authentication
and that you're always hitting the HTTPS URL.

## Tray issues

### Tray icon doesn't appear after sign-in

Three things to check, in order:

1. Is `NoteControl.Tray.exe` running? Open Task Manager →
   Details. If it is, the icon may have been hidden by
   Windows — check the notification area "show hidden
   icons" overflow.
2. If the process isn't running, check
   `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` and
   `HKLM\…\Run\NoteControlTray` — the installer registers
   the tray under `HKLM\Run`, so it should auto-launch at
   every sign-in. If missing, re-run `install.ps1`.
3. Check the tray crash log at
   `%LOCALAPPDATA%\NoteControl\tray-crash-{date}.log`. If
   the tray is crashing at launch, the error is here.

### Tray menu is unresponsive

Tray polling sometimes hangs if the server is wedged. Right-
click → **Quit Tray**, then re-launch from
`C:\Program Files\NoteControl\tray\NoteControl.Tray.exe`.

### Tray prompts for UAC every time you Start / Stop the server

The installer's "Granting service start/stop to Authenticated
Users" step failed during install. To recover:

1. Re-run `install.ps1`. The DACL grant step is idempotent —
   running again applies it cleanly.
2. If re-running still leaves UAC prompts, an antivirus or
   GPO may be reverting the DACL change. Check Group Policy
   for service permission overrides.

## Update issues

### "Update available" but Install fails

Common causes:

- **GitHub rate-limited the release fetch.** The tray polls
  GitHub's public API; if you're behind a shared NAT with
  many other GitHub users, you can hit the unauthenticated
  rate limit. Wait an hour and retry.
- **PowerShell execution policy.** The installer is launched
  by the update flow as an elevated PowerShell. If your
  execution policy blocks signed scripts in the temp folder,
  the install will fail silently. See "install.ps1 cannot
  be loaded" above.
- **Antivirus quarantined the download.** Check your AV's
  quarantine — Defender occasionally flags self-extracting
  installers.

### After update, tray didn't relaunch

The installer's tray-launch step (step 9) tries Task
Scheduler first, then falls back to `Start-Process`. If both
fail, the new tray isn't started — but the `HKLM\Run`
autostart was already updated, so **signing out and back in
launches the new tray**. Or run
`C:\Program Files\NoteControl\tray\NoteControl.Tray.exe`
manually.

## Quick log-grab one-liner

If you need to send a bundle to someone (or just want
everything in one place), this PowerShell collects the most
useful logs into a zip on your desktop:

```powershell
$out = "$env:USERPROFILE\Desktop\nc-logs-$(Get-Date -Format yyyyMMdd-HHmmss).zip"
$logs = @(
  "C:\ProgramData\NoteControl\logs\notecontrol-$(Get-Date -Format yyyyMMdd).log",
  "$env:LOCALAPPDATA\NoteControl\tray-crash-$(Get-Date -Format yyyyMMdd).log",
  "C:\ProgramData\NoteControl\logs\caddy-access.log"
) | Where-Object { Test-Path $_ }
Compress-Archive -Path $logs -DestinationPath $out
Write-Host "Logs zipped to: $out"
```

Adjust paths if your install used non-default locations.

## Still stuck?

Open an issue at
[github.com/slqdk/NoteControl/issues](https://github.com/slqdk/NoteControl/issues)
with:

- NoteControl version (from tray → About).
- Windows version (`winver`).
- What you were trying to do.
- What happened instead.
- The relevant log excerpt (server log or tray crash log).

No screenshots needed for this page — it's reference
material, not visual.
