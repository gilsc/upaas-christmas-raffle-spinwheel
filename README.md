# UPAAS Christmas Raffle Spinwheel

A single-file Christmas raffle wheel for the UPAAS Thanksgiving, Christmas &
23rd Anniversary Celebration. One `index.html` — no build step, no server,
no dependencies. It works offline: open the file in a browser and it runs,
and all state lives in that browser's local storage.

## What it does

- **Staggered draws** — three regular prizes, then the grand prize last.
  Extra donated prizes can be added on the night (operator-only **Add
  Prize**), each becoming a new regular draw before the grand prize.
- **One entry per checked-in guest** — load the list by pasting names or by
  importing the registration CSV. If the CSV has a check-in column, only
  rows marked checked in / Yes / Present are included. Duplicates collapse
  to one entry.
- **No repeat winners** — a winner is automatically excluded from later
  draws.
- **Hold, claim, redraw** — if a regular-draw winner is not there when
  called, the prize is **held** and claimable at the check-in table until
  the grand draw starts. Unclaimed prizes are redrawn just before the
  grand draw, and those redraw winners must be present. The grand prize
  winner must be present (redraw until someone present wins).
- **Late arrivals** — the **Add walk-in** box adds one guest at a time
  without replacing the list; entries freeze when the grand draw starts.
- **Projection view** — a clean audience display (wheel, current prize and
  winner only) for the LED screen, with a Full screen button. Host controls
  stay hidden from the audience.
- **Persistent state** — guests, winners, held prizes and added prizes
  survive a browser refresh. Run all draws on the **same device**.
- **Sound** — ticking spin sound and fanfare, synthesised in the browser
  (no audio files), with a mute toggle.

## Using it at an event

1. Open `index.html` on the device that will run the draws (laptop or
   phone). It starts with an empty guest list.
2. Load the checked-in guests: paste names (one per line) or import the
   registration CSV. Re-import the latest CSV before the first draw to
   narrow the pool to guests actually marked checked in.
3. Add late arrivals with **Add walk-in**. Add surprise donated prizes
   with **Add Prize** (name + optional donor).
4. Run the draws in order. If a winner is absent, use **Not here — hold
   the prize**; mark it claimed at the check-in table, or redraw unclaimed
   prizes before the grand draw.
5. **Reset everything** (confirmed with a second tap) clears all winners
   and the guest list — use it to clear test spins before the real draws.

## Deploying

### Vercel (easiest)

1. Import this repository in Vercel (Add New → Project → Import).
2. Framework preset: **Other**. No build command, no output directory
   change — `index.html` at the repo root is served as the site.
3. Deploy. Share the `vercel.app` URL with the operator.

Any static host works the same way (GitHub Pages, Netlify, Cloudflare
Pages): publish the repo root. Or just open `index.html` directly from a
laptop — no hosting needed at the venue.

## Privacy

This repository ships with **no guest list**. The wheel starts empty; names
are loaded by the operator at the venue and never leave that device's
browser. The **Load dummy names** button fills 16 generic `Test Guest`
entries for rehearsal only.
