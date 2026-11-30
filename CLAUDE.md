# Daily Client Checklist

A tear-off notepad for daily client check-ins. The owner is not a developer:
**simplicity is the whole point**. Every extra button or decision is a reason she'll stop using it.
Explain things in plain English, no jargon; when a decision is needed, offer 2–3 options with a recommendation.

## Hard rules
- **Client names must never be committed to this repo.** The repo is public (GitHub Pages).
  All personal data lives only in the browser's `localStorage`. Use made-up names in tests/screenshots, and never commit them.
- **Laptop only** (owner's decision): design and test for a laptop browser with a mouse.
  The existing phone layout and touch code can stay, but don't spend effort on mobile.
- Plain HTML/CSS/JS in a single `index.html`. No frameworks, no build step, no server, no database.
- Hosted on GitHub Pages from the `main` branch, root folder: https://eleanor-netizen.github.io/kp-client-list/
- Main screen shows only: date, the list (asterisk spot, name, faint notes), counter,
  "Tear off page", "Past pages", "Edit list", plus the small "Order: My order · Pub date · Last touched" switch.
  No menus, sidebars or icons to decode.

## How it works
- Three things: **client list**, **today's page**, **past pages**.
- Tap a name to cross it off (animated pen stroke), and tap again to undo. Crossed-off names stay in place.
- Compact list (owner asked to see more at once): 40px rows, 21px handwriting names, 12px notes.
- **Two columns on today's page** (laptop, window 820px+ wide): the sheet widens to 1060px and the list flows
  down the left column, then down the right (CSS columns, so the reading order is still the list order).
  Each column has its own red margin line beside the asterisk spot. Edit list and Past pages stay one narrow column.
  Dragging works across columns (drop next to the nearest row).
- Asterisk spot left of each name: tap for a bold `*` (priority today). Visual flag only, no reordering.
  **Priority highlight** (owner's request): a priority name also gets a highlighter swipe behind it. Tapping the
  asterisk cycles off → yellow → green → pink → off. Colors are just visual, with no meaning attached.
  The swipe sits under the pen stroke, so crossed-off priority names show both. Past pages keep each name's color.
- Faint "last touched" note per name, from past pages: "today" / "yesterday" / "N days" / "never".
  Soft highlight at 7+ days ("never" is highlighted only once the client has been on the list 7+ days).
  The note hides once the client is crossed off today.
  **Only shown when the order is "Last touched"** (owner's request, to cut clutter). In "My order" and "Pub date",
  a line shows just the name and the pub date.
- Counter: "7 of 12 done".
- **Tear off page**: no confirmation. Saves a snapshot of today's page to past pages (newest first)
  and starts a fresh page (nothing crossed, no asterisks, today's date).
- **New day**: device local time, new day at midnight. If the stored page's date isn't today, it's torn off
  automatically. This is checked on open, when the tab regains focus or visibility, and once a minute.
  Missed days (app not opened) get no page.
- Past pages store client names as they were that day, so removing or renaming a client never changes history.
  Clients have stable hidden IDs, so a rename keeps their last-touched history.
- Removed clients drop out of the Clients view, but their past pages stay.
- Clients view "N of 30 days" counts distinct days a client was crossed off, so tearing off twice in one day still counts as one day.

## Publication dates (deliberate exception to "no dates/categories", requested by the owner)
- Clients are authors. Each client has **one** optional "next book" month/year (`pub: "YYYY-MM"`), set on Edit list.
- Shown as faint text (e.g. "Mar 2027") next to the name on today's page.

## Order switch (today's page)
- "Order: My order · Pub date · Last touched", shown when there are 2+ clients. "Pub date" only appears when a client has a date.
- Tapping the active option again flips its direction. The direction is shown in words next to it:
  Pub date "(soonest first)" / "(latest first)", and Last touched "(longest ago first)" / "(most recent first)".
- Clients with no pub date always go at the bottom. In Last touched order, "never" counts as longest ago.
  Ties keep the list order.
- Last touched order uses past pages only, so crossing someone off today never makes the list jump.
- The chosen order, and each option's direction, is remembered (`order`, `reversed: {pub, touched}`).
- **Drag to reorder on today's page, in "My order" only.** With a mouse, press on a name and move it at least 6px to drag.
  A plain click still crosses off, and the click that ends a drag is ignored. This changes the client list order,
  the same as dragging on Edit list. In Pub date or Last touched order, dragging is off.
  (Touch: press and hold ~0.45s, then drag. Quick swipes still scroll.)

## Edit list
- Paste box: one name per line, then "Add to list". Strips bullets and numbering, and skips duplicates (case-insensitive).
- Rename inline, remove (simple confirm), drag the ⋮⋮ handle to reorder (arrow keys also work), set next-book month/year.

## Past pages (link on today's page)
- Toggle "Show: Pages · Clients" (choice remembered as `pastView`).
- **Pages view**: read-only, newest first, showing each page's date, "N of M done", and every client on that page:
  crossed-off names struck through, priorities with a bold `*` in the margin. Shows 20 pages, then "Show older pages".
- **Clients view**: one row per client on the current list, longest gap first ("never" at the top).
  Each row shows "6 days ago" / "Today" / "Yesterday" / "Never" and "N of 30 days". Today's page counts.
  Soft highlight at 7+ days, using the same rule as today's page.

## Extras
- **Tear-off animation**: a copy of the sheet (ragged top edge) tilts and falls off the screen, and the fresh page fades in.
  Skipped when the device asks for reduced motion.
- **All done**: when the last client is crossed off, a small green "All done ✓" stamp appears for about 3 seconds, then fades.
- **Backup** (bottom of Edit list): "Export backup" downloads `client-checklist-backup-YYYY-MM-DD.json`
  as `{ app: "daily-client-checklist", exportedAt, data: <state> }`. "Import backup" checks the file and
  asks once before replacing everything. The previous data is kept under `dailyClientChecklist.v1.beforeImport`.
  Backup files contain client names, so they must never go in the repo.

## Data (localStorage key `dailyClientChecklist.v1`)
```
{ version, order: "mine"|"pub"|"touched", reversed: { pub: bool, touched: bool }, pastView: "pages"|"clients",
  clients: [{ id, name, pub: "YYYY-MM"|null, added: "YYYY-MM-DD" }],
  today:   { date, crossed: [id], starred: [id], hl: { id: 1|2|3 } },   // hl: 1 yellow, 2 green, 3 pink
  past:    [{ date, tornAt, clients: [{ id, name, crossed, starred, hl? }] }] }   // newest first
// Older data with no hl defaults to yellow (1).
```
Everything loaded passes through `normalize()`. Unreadable saved data is set aside under another key, never discarded.

## Out of scope (ask the owner before adding)
Accounts/sync, reminders/notifications, priority levels beyond one asterisk, notes/sub-tasks,
multiple lists/categories, charts or stats beyond the Clients view.

## Build status
- [x] Core: today's page, cross off, asterisks, tear off (saved), Edit list with paste box, pub dates + order switch (my order / pub date / last touched, flippable)
- [x] Past pages (Pages view + Clients view), tear-off animation, "All done" moment, Export/Import backup
