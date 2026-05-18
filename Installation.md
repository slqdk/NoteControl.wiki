# Installation

NoteControl ships as a release zip from GitHub Releases. You
extract it, run a PowerShell installer as admin, and the
installer takes care of the rest — Windows service registration,
file copying, autostart, ACLs, and starting the server.

## Requirements

- **Windows 10 or Windows 11** (or Windows Server 2019+). The
  server is a self-contained .NET 8 publish — you do **not**
  need to install .NET separately.
- **PowerShell 5.1 or later** (built in to Windows 10+).
- **Administrator access** on the machine — the installer
  registers a Windows service.
- **A free TCP port** for the server. Default is `8080`; you
  can change it during or after install.
- **About 200 MB of disk space** for the install itself, plus
  whatever your notes need.

Optional, only if you want HTTPS with a public hostname:

- A **DNS A record** pointing a hostname at the machine.
- **Ports 80 and 443 reachable** from the public internet (for
  Let's Encrypt's HTTP-01 challenge). Caddy ships bundled in
  the repo's `deploy/` folder and runs as a separate optional
  service — see the [HTTPS feature page](Features-HTTPS).

## Download

Grab the latest release zip from
[github.com/slqdk/NoteControl/releases](https://github.com/slqdk/NoteControl/releases).
The file is named `NoteControl-vX.Y.Z.zip`.

## Install

1. **Extract the zip** somewhere convenient (e.g. your
   Downloads folder). The folder inside has this layout:

   ```
   NoteControl-vX.Y.Z/
     installer/
       install.ps1
       uninstall.ps1
     server/
       NoteControl.Server.exe
       ...
     tray/
       NoteControl.Tray.exe
       ...
     VERSION.txt
   ```

2. **Unblock the scripts.** Windows marks files downloaded
   from the internet with a "blocked" flag that PowerShell
   refuses to execute. Right-click `install.ps1` →
   **Properties** → tick **Unblock** at the bottom → OK.
   (Or, in PowerShell as admin from the extracted folder:
   `Get-ChildItem -Recurse | Unblock-File`.)

3. **Open PowerShell as Administrator.** Right-click the
   Start menu → **Windows PowerShell (Admin)** or **Terminal
   (Admin)** on Windows 11.

4. **Navigate to the extracted folder** and run the
   installer:

   ```powershell
   cd C:\Path\To\NoteControl-vX.Y.Z
   .\installer\install.ps1
   ```

   That's it for the default install. If you want to customise
   paths or service name, the installer takes optional
   parameters:

   ```powershell
   .\installer\install.ps1 `
       -InstallDir "C:\Program Files\NoteControl" `
       -DataRoot "D:\NoteControlData" `
       -ServiceName "NoteControlServer"
   ```

   - `-InstallDir` — where the binaries go. Default
     `C:\Program Files\NoteControl`.
   - `-DataRoot` — where your notes go. Default
     `C:\ProgramData\NoteControl\NotesData`.
   - `-ServiceName` — the Windows service name. Default
     `NoteControlServer`.

![Screenshot: PowerShell window showing install.ps1 running, with the phase headers visible](images/install-running.png)

## What the installer does

The installer runs in named phases and streams progress to
both the console and `install.log` in the installer folder:

1. **Stops any running components** — kills any running
   server service and tray process so file copies don't
   fail on locked files.
2. **Copies files to InstallDir** — your binaries land here.
3. **Registers tray autostart** — adds an
   `HKLM\…\Run\NoteControlTray` value so the tray launches
   at sign-in.
4. **Prepares the data root** — creates the data folder and
   logs directory if missing. Existing data is left alone.
5. **Configures the Windows service** — creates the
   `NoteControlServer` service running as `LocalSystem`,
   auto-start.
6. **Grants service start/stop to Authenticated Users** —
   widens the service's DACL so the un-elevated tray can
   start and stop the server without a UAC prompt every time.
7. **Starts the service** — and probes `/health` for up to
   30 seconds to confirm it's actually serving.
8. **Registers the uninstaller** — adds an Add/Remove
   Programs entry that points at `uninstall.ps1`.
9. **Launches the tray** — so the icon shows up in your
   notification area immediately, without waiting for a
   sign-out.

The installer is **idempotent**: re-running it upgrades an
existing install in place. The data folder is never touched
by re-runs.

## After install

The tray icon should appear in your notification area. The
icon colour tells you the server state:

- **Green** — server running, healthy.
- **Red** — server stopped.
- **Amber** — start / stop / restart in flight.
- **Grey** — process visible but `/health` not yet answering.

Left-click the icon to open NoteControl in your browser.
Right-click for the admin menu.

The first time you open the web UI, you'll see a login screen.
The username is `admin` and the initial password is in the
server log — see [Server setup](Server-Setup) for details.

## Upgrading

When a new release is available, the **tray's "Check for
updates…" menu item** changes to **"Update available: vX.Y.Z"**.
Click it, then click **Install** in the update window. The
updater downloads the release, extracts it, and re-runs
`install.ps1` for you — the service is stopped, files are
replaced, the service restarts, and a fresh tray launches.

You can also upgrade manually by downloading a new release
zip and re-running `install.ps1`. The installer detects an
existing install and updates in place.

## Uninstalling

Two ways:

- **From Settings → Apps → Installed apps**, find
  "NoteControl" and click **Uninstall**.
- **From PowerShell** (as admin), run
  `& "C:\Program Files\NoteControl\uninstall.ps1"`.

By default, the uninstaller **leaves your data alone**. If
you also want the data folder gone, add `-RemoveData`:

```powershell
& "C:\Program Files\NoteControl\uninstall.ps1" -RemoveData
```

You'll be prompted to confirm. Pass `-Force` to skip the
prompt.

## Screenshots needed for this page

- `images/install-running.png` — a PowerShell window showing
  `install.ps1` mid-run, with at least 2-3 of the phase
  headers visible (e.g. "Copying files to InstallDir",
  "Configuring Windows service", "Starting service").
