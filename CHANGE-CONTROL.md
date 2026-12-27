# Change control

Author: Dan Lee
Company: none (personal project)

This page holds only finished files. Every version keeps its own folder; entries are added, never removed.

| ID | Version | Date | Change | Reason | Risk and way back |
|---|---|---|---|---|---|
| FF-001 | 0.2.14 | 2026-12-27 | First version published here: `Football Fiesta.sh` for Batocera and `Football Fiesta.exe` for Windows. Exhibition for one or two players, league, practice, page of referees, updates from inside the game | One place from which the game can update itself | The game changes only its own file, only when UPDATE is chosen, and only after size and SHA-256 are right. Batocera keeps the file before as `system/football-test/before-update.sh`. Way back: the file of an earlier version from its folder |
| FF-002 | 0.2.14 | 2026-12-27 | The page now says that Kick and Run is the inspiration for the game play, applied to a different format and layout | Asked for by the owner | Text only. No game file has changed, so the version stays 0.2.14 |

## FF-001 tests

- Both files play the same match from the same presses.
- The whole update was run with both files, from this version to a made-up higher one. Damaged files, wrong sums and lower versions are refused.
- Two players, controllers switched on and off, league, practice, settings and all pages: all checks passed.
- Not yet done: a run on a real Windows PC (it was tried in Wine).
