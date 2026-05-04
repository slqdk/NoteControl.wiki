# Build

> Audience: developers / future-Soren who want to build NoteControl
> from source or run it in dev mode. End-user install is on
> [Install and Update](Install-and-Update); shipping a release is
> on [Release](Release).

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Visual Studio 2022 | 17.x | Workloads: *.NET desktop development*, *ASP.NET and web development* |
| .NET SDK | 8.0 | Bundled with VS2022 |
| Node.js | 20+ | npm comes with it |
| Git | any recent | for source control |

To verify:

```powershell
dotnet --version    # → 8.x.x
node -v             # → v20.x.x or higher
npm -v              # → 10.x.x
git --version       # → 2.x.x
```

> _Screenshot the dotnet/node/npm version output._

## Clone

```powershell
cd C:\Users\<you>\source\repos
git clone https://github.com/slqdk/NoteControl.git
cd NoteControl
```

## Open in Visual Studio

`File → Open → Project/Solution → NoteControl.sln`. Four projects:

| Project | Type | What it does |
|---|---|---|
| `NoteControl.Server` | ASP.NET Core 8 | The API + Kestrel + EF Core + SQLite + Serilog. Hosts the frontend's static bundle in production. |
| `NoteControl.Tray`   | WPF (.NET 8)   | The Windows tray app + admin windows. |
| `NoteControl.Shared` | Class library  | DTOs shared between server and tray. |
| `NoteControl.Tests`  | xUnit          | Server-side tests. |

The frontend (`src\NoteControl.Frontend\`) is a separate npm
project — VS2022 shows it as a Solution Folder with key files
pinned for easy editing, but the actual builds are driven by Vite.

## Run in dev mode

You'll want **two terminals** running side by side.

### Terminal 1 — backend

In Visual Studio, set `NoteControl.Server` as the startup project,
press `F5`. Or in PowerShell:

```powershell
cd src\NoteControl.Server
dotnet run
```

Server binds to `http://127.0.0.1:8080` by default. The first
launch creates `dev-data\` next to the project with a fresh SQLite
DB and a default admin user.

### Terminal 2 — frontend

```powershell
cd src\NoteControl.Frontend
npm install              # only the very first time
npm run dev
```

Vite serves at http://127.0.0.1:5173 with hot reload, and proxies
`/api/*` and `/health` to the backend on 8080. Open the Vite URL,
not the backend's. Frontend changes hot-reload; backend changes
need an F5 restart.

### Optional — tray

To exercise the full app loop, also build and run
`NoteControl.Tray`. It picks up the running backend via the
loopback URL and `tray.token` file, so no special config needed
in dev mode.

## Where things live in the source tree

```
NoteControl\
├── src\
│   ├── NoteControl.Server\         ← backend
│   │   ├── Vaults\                 ← vault CRUD + sample data
│   │   ├── Notes\                  ← note CRUD + frontmatter
│   │   ├── Auth\                   ← session + admin
│   │   ├── Search\                 ← FTS5 indexer
│   │   ├── Audit\                  ← audit log
│   │   ├── Backups\                ← backup/restore
│   │   ├── Bootstrap\              ← first-run admin user
│   │   └── Program.cs
│   ├── NoteControl.Tray\           ← WPF
│   │   ├── Admin\Windows\          ← all admin dialogs
│   │   ├── Updates\                ← in-app updater
│   │   └── App.xaml.cs
│   ├── NoteControl.Frontend\       ← React + Vite + TipTap
│   │   ├── src\components\         ← UI components
│   │   ├── src\editor\             ← TipTap extensions (callouts, ST highlighter, slash menu)
│   │   ├── src\pages\              ← route-level pages
│   │   ├── src\settings\           ← per-browser preferences
│   │   └── src\tree\               ← folder tree state + style
│   ├── NoteControl.Shared\         ← DTOs both server and tray reference
│   └── NoteControl.Tests\          ← xUnit
├── installer\
│   ├── install.ps1                 ← runs on the target machine
│   └── uninstall.ps1
├── deploy\                         ← Caddy etc.
├── docs\
│   └── NoteControl-Spec.md         ← full design spec (intent vs reality)
└── publish.ps1                     ← build + zip + (optionally) release
```

## What the editor uses

The frontend is React + Vite + TipTap. Notable extensions in
`src\editor\`:

| File | What it does |
|---|---|
| `CalloutExtension.ts` | The 5-variant callout. Stored as raw HTML for clean round-trip. |
| `CodeBlockWithTitle.ts` | Code block with an editable language label above. |
| `structuredText.ts` | highlight.js grammar registration for ST. |
| `SlashMenuExtension.ts` | Full slash-menu plumbing. |
| `slashMenuItems.ts` | The actual items in the menu. |
| `ImageWithControls.ts` | Click-select + drag-resize for images. |
| `AssetPasteExtension.ts` | Paste handler that uploads to `{note}.assets/`. |

If you want to extend the editor, those are the files to read first.

## Tests

```powershell
dotnet test
```

Runs `NoteControl.Tests`. Frontend tests don't exist yet — the
project's small enough that manual testing has been the norm.

## Building a publishable distribution

That's [Release](Release).

## Common dev-time issues

See the **Build / dev** section of [Troubleshooting](Troubleshooting).
