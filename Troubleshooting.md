# Troubleshooting

Common issues and how to fix them. Roughly grouped by where they
hit. End-user issues first; build/dev/release issues at the
bottom.

## Install / update (end users)

### "winget" is not recognized

You see this trying to install GitHub CLI or anything else via
winget. Means winget isn't on your machine — happens on older
Windows 10 builds, server SKUs, and after some upgrades.

**Fix:** install via the direct .msi instead. For GitHub CLI
specifically:

1. https://github.com/cli/cli/releases/latest → **Assets**
2. Download `gh_<version>_windows_amd64.msi`
3. Run it (defaults fine)
4. **Close all PowerShell windows and reopen** so the new PATH
   is picked up

### Windows SmartScreen warns when running install.ps1 or *.exe

Expected. NoteControl isn't code-signed; SmartScreen warns on
any unsigned executable from the internet.

**Fix:** click **More info** → **Run anyway** if you trust the
source. If you'd rather verify first:

```powershell
Get-FileHash .\NoteControl-X.Y.Z.zip
```

Compare against what you expect from the GitHub Releases page.

### "install.ps1 cannot be loaded because running scripts is disabled"

PowerShell's execution policy is locked down. Common on fresh
Windows installs.

**Fix (one-shot, just for this session):**

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\installer\install.ps1
```

**Fix (permanent, for the current user):**

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Then re-run install.ps1 normally. RemoteSigned allows local
scripts and signed remote scripts; safer than Unrestricted.

### Service installs but won't start

After `install.ps1` finishes, the `/health` probe loops a few
times then errors. The service is registered but the .exe is
crashing on launch.

**Diagnose:**

1. Windows Event Viewer → Windows Logs → Application → look for
   "NoteControlServer" entries. Stack trace usually tells the
   story.
2. `C:\ProgramData\NoteControl\logs\notecontrol-<date>.log` if
   logs got far enough to write.
3. Try running the .exe directly (not via the service) in a
   PowerShell at `C:\Program Files\NoteControl\server\` — any
   immediate stderr is more visible than from the SCM.

Common causes:

- **Port 8080 in use** — see "Port already in use" below
- **Corrupted state** — `C:\ProgramData\NoteControl\NotesData\.server\`
  has a half-written DB. Move it aside (`*.bak`) and let the
  service create a fresh one. Your vault folders are unaffected.
- **Antivirus blocking** — some AV products quarantine
  self-contained .NET binaries. Whitelist
  `C:\Program Files\NoteControl\` if so.

### Port 8080 already in use

`/health` probe fails because something else is bound to the port.

**Diagnose:**

```powershell
netstat -ano | Select-String ":8080"
# Find the PID in the last column, then:
Get-Process -Id <pid>
```

**Fix options:**

1. Stop the other process.
2. Change NoteControl's port: tray → Server Settings → Port →
   restart server. Or edit
   `C:\ProgramData\NoteControl\NotesData\.server\config.json`
   directly while the service is stopped.

### After updating, the tray still shows the old version

The tray reads `VERSION.txt` once on startup. If the installer
ran while the tray was open, the tray could still be on the old
binary too.

**Fix:** right-click tray icon → Exit. Wait 2 seconds. Re-launch
from `C:\Program Files\NoteControl\tray\NoteControl.Tray.exe`,
or from the Start menu (the installer adds a shortcut). Or just
sign out + back in to Windows — the tray's autostart entry
launches the new build fresh.

## Updater (in-app)

### "Check for updates" finds nothing, but I just published a release

Three possible causes:

1. **Release isn't marked latest.** GitHub uses `/releases/latest`,
   which the API resolves to whatever release has "Set as latest"
   ticked. If you published a pre-release, this won't surface.
   Edit the release on github.com and tick "Set as latest release".

2. **Installed version is already at or above the released
   version.** The updater compares semantic versions; equal or
   newer = "up to date".

3. **`UpdateConfig.cs` had the wrong owner/repo at build time.**
   Verify `src\NoteControl.Tray\Updates\UpdateConfig.cs` reads:
   ```csharp
   public const string Owner = "slqdk";
   public const string Repo = "NoteControl";
   ```
   then rebuild + reinstall.

### Tray's update download fails / hangs

Symptoms: progress bar stalls, or the download throws.

**Diagnose:** try downloading the same zip in a browser. Same
URL is in the GitHub Release's assets list. If the browser also
fails, it's a network / GitHub issue, not a NoteControl bug.

If the browser succeeds: drop the .zip into a known folder and
run `installer\install.ps1` from it manually. Bypasses the tray
download path entirely.

### Update installer fails partway

If `install.ps1` errors mid-update, you may be in a half-state:
old service file replaced, new one didn't write. Service won't
start.

**Recovery:** download the latest release zip manually, run
`install.ps1` from it. The installer is idempotent — re-running
over a half-state forces a clean overwrite. Vault data is
untouched throughout.

## Frontend / browser

### "Page goes blank when I click + Add RSS block"

Specifically when accessing the server over plain HTTP from
another machine (e.g. `http://gv38.slq.dk:8080`).

