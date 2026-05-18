# HTTPS with Caddy

Optional public-hostname setup. Run a one-time script to
install Caddy as a Windows service, then manage hostnames
from the tray's HTTPS tab. Caddy handles TLS termination via
Let's Encrypt — you get auto-renewing certs without thinking
about them.

This is **opt-in**. NoteControl doesn't require Caddy — if
you're running it on a LAN only or behind a different reverse
proxy (your own nginx, a VPN, a Cloudflare tunnel), skip this
page entirely.

![Screenshot: Server Settings window, HTTPS tab, showing a couple of hostnames in the text box and the Save button](images/https-tab.png)

## What you need

- A **DNS A record** pointing the hostname at your machine's
  public IP. Required *before* you add the hostname in the
  tray — Let's Encrypt verifies the hostname via the
  HTTP-01 challenge, so DNS has to resolve and the machine
  has to be reachable.
- **Ports 80 and 443** reachable from the public internet
  (forwarded through any router, opened in any firewall).
  Port 80 for Let's Encrypt's verification; port 443 for
  the actual HTTPS traffic.
- **The bundled `caddy.exe`** from the release `deploy/`
  folder. (Caddy is included in the source repo, not in the
  release zip — see "Where to get caddy.exe" below.)

## One-time setup

`setup-https.ps1` lives in the source repo's `deploy/`
folder. It's a deliberate **one-time, opt-in** script — not
part of the regular install.

1. Clone or download the source repo to get the `deploy/`
   folder. The script and `caddy.exe` are inside.
2. Open PowerShell as Administrator.
3. From the `deploy/` folder:

   ```powershell
   .\setup-https.ps1
   ```

What it does:

1. Copies the bundled `caddy.exe` to
   `C:\Program Files\Caddy\`.
2. Creates a Windows service named **`caddy`** that runs
   `caddy run --config C:\ProgramData\NoteControl\caddy\Caddyfile`
   on startup.
3. Opens Windows Firewall inbound ports **80** and **443**.
4. Starts the Caddy service.

After this, you'll have two services running side by side:

- `NoteControlServer` — your app server on loopback.
- `caddy` — the reverse proxy on ports 80 and 443.

## Adding a hostname

After `setup-https.ps1` has run:

1. Tray menu → **Server Settings…**
2. **HTTPS** tab.
3. Type one hostname per line in the text box, e.g.:

   ```
   notes.example.com
   nc.example.com
   ```

4. **Save**.

NoteControl writes a new `Caddyfile` at
`C:\ProgramData\NoteControl\caddy\Caddyfile` and tells Caddy
to **reload** (not restart) — applied without dropping
connections. Caddy then negotiates a TLS certificate from
Let's Encrypt for each hostname (this takes 30-60 seconds
the first time per hostname).

After the cert is issued, visit
`https://notes.example.com` in any browser. You get the
NoteControl login page over a real publicly-trusted HTTPS
connection.

## Removing a hostname

Same place — delete the line from the HTTPS tab text box,
Save. Caddyfile is regenerated, Caddy reloads, the hostname
stops being served. The Let's Encrypt cert stays in Caddy's
data folder; it'll just expire and be removed later.

## What gets generated

The auto-generated Caddyfile lives at:

```
C:\ProgramData\NoteControl\caddy\Caddyfile
```

You can read it to see what NoteControl wrote, but don't
hand-edit it — the file is rewritten every time you save the
HTTPS tab, so your edits will be lost. If you need a more
complex Caddy config than the HTTPS tab supports, you'd want
to skip the tab entirely and manage `Caddyfile` yourself.

## Logs

Caddy's access log goes to:

```
C:\ProgramData\NoteControl\logs\caddy-access.log
```

Caddy itself logs to the Windows Application event log
(visible in Event Viewer under "Application"). If certificate
issuance fails, that's where the error shows up.

## When NOT to use this

Caddy is great for the common case ("I want one or two public
hostnames with auto-renewing TLS"). It's the wrong tool when:

- **You're already behind a reverse proxy you control.** If
  you have nginx, Caddy, or Traefik elsewhere handling TLS
  for your other services, point it at NoteControl's loopback
  Kestrel and skip the bundled Caddy entirely.
- **You only need LAN access.** If nobody outside your LAN
  needs to reach NoteControl, you don't need HTTPS at all —
  just tick **ExposeOnLan** in the Network tab and use
  `http://<machine>:8080`.
- **You're behind a VPN.** Same as above. The traffic between
  you and the machine is already encrypted; Caddy would be
  redundant.

## Where to get `caddy.exe`

`caddy.exe` is included in the source repo at
`deploy/caddy.exe`. It's pinned to a specific Caddy version
that's been tested with NoteControl's config-regeneration
logic. If you want a newer Caddy, you can drop a different
`caddy.exe` into `C:\Program Files\Caddy\` after setup —
NoteControl just calls `caddy reload` against whatever's
there.

The bundled Caddy is not included in release zips because
it adds size and most users don't need it. Get it from the
[repo's `deploy/` folder on GitHub](https://github.com/slqdk/NoteControl/tree/master/deploy).

## Screenshots needed for this page

- `images/https-tab.png` — Server Settings window with the
  HTTPS tab active, showing 1-2 example hostnames in the
  text box and the Save button at the bottom. Use a clearly-
  fake hostname like `notes.example.com` so it's obviously
  illustrative.
