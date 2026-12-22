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
1. **Hub → Event:** load the qualification schedule from The Blue Alliance (read key), or paste the copied TBA / FIRST Events schedule page.
2. **Hub → Event → Send to phones:** each phone scans the schedule code and picks its station (Red 1–3, Blue 1–3). Team numbers fill in automatically.
3. **Phones:** scout each match. Everything saves on the phone as you tap.
4. **Phones → Show QR code:** one code holds about 15 matches (more codes if needed).
5. **Hub → Scan:** scan each phone's code. **Teams** ranks teams (optionally dropping each team's worst match); **Data** copies CSV for a spreadsheet.

## Changing the game each season
All scouting fields live in the `GAME` list near the top of the script in `index.html`. Edit that list (name, type, period, points) and the scouting screen, QR format, reports and CSV all follow. Change `GAME.id` when the list changes.

Currently set up with 2025 game fields as placeholders.
