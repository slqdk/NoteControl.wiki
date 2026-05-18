# Assignments

Per-vault to-do board with three fixed-order category buckets.
Lighter than a full project-management tool, heavier than a
checklist — somewhere in the middle, deliberately scoped to
"things I should do for this vault."

![Screenshot: the Assignments page with all three buckets visible (Short Term, Long Term, Development) and 2-3 cards in each](images/assignments-overview.png)

## Three buckets, fixed order

Every vault's Assignments page renders the same three sections,
in the same order:

1. **Short Term** — red accent.
2. **Long Term** — yellow accent.
3. **Development** — blue accent.

The order is part of the contract — the UI never reshuffles
the buckets. Empty buckets still render their header plus a
muted "No assignments here yet" hint, so the structure is
visible even before you've added anything.

## Cards

Inside a bucket, assignments render in stored-insertion order
as a responsive card grid:

- **Desktop**: cards wrap into one or two columns depending on
  the available width.
- **Mobile** (≤ 768 px): forced single-column stack; the whole
  page becomes one long scrollable list.

Each card shows:

- **Subject** — single-line headline.
- **Details** — multi-line body, newlines preserved, only
  shown if non-empty.

A **trash icon** in the top-right of every card deletes the
assignment after a confirmation.

There is deliberately **no checkbox** and **no strikethrough**.
The lifecycle is add → optionally edit → delete, without a
"done but kept around" state. If you want a "done" state with
visual carry-over, use a task area on a [Dashboard](Features-Dashboards)
instead — sticky notes there have a done flag.

## Editing a card

Click anywhere on a card outside the trash icon to flip it
into **inline edit mode**:

- **Category dropdown** — change the bucket.
- **Subject** input.
- **Details** textarea.
- **Done** and **Delete** buttons.

Changing the category in edit mode immediately moves the card
to the new bucket on the next render. Esc inside any field
collapses the edit form without saving.

## Adding a card

A persistent **+ Add assignment** button at the bottom of the
page opens an inline composer in its place. The composer shows
three colour-coded **category pills** (Short Term / Long Term
/ Development) selectable at first sight, a subject input, and
a details textarea.

Submit rules:

- **Subject is required**. The **Add** button stays disabled
  until it's non-empty.
- **Enter** in the subject field submits.
- **Ctrl/Cmd+Enter** in the details field submits.
- **Esc** cancels and discards the in-progress draft.

![Screenshot: the assignment composer open at the bottom of the Assignments page with the three category pills visible](images/assignments-composer.png)

## Where it lives

The tree's left rail carries a **📋 Assignments** row,
rendered directly below the Dashboards section. Same visual
treatment as the Dashboards section (font-weight plus a
bottom-divider). It's active when the URL is exactly
`/vaults/:vaultId/assignments`.

Unlike Dashboards, the Assignments row is **visible on mobile
too** — there's only ever one Assignments page per vault, the
mobile single-column layout is fully usable, and it's the
kind of thing you actually want to be able to reach from a
phone.

## Persistence

Stored as a single JSON file at
`{vault}/.notesapp/assignments.json`. Read once on initial
page load; written with the same debounced (~500ms) atomic
temp-then-rename pattern that the dashboards config uses.

## Screenshots needed for this page

- `images/assignments-overview.png` — the Assignments page
  with all three buckets visible (Short Term red, Long Term
  yellow, Development blue), each with 2-3 cards. At least
  one card with details visible (multi-line).
- `images/assignments-composer.png` — the composer open at
  the bottom of the page with the three category pills
  visible and a subject typed in.
