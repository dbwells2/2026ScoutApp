# Turning this into the 2027 app

Kickoff is **January 9, 2027**. The app works now with 2025's game fields as placeholders. This is the plan for swapping in the 2027 game.

## Bring to the work session
1. **The 2027 game manual**, or at least: game overview, scoring table, match timing (auto, teleop, endgame), game pieces and field elements, endgame rules, fouls.
2. **What strategy wants to decide.** Ask the drive coach and pick list leads: "What three or four things about a robot would make us pick it or fear it?" Record what helps win matches and build a pick list, not everything that happens.
3. **Last season's lessons.** Fields scouts skipped, got wrong or argued about; fields nobody looked at; things we wished we'd tracked.
4. **People and devices.** How many scouts, shift length, any old or small phones (decides how much fits on a screen and button size).
5. **Pit and pre-scouting questions** from the pit crew: drivetrain, mechanisms, auto routines, what it can score.
6. **How the data is used.** Who reads it and where (hub screens, Google Sheet, another tool). If someone builds pick list charts in a spreadsheet, bring a sample of the columns.
7. **Field drawings**, if position matters (where a robot starts or scores). The app can have a tap-the-field input like 2025's reef faces.
8. **Season calendar**: first event date, Week 0 events, and when we want to test with match video.

## Steps
1. Draft the match fields, pre-scouting questions and point values from the manual and the strategy list.
2. The scouting team marks up the draft.
3. Edit `GAME` at the top of the script in `index.html`: `GAME.fields`, `GAME.pre.fields`, `GAME.periods`, and `GAME.name`. Set `GAME.id` to a new id (for example `R27A`) and `GAME.prev` to `[]` (2025 data shouldn't carry into 2027). See the rules in `CLAUDE.md`.
4. Check The Blue Alliance's score breakdown for the 2027 game once matches are posted, and line point values up with its auto / teleop / endgame parts.
5. Test with Week 0 and early event match video: several scouts scout the same matches, then check the hub's Scouts tab (accuracy) and Preview.
6. Update the README where the game is mentioned, and rename the repo or title if wanted (the repo is `2026ScoutApp`; if renamed, update `APP_URL` in `index.html`, `app-qr.svg`, and the Pages address).

## Starting an AI session for this
Open the repo in Claude Code (it reads `CLAUDE.md` by itself), or in a chat attach `CLAUDE.md`, `README.md`, `docs/DECISIONS.md`, this file, `index.html`, and the game manual. Then ask for step 1.
