# Esports Draft Toolkit

https://gala-draftlan-registration.netlify.app for sign up
https://gala-draftlan-admin.netlify.app/ for monitoring

A self-contained tooling suite built for **GALA Esports × DJHebei**'s Dota 2 / CS2 Draft LAN — a two-day, 8-team, in-person tournament where the top 8 registrants become team captains and draft their rosters live from a tiered candidate pool.

Built to solve three concrete operational problems for running that event:

1. **Registration** — collect player info, self-reported skill data, and role preference in a way that's actually usable for tier assignment afterward.
2. **Live draft day** — a single-operator, projector-friendly tool to run an 8-captain snake draft in front of a room, with zero setup.
3. **Skill verification** — before finalizing tiers, cross-check what players *say* their rank is against what public match-history APIs actually show.

Every tool is a **single, dependency-free HTML file** — no build step, no npm install, no server. Open it in a browser and it works.

## What's in here

### `registration/`
Bilingual (EN default / 中文) sign-up forms.

- **`unified.html`** — landing page where a player picks Dota 2 or CS2, then fills out the matching form. This is the one meant to actually be shared with registrants.
- **`dota2.html`** / **`cs2.html`** — the same two forms as standalone pages, kept in sync with the unified version.

Fields adapt per game: Dota 2 collects peak/current MMR and a **click-to-rank** position preference (1–5); CS2 collects peak/current Premier Rating, Faceit level, and a click-to-rank role preference (Entry / Support / AWP / Lurk / IGL). Both collect Discord/phone/WeChat contact info and a GalaPal account number, and both ask whether the player is willing to serve as a captain if their registration lands in the top 8.

The role/position picker isn't a checkbox list — it's an actual **ranking** interaction: click positions in the order you prefer them, and the click order becomes your ranked list, with live re-numbering if you undo a pick.

### `draft-room/`
The live draft-day control panel (`dota2.html`, `cs2.html`). Three phases in one page:

- **Setup** — enter the 8 captains, shuffle their draft order, paste in the tiered candidate pool (`Name,Tier,Note` per line).
- **Draft** — a snake-draft picker: click a candidate, confirm the pick, and the board updates live across all 8 rosters. Includes an undo stack and an optional pick-timer.
- **Results** — final rosters, CSV export, and copy-to-text for posting in a group chat.

This is meant to run on **one machine, projected to a room** — there's no login, no sync between devices, and no server. State survives a page reload because the tool auto-saves a complete self-describing snapshot of itself (see *Persistence pattern* below).

### `rank-check/`
Admin-only batch tool to sanity-check self-reported skill against public match data — paste in a list of registrants, and it queries a public stats API per player and flags anyone whose self-report doesn't match reality.

- **`dota2.html`** — queries the [OpenDota](https://www.opendota.com) public API by Steam ID: pulls the player's official rank medal plus their last 50 matches, and compares the *average rank of the actual lobbies they've been playing in* against their claimed MMR.
- **`cs2.html`** — queries the [Leetify](https://leetify.com) public API (no API key required, though one can be supplied for higher rate limits): pulls CS2 Premier Rating, Faceit level/ELO, and Leetify's own performance rating in a single call, plus recent match history and platform ban history.

Both render a sortable summary table with an expandable per-player detail view (match history, hero/role usage, rating trend), and export the batch results to CSV.

## Technical notes

- **Zero dependencies.** Each file is vanilla HTML/CSS/JS. Fonts load from Google Fonts (Cinzel for display type, Work Sans for body, JetBrains Mono for data); everything else is inline.
- **i18n architecture.** The registration forms hold a single `STR` dictionary keyed by language, and per-game field definitions (`GAMES.dota` / `GAMES.cs2`) that drive which inputs render — the shared registration form and the per-game one are the same rendering code with a different config object, not a copy-pasted fork.
- **Persistence pattern (draft rooms only).** The draft room needs to survive a crash or accidental refresh mid-draft without a backend. It does this by treating its own page source as data: the entire app is one `boot(initialState)` function, and on every state change it re-serializes itself — `boot.toString()` plus the new state JSON — into a complete, self-contained HTML document and republishes that as the new version of the page. A reload always reopens exactly where the draft left off.
- **Draft algorithm.** Standard snake draft: round *n* walks the captain order forward, round *n+1* walks it backward, repeated until the candidate pool is exhausted (handles a pool size that isn't a clean multiple of 8).
- **No backend, by design.** Both rank-check tools call their respective public APIs directly from the browser — confirmed CORS-permissive for this use case — so there's nothing to host or maintain beyond the static files themselves.

## Running it

Clone the repo and open any `.html` file directly in a browser. That's the entire setup.

```bash
git clone https://github.com/<your-username>/esports-draft-toolkit.git
cd esports-draft-toolkit
open registration/unified.html   # or draft-room/dota2.html, etc.
```

---

Built for **GALA Esports × DJHebei**'s Dota 2 / CS2 Draft LAN.
