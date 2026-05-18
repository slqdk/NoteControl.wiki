# Dashboards

Each vault holds one or more named **dashboards** — free-
floating canvases of widgets. Drag widgets around, resize them,
arrange whatever you like. Useful as a vault startpage, a
status board, or a workspace for ongoing reference info.

![Screenshot: a dashboard with one RSS feed block, one task area with a few sticky notes, and one links block all visible at once](images/dashboard-overview.png)

## Four widget types

### RSS feed block

Displays a feed via the server's RSS proxy. Drag the header to
move; bottom-right handle to resize. Gear icon opens per-block
settings (feed URL, title, max items).

### Task area

A titled box containing draggable sticky notes. Each sticky
has:

- A **checkbox** (done state, visual only).
- A **one-line headline**.
- A **multi-line content textarea**.
- A **gear menu** with colour options.

Sticky notes come in a fixed palette of colours. Yellow is
the default. Notes are independently draggable within their
task area.

### Links block

A list of link entries — up to 10 per block. Two modes,
toggled from the gear menu:

- **View mode** (default): rows are read-only. Each row shows
  an optional thumbnail on the left, then the bold title and
  a muted description line. Clicking a row opens the URL in
  a new tab.
- **Edit mode**: the block gets an accent-coloured border as a
  visual cue. Click a row to open its inline editor (title /
  description / URL). On blurring the URL field (or pressing
  Enter), the client fetches a link preview and **auto-fills
  any empty fields** from the response — title, description,
  thumbnail image URL.

Thumbnails are **hotlinked** from the original third-party
URL, not cached on the server. If the source image later
404s, the row renders without a thumbnail (no broken-image
icon).

Rows are zebra-striped in the active theme's tint, so longer
lists stay scannable.

Edit-mode state is **per-session** — refreshing the page
returns the block to view mode. Adding the first link to a
new block requires entering edit mode first; view mode is
fully read-only.

![Screenshot: a links block in edit mode with one row in inline-edit and a + Add link button visible](images/dashboard-links.png)

### Motion calculator block

A **jerk-limited S-curve solver** for motion profiling — useful
if you're sizing servos or planning machine movements. Picked
at insert-time from one of four sub-modes:

- **Calculator A** (Time → Dynamics): given travel time and
  distance plus acc/dec ratio and S-curve sharpness sliders,
  solves for peak velocity, acceleration, and jerk.
- **Calculator B** (Dynamics → Time): given dynamics limits
  and a max velocity, solves for the resulting acc / cruise /
  dec timings over a given distance. A **Set min. distance**
  button fills in the smallest distance at which the system
  can actually reach max velocity.
- **Calculator C** (Dynamics + Limits → Velocity): given
  dynamics limits, a distance, and a total time, solves for
  the highest peak velocity that fits inside both budgets.
- **Calculator D** (Motor / Gear + Time → Dynamics): same
  math as A, plus a motor/gear panel above the form. Inputs
  for gear ratio, feed constant, and torque constant; the
  motor side speed auto-fills from the motion profile and can
  be manually overridden. A ↺ reset button next to the motor
  speed re-couples it to the profile.

All four render the same velocity chart with optional
**Acceleration** and **Jerk** overlays. Inputs persist
per-block, so you can leave a calculator on a dashboard with
specific values pre-filled as a reference.

![Screenshot: Calculator A or D showing the velocity chart with acc/jerk overlays visible](images/dashboard-motion.png)

## Adding a widget

The topbar's **Widgets+** dropdown lists the four widget
types. The **Motion ▸** entry opens a submenu (with a "←
Back" row) for picking which of the four calculators to
insert.

New widgets are placed on the current dashboard's canvas;
move them by dragging the header, resize via the bottom-
right handle.

## Multiple dashboards per vault

The tree rail at the left has a **Dashboards** section at the
top, one row per dashboard, with the active one highlighted.

To add a new dashboard, use the **🏠+** button in the rail-
header action row (next to `Daily+ / 📄+ / 📁+`). New dashboards
land at the end of the list with a default name ("Dashboard",
"Dashboard 2", etc.).

Right-click a dashboard row in the rail for a small context
menu:

- **Rename** — inline editable input (Enter saves, Esc cancels,
  blur commits). Empty / whitespace / duplicate-of-sibling
  names are rejected.
- **Delete** — confirms, then removes the dashboard. Disabled
  when this is the only dashboard left in the vault.

## Persistence

The layout, sizes, and contents of every dashboard in a vault
are stored in **one file**: `{vault}/.notesapp/startpage.json`.
Saves are debounced ~500ms after the last edit, so you can
rearrange furiously without thrashing the disk.

## Mobile note

The **🏠+** button is **desktop-only** — hidden at ≤ 768 px
because a dashboard's free-form canvas isn't really usable on
a touch screen. The existing dashboards are still viewable on
mobile, just not editable from there.

## Screenshots needed for this page

- `images/dashboard-overview.png` — a dashboard showing at
  least three widget types simultaneously: one RSS feed block,
  one task area with a few sticky notes (a couple checked off),
  and one links block with 2-3 rows. Goal: convey "this is a
  workspace, not a list."
- `images/dashboard-links.png` — a links block in edit mode
  with the accent border visible, one row open in inline-edit,
  and the "+ Add link" button visible at the bottom.
- `images/dashboard-motion.png` — a motion calculator (A or D)
  showing inputs filled in and the velocity chart rendered
  with the Acceleration and Jerk overlays toggled on.
