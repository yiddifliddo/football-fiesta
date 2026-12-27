# Change control

Author: Dan Lee
Company: none (personal project)

This page holds only finished files. Every version keeps its own folder; entries are added, never removed.

| ID | Version | Date | Change | Reason | Risk and way back |
|---|---|---|---|---|---|
| FF-001 | 0.2.14 | 2026-12-27 | First version published here: `Football Fiesta.sh` for Batocera and `Football Fiesta.exe` for Windows. Exhibition for one or two players, league, practice, page of referees, updates from inside the game | One place from which the game can update itself | The game changes only its own file, only when UPDATE is chosen, and only after size and SHA-256 are right. Batocera keeps the file before as `system/football-test/before-update.sh`. Way back: the file of an earlier version from its folder |
| FF-002 | 0.2.14 | 2026-12-27 | The page now says that Kick and Run is the inspiration for the game play, applied to a different format and layout | Asked for by the owner | Text only. No game file has changed, so the version stays 0.2.14 |
| FF-003 | 0.2.15 | 2026-12-27 | Jolly Rimac Cup for one or two players with tiredness that stays; penalties seen from behind the taker after a drawn cup match; champions with ticker tape; the ball goes into the net and the net bulges at every goal; result page with the scorers under their team, own goals marked; a keeper no longer plays the ball into his own goal. New first words on the page, by the owner | Asked for by the owner; the last one was found by a test | `update.txt` now offers 0.2.15 to the game. Settings and league are kept; the cup has a file of its own. Way back: the file in `v0.2.14` |
| FF-004 | 0.2.15 | 2026-12-27 | The first words on the page also name the cup competitions, the league formats and the 2 player exhibition | Asked for by the owner | Text only. No game file has changed, so the version stays 0.2.15 |
| FF-005 | 0.2.16 | 2026-12-27 | Referees with fouls, advantage, yellow and red cards, bans, free kicks, penalties in play and stoppage time, with a setting to turn them off; penalties without a target, placed or with power, fast and slow dives; the kick-off has to be passed; five changes in three stoppages; always a second keeper on the bench; best and fastest eleven; a cup has its own pitch | Asked for by the owner | `update.txt` now offers 0.2.16 to the game. Settings, league and cup are kept; saved matches of older versions do not play back. Way back: the file in `v0.2.15` |

## FF-001 tests

- Both files play the same match from the same presses.
- The whole update was run with both files, from this version to a made-up higher one. Damaged files, wrong sums and lower versions are refused.
- Two players, controllers switched on and off, league, practice, settings and all pages: all checks passed.
- Not yet done: a run on a real Windows PC (it was tried in Wine).

## FF-003 tests

- Whole cups for one and two players from the first page to the champions, with the game closed and opened in between, also with checks for memory errors.
- All tests of the version before again: two players, controllers, league, practice, settings.
- Not yet done: a run on a real Windows PC (it was tried in Wine).

## FF-005 tests

- The referee's time, changes, the bench, cards, bans and the recording of a match, also with checks for memory errors.
- All tests of the version before again: cup, two players, controllers, league, practice, settings, and the update from 0.2.15.
- Not yet done: a run on a real Windows PC (it was tried in Wine).
