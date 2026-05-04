# Install and Update

> _Add a screenshot of the tray icon + menu after installing._

## Requirements

- **Windows 10 (1809+) or Windows 11**, x64.
- **Administrator rights** for the install (it registers a
  Windows Service and writes to `Program Files`).
- A free TCP port for the web UI. Default is 8080; you can change
  it after install via the tray's Server Settings window.

You don't need .NET, Node, or any other runtime preinstalled.
NoteControl ships self-contained.

## Install

1. **Download the latest release zip** from
   [Releases](https://github.com/slqdk/NoteControl/releases/latest).
   The asset is named `NoteControl-X.Y.Z.zip` and is around
   80–150 MB.

2. **Extract** it anywhere convenient (Downloads is fine).

3. **Open an elevated PowerShell.**
   - Press `Win` → type "powershell"
   - Right-click "Windows PowerShell" → **Run as administrator**

4. **Run the installer:**
   ```powershell
   cd "$HOME\Downloads\NoteControl-X.Y.Z"
   .\installer\install.ps1
   ```

5. **Wait for "Install complete."** — about 30 seconds. The script:
   - Copies binaries to `C:\Program Files\NoteControl\`
   - Registers `NoteControlServer` as a Windows Service (auto-start)
   - Adds the tray to startup so it launches at any user's login
   - Creates an Add/Remove Programs entry
   - Probes `http://127.0.0.1:8080/health` to verify the service
     came up before finishing

6. **Open** http://localhost:8080 in your browser. The tray icon
   appears in the system tray near the clock; right-click it for
   admin options including creating users.

> _Add a screenshot of the install.ps1 output ending in "Install complete."_

## Where things live on disk

| Path | What's there |
|---|---|
| `C:\Program Files\NoteControl\` | Binaries (server + tray + installer scripts + VERSION.txt) |
| `C:\ProgramData\NoteControl\NotesData\` | **Your data** — vault folders. Back this up. |
| `C:\ProgramData\NoteControl\NotesData\users\<name>\<vault>\` | A user's personal vault |
| `C:\ProgramData\NoteControl\NotesData\shared\<vault>\` | Shared vaults across users |
| `C:\ProgramData\NoteControl\NotesData\.server\` | Server state: db, CSRF key, tray.token, server.url |
| `C:\ProgramData\NoteControl\logs\` | Daily Serilog files |

The installer never touches anything under `ProgramData`. That's
your data — uninstalling or upgrading won't wipe it. To back up:
copy the `NotesData` folder.

## Updating

> _Screenshot the tray menu showing "Update available: X.Y.Z"._

The tray polls GitHub Releases at startup and once every 24 hours.
When it finds a release newer than the installed version, the
tray menu shows **"Update available: X.Y.Z"**.

### What clicking "Install update" does

1. Downloads `NoteControl-X.Y.Z.zip` from the GitHub Release into
   `%TEMP%`.
2. Extracts it.
3. Runs `installer\install.ps1` from the new zip with elevation
   (UAC prompt).
4. The installer stops the running service, replaces files in
   `Program Files`, restarts the service, and launches the new
   tray.
5. About 30 seconds end-to-end. **No reboot needed.** Vault data
   is never touched.

### Manual check

Don't want to wait for the daily auto-poll? Right-click the tray
icon → **About** → **Check for updates**. Same code path.

## Updating manually with a fresh zip

Re-running `installer\install.ps1` from a newer release zip is
identical to clicking the in-app update — same script, same
upgrade-in-place behaviour. Useful when:

- The tray isn't running (e.g. you're testing on a fresh user
  account)
- You want to skip ahead to a specific version

## Uninstall

Two options:

### Add/Remove Programs

`Settings → Apps → NoteControl → Uninstall`. GUI trigger for the
same script.

### Elevated PowerShell

```powershell
& "C:\Program Files\NoteControl\uninstall.ps1"
```

By default, this:
- Stops the service and removes its registration
- Removes the tray's autostart entry
- Removes the Add/Remove Programs entry
- Deletes `C:\Program Files\NoteControl\`
- **Preserves** `C:\ProgramData\NoteControl\` (your data)

To also remove vault data, pass `-RemoveData`:

```powershell
& "C:\Program Files\NoteControl\uninstall.ps1" -RemoveData
```

It will ask you to type **DELETE** (literally those six letters)
to confirm. Permanent — no recycle bin.
