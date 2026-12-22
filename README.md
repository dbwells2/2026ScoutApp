# Scout FRC

A match-scouting web app for FRC. Scouts use phones (team or their own, Android or iPhone); a tablet or Chromebook is the hub. No server, no accounts, no network needed between devices: data moves by QR code.

**Open the app:** https://dbwells2.github.io/2026ScoutApp/
- Phones: `https://dbwells2.github.io/2026ScoutApp/#scout`, then Add to Home Screen
- Hub: `https://dbwells2.github.io/2026ScoutApp/#hub` (its **Join** tab shows a QR code of the phone link)

Installs as an app (Chrome: ⋮ → Install app; Safari: Share → Add to Home Screen) and opens with no internet after the first visit.

## Files
- `index.html` – the whole app
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` – install as an app
- `sw.js` – offline support (bump `VERSION` in it when you want phones to drop old saved copies)

## How it works
0. **Before the event (Hub → Event → Team list):** load the event's team list from TBA (read key), or paste the copied TBA Teams tab / FIRST Events event page, then send it to the phones (**Send to phones → Team list**; on each phone: **Pre → Get team list from hub**). Pre-scouting and pick list tags work from here on.
1. **Hub → Event:** load the qualification schedule from The Blue Alliance (read key), or paste the copied TBA / FIRST Events schedule page.
2. **Hub → Event → Send to phones:** each phone scans the schedule code and picks its station (Red 1–3, Blue 1–3). Team numbers fill in automatically.
3. **Phones:** scout each match. Everything saves on the phone as you tap.
4. **Phones → Show QR code:** one code holds about 15 matches (more codes if needed).
5. **Hub → Scan:** scan each phone's code. **Teams** ranks teams (optionally dropping each team's worst match); **Data** copies CSV for a spreadsheet.

## Pre-scouting
Phones have a **Pre** mode: one page per team (drive, weight, size, auto, what it scores, endgame, comments), filled in from video, the pits or an earlier event. Its QR code holds many teams and is scanned on the hub's **Scan** tab like match codes. The hub shows it on each team's page, where it can also be filled in or fixed, and in **Compare**.

## Hub tabs
- **Teams:** rankings with avg pts, OPR, official rank (with a TBA key), driver and defense ratings, pick list tags and Picked marks.
- **Preview:** a match's six robots side by side with predicted scores; set **Our team** to jump between your matches. **Compare** puts any teams side by side.
- **Matches:** the **Scouting check** compares each alliance's scouted points with the official score and flags big gaps, with a per-scout summary.
- **Data:** CSV exports (matches, teams, pre-scouting) and **Backup**.

## Backup
Hub and phones each have a **Backup** card (hub: Data tab; phones: bottom of the Scout and Pre screens).
- **Save backup file:** one file with everything on that device. **Load backup file** merges it (newer copy of each record wins) or replaces. A phone's backup can be loaded on the hub to rescue matches a broken phone never sent.
- **Auto-backup:** in Chrome on Chromebooks and computers, pick a file once and the app rewrites it 2 seconds after every change. After the app restarts, tap **Resume auto-backup** once if the browser asks. Other browsers (Android, iPhone) don't allow it, so save a file by hand; the hub shows **Not backed up: N new records** until you do.

## Changing the game each season
All scouting fields live in `GAME.fields` near the top of the script in `index.html`, and the pre-scouting page in `GAME.pre.fields`. Edit those lists (name, type, period, points) and the screens, QR format, reports and CSV all follow. Change `GAME.id` when a list changes, and put the old id in `GAME.prev` so data already saved carries over.

Currently set up with 2025 game fields as placeholders.
