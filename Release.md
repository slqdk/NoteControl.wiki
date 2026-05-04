# Release

> Audience: developers who can push to the repo. End-user updating
> is on [Install and Update](Install-and-Update); building from
> source is on [Build](Build).

## TL;DR

```powershell
.\publish.ps1 -Version 0.2.6 -Release
```

That builds frontend + server + tray, zips it, tags `v0.2.6`,
pushes the tag, and creates a GitHub Release with the zip
attached. Within 24 hours every installed instance sees
"Update available: 0.2.6" in its tray.

## What `publish.ps1` produces

```
dist\NoteControl-X.Y.Z\
  server\
    NoteControl.Server.exe
    appsettings.json
    wwwroot\              ← Vite build inlined here
      index.html
      assets\
    ... bundled .NET runtime + native libs ...
  tray\
    NoteControl.Tray.exe
    ...
  installer\
    install.ps1
    uninstall.ps1
  VERSION.txt
```

Self-contained — no .NET runtime install needed on the target
machine. Optionally also produces `dist\NoteControl-X.Y.Z.zip` if
`-Zip` is passed (or `-Release`, which implies `-Zip`).

## Flags

```
-Version <X.Y.Z>      required
-Configuration        Debug | Release (default Release)
-Runtime              default win-x64
-Zip                  also produce a .zip alongside dist\
-SkipFrontend         skip npm build (faster iteration)
-SkipTray             skip tray publish
-Release              tag + push + publish to GitHub (implies -Zip)
-Prerelease           with -Release, mark as pre-release on GitHub
```

## What `-Release` does, step by step

1. **Pre-flight checks** (all done up front — fail in seconds, not
   minutes):
   - `dotnet`, `node`, `npm`, `gh` all on PATH
   - `gh auth status` returns 0
   - Working tree is clean (no uncommitted changes)
   - Tag `v<Version>` doesn't exist locally
   - Tag `v<Version>` doesn't exist on origin
2. **Build** — frontend → server → tray → zip.
3. **Tag** — `git tag -a v<Version> -m "Release <Version>"` at HEAD.
4. **Push** — `git push origin v<Version>`.
5. **Publish** — `gh release create v<Version> dist\NoteControl-<Version>.zip --title "Release <Version>" --notes "" --target HEAD`.
6. **Roll back** the tag if step 5 fails (so the next attempt
   doesn't trip over a half-published state).

The release ends up on github.com titled "Release X.Y.Z" with the
zip attached and an empty body.

> _Screenshot the publish.ps1 output ending in "Release v0.2.6 published."_

## Editing release notes after publishing

The body is intentionally empty — the script doesn't try to
write notes for you. To add a description (which the in-app
updater dialog will show users):

1. https://github.com/slqdk/NoteControl/releases
2. Click the release → pencil icon (top right)
3. Type into the description box → "Update release"

Edits propagate to the GitHub API immediately; the next tray poll
picks them up.

## Pre-release builds

```powershell
.\publish.ps1 -Version 0.2.7-rc1 -Release -Prerelease
```

The tray's auto-update uses `/releases/latest`, which excludes
pre-releases unless ALL recent releases are pre-releases. So this
is safe for staged rollouts: ship as `-Prerelease`, test it on
your own machine, then publish a normal release when you're
confident.

## Installing GitHub CLI

Required for `publish.ps1 -Release`. Two paths:

### Option A: winget (preferred, when it works)

```powershell
winget install --id GitHub.cli --accept-source-agreements --accept-package-agreements
```

If `winget` isn't recognized on your machine, use Option B.

### Option B: direct .msi (always works)

1. Open https://github.com/cli/cli/releases/latest
2. Scroll to **Assets**. Download `gh_<version>_windows_amd64.msi`.
3. Double-click; defaults are fine.
4. **Close all PowerShell windows and reopen** so the new PATH
   gets picked up.

### Authenticate

```powershell
gh auth login
```

Pick: **GitHub.com** → **HTTPS** → **Login with a web browser**.
You'll get an 8-character code, browser opens, paste, authorize.

Verify:

```powershell
gh auth status
```

Should show "Logged in to github.com as slqdk".

## Without `gh` — manual release

If you can't install `gh` CLI for whatever reason:

```powershell
.\publish.ps1 -Version 0.2.6 -Zip
```

Then on github.com:

1. https://github.com/slqdk/NoteControl/releases/new
2. Choose tag → type `v0.2.6` → "Create new tag on publish"
3. Title: `Release 0.2.6`
4. Drag `dist\NoteControl-0.2.6.zip` into the assets box
5. Set as latest release ✓
6. Publish release

Same end result, more clicks. The in-app updater can't tell the
difference between an automated and a manual release.

## What happens on every installed instance afterwards

Within 24 hours of the release going live, every installed
instance's tray hits the GitHub API
(`/repos/slqdk/NoteControl/releases/latest`), notices the new
version is greater than its `VERSION.txt`, and shows
**"Update available: X.Y.Z"** in the tray menu.

When the user clicks it:

1. Tray downloads the zip from the release into `%TEMP%`.
2. Extracts.
3. Runs `installer\install.ps1` from the new zip with elevation
   (UAC prompt).
4. The installer stops the running service, replaces files in
   `C:\Program Files\NoteControl\`, restarts the service,
   launches the new tray.
5. About 30 seconds end-to-end. Vault data untouched.

## Recovering from a failed release

If `gh release create` failed AFTER the tag was pushed (network
hiccup, auth expired, etc.), `publish.ps1` tries to roll the tag
back. If both the create AND the rollback push fail (rare), you
get an orphan tag on origin.

To clean up:

```powershell
git tag -d v0.2.6                            # local
git push origin :refs/tags/v0.2.6            # origin
.\publish.ps1 -Version 0.2.6 -Release        # retry
```

## Versioning convention

NoteControl uses semantic-version-ish strings: `MAJOR.MINOR.PATCH`,
optionally with `-rc1`, `-beta`, etc. for pre-releases. The
updater compares numerically with pre-release suffix awareness
(see `src\NoteControl.Tray\Updates\SemanticVersion.cs`).

The version string is ONLY in `VERSION.txt`. csproj `<Version>`
fields are not auto-bumped — assembly versions stay at whatever
the projects say. If you care about that, add a step to
`publish.ps1`.

## Recommended workflow

```powershell
# 1. Make changes, commit, push.
git add .
git commit -m "Add foo feature"
git push

# 2. (Optional) update CHANGELOG.md or README.md.
notepad CHANGELOG.md
git add CHANGELOG.md
git commit -m "Changelog for 0.2.6"
git push

# 3. Release.
.\publish.ps1 -Version 0.2.6 -Release
```

Steps 1 and 2 can be combined; the only requirement is that the
working tree be clean when step 3 runs.