This is a `crypto.randomUUID is not a function` error — the
browser API is gated to **secure contexts** (HTTPS or
`localhost`). Plain HTTP on a LAN is not a secure context.

**Fix:** updated in NoteControl 0.2.x. If you're still on an
older version, update.

**Workaround if you can't update:** access the server via
`http://localhost:8080` instead of the LAN URL. Or set up a
reverse proxy (Caddy) with HTTPS in front — see the `deploy/`
folder in the source.

### Tree font / size changes don't apply

Browser caching. After changing settings:

1. **Hard-refresh:** `Ctrl+Shift+R` (Chrome / Firefox) or
   `Ctrl+F5` (most browsers).
2. If still not applied: open DevTools (F12) → Network tab →
   tick "Disable cache" → reload.

### `localStorage` settings disappeared

Could be:

- Browser private/incognito mode (storage is per-session)
- Browser cleaned up storage for the site (Chrome's "delete
  cookies and site data" includes localStorage)
- Different browser
- Different machine

NoteControl deliberately stores per-browser preferences (tree
style, gradients, note defaults, etc.) in localStorage rather
than on the server. The server-side data (notes, vaults) is
unaffected — you just need to re-tick the popover settings.

## Data / backup

### "I deleted a note. Can I get it back?"

Yes, if it's recent.

When you delete a note via the UI, the file is moved to
`{vault}\.notesapp\trash\` rather than actually deleted. To
restore: open the trash folder in Explorer, move the .md back to
its original location (or anywhere in the vault).

Trash isn't auto-emptied — you can keep deleted notes around
indefinitely. To purge: just delete the trash folder's contents.

### "I deleted a vault. Can I get it back?"

Half-yes.

`Delete vault` in the tray:

1. Removes the database row
2. Removes all permissions
3. Renames the on-disk folder to `<vault>.deleted` (sibling of
   the original)

So the markdown files still exist on disk. To restore:

1. Tray → Vaults → **Register…**
2. Point at the path with `.deleted` removed (rename the folder
   first)
3. The vault re-appears with its index rebuilt from disk

### "I want to back up everything"

Stop the server (tray → Server status → Stop), then copy
`C:\ProgramData\NoteControl\NotesData\` somewhere safe. Restart
the server.

The tray's Backups window automates this on a schedule.

---

# For developers

The remaining sections are about building, testing, and shipping
NoteControl — not relevant for end users. See [Build](Build) and
[Release](Release) for the happy paths.

## Build / dev

### `dotnet publish` fails with "the file is being used by another process"

Usually means the tray or server is still running and holding
locks on the .exe files in `bin\` or the previous publish output.

**Fix:**

```powershell
# Check what's running
Get-Process NoteControl* -ErrorAction SilentlyContinue

# Kill any tray
Get-Process NoteControl.Tray | Stop-Process -Force

# If the service is registered, stop it
sc.exe stop NoteControlServer
```

Then rebuild.

### `npm run build` fails on TypeScript errors after pulling latest

If the error references a file you haven't touched, the project
likely added a new dependency or changed a type signature.

**Fix:**

```powershell
cd src\NoteControl.Frontend
npm install
npm run build
```

`npm install` syncs `package.json` against `node_modules`. Most
"missing module" errors disappear after this.

### Vite dev server proxies fail

If the Vite dev server at http://127.0.0.1:5173 can't reach the
backend, you'll see network errors in the browser console for
`/api/*` requests.

**Fix:** make sure the backend is actually running on port 8080.
The Vite proxy assumes that. If you've changed the port:

```
src\NoteControl.Frontend\vite.config.ts
```

Update the proxy target to match. (Don't commit the change unless
you've also updated the production-build assumptions.)

## Release

### `publish.ps1 -Release` refuses on a dirty tree

You've made local changes that aren't committed. The script
won't release a build that doesn't match what's on GitHub.

**Fix:**

```powershell
git status
git add .
git commit -m "WIP changes"
git push
```

Or if you don't want to commit them yet:

```powershell
git stash --include-untracked
.\publish.ps1 -Version X.Y.Z -Release
git stash pop
```

### The release tag was created but `gh release create` failed

`publish.ps1 -Release` tries to roll the tag back, but if both
your network drops AND the rollback push fails, you'll have an
orphan tag on origin.

**Fix:**

```powershell
git tag -d v0.2.6
git push origin :refs/tags/v0.2.6
.\publish.ps1 -Version 0.2.6 -Release
```

### `gh: command not found` after install

Installer added `gh` to PATH but your existing PowerShell hasn't
picked it up. **Close all PowerShell windows and reopen.**

If still missing after a fresh window, manually verify the
install:

```powershell
Test-Path "C:\Program Files\GitHub CLI\gh.exe"
```

If True but not on PATH, the installer's PATH update didn't
land. Add it manually:

```powershell
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Program Files\GitHub CLI",
    "User"
)
```

Then close + reopen PowerShell again.

## See also

- [Install and Update](Install-and-Update)
- [Usage](Usage)
- [Build](Build)
- [Release](Release)
- [GitHub Issues](https://github.com/slqdk/NoteControl/issues)
  for anything not covered here
