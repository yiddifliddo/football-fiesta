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
| FF-006 | 0.2.17 | 2026-12-27 | Bigger squads: 22 men for every club, 40 for NORTHSPUR in an exhibition, 219 new men in place of the youth players; passes and through balls go faster the longer the button is held; fewer goals from outside the box; pulling back lifts a shot higher; passes and through balls stray in the red zone of the bar; the time line after the match is smaller, the scorers bigger; at a free kick the wall stands side by side and stops the ball, and the taker can always be seen by the side that defends; the ball comes off a body at any height up to the head; pulling back lifts a free kick over the wall and it dips under the bar; every pass and cross tested on the buttons, R2 with Circle or Square works while sprinting, L1 and R2 may come a moment late, taps are easier, early crosses from deep reach a man; in practice the keeper kicks a saved ball out to the half-way line and a goal gives a new kick-off; the keeper stays in front of his line at long balls; nobody but the keeper in the box at a goal kick; setting for game speed, OFF or 10, 20, 30% faster men; two more referees; the card above the head of the referee from every side | Asked for by the owner | `update.txt` now offers 0.2.17 to the game. Settings, league and cup are kept; v0.2.16 does not read a league saved by this version, so a copy from before is kept as `career.txt.before-v0.2.17`. Saved matches of older versions do not play back. Way back: the file in `v0.2.16` |
| FF-007 | 0.2.18 | 2026-12-27 | Offside, with a switch in the settings (on at first), also with the referees off; free kick where he played the ball; the line and the place of the man are shown; a line for offsides on the result page; the ring under the man a pass would go to turns red while he is offside | Asked for by the owner | With the switch off a match is played exactly as in 0.2.17. Leagues, cups and settings go on; older recordings do not play back. The way back is the file in `v0.2.17` |
| FF-008 | 0.2.19 | 2026-12-27 | All menus in a 16-bit look; third pitch MUD, in the settings and for the cup, on which the ball is held the more the slower it gets and hardly bounces; RANDOM in the cup draws from three pitches; the notice of the stoppage time comes once, at 85, and not again at 90; at a kick-off the other side stays outside the centre circle and everybody is in their own half | Asked for by the owner | Apart from the kick-off a match on grass and astro turf is played as in 0.2.18. Leagues, cups and settings go on; 0.2.18 cannot read a cup with mud; older recordings do not play back. The way back is the file in `v0.2.18` |
| FF-009 | 0.2.20 | 2026-12-27 | Goalkeepers on NORMAL judge shots better, come out sooner one against one and go sooner for loose balls; outside the box they only kick; advertising boards with joke companies round the pitch and behind the goal at penalties | Asked for by the owner | NORMAL has fewer goals; EASY and HARD are unchanged. The companies on the boards do not exist. Leagues, cups and settings go on; older recordings do not play back. The way back is the file in `v0.2.19` |
| FF-010 | 0.2.21 | 2026-12-27 | A free kick near the goal that is lifted over the wall goes in about three times in ten, for a person and for the computer; one that is not lifted still hardly ever | Asked for by the owner | Apart from free kicks at goal a match is played as in 0.2.20. Leagues, cups and settings go on; older recordings do not play back. The way back is the file in `v0.2.20` |
| FF-011 | 0.2.22 | 2026-12-27 | CONTROLS page: the box ALSO lines up with the others and has fewer words; the buttons of the league and cup pages as wide as the boxes; two sentences shorter | Asked for by the owner | Only menu pages are changed; a match is played as in 0.2.21. Leagues, cups and settings go on; older recordings do not play back. The way back is the file in `v0.2.21` |
| FF-012 | 0.2.23 | 2026-12-27 | Kits: the whole kit is compared and the visitors change when two sides look alike; a light background behind the faces of referees and players; the page CHARACTERS removed | Asked for by the owner | Only kits and menu pages are changed; a match is played as in 0.2.22. Leagues, cups and settings go on; older recordings do not play back. The way back is the file in `v0.2.22` |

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

## FF-006 tests

- Passes and through balls by how long the button is held, shots by distance and how high they are lifted, long balls at the goal, goal kicks, game speed.
- Every pass and cross by the buttons of a controller, standing, sprinting and first time; crosses against the computer's defence; corners; practice.
- Leagues and cups written by 0.2.16 go on with the same squads.
- All tests of the version before again, the main ones also with checks for memory errors, and the update from 0.2.16.
- Not yet done: a run on a real Windows PC (it was tried in Wine).

## FF-007 tests

- Thirty offside moments set up by hand: behind, level and in front of the last defender, off the post, the keeper and a body, a header, free kick, throw-in, corner, goal kick.
- 24 whole matches watched by a second referee in the test: 34 offsides, none wrong, none missed.
- With offside off, 80 matches the same as in 0.2.17 to the last step.
- All tests of the version before again, the main ones also with checks for memory errors, and the update from 0.2.17.
- Not yet done: a run on a real Windows PC (it was tried in Wine).

## FF-008 tests

- The ball in the mud on its own, and 36 whole matches in the mud on the three levels.
- 710 kick-offs: nobody of the other side in the circle, everybody in their own half.
- Before the change to the kick-off, 60 matches on grass and astro turf were the same as in 0.2.18 to the last step.
- The notice of the stoppage time in all the matches in the mud: once, at 85.
- Every page looked at in the new look.
- All tests of the version before again, the main ones also with checks for memory errors, and the update from 0.2.18.
- Not yet done: a run on a real Windows PC (it was tried in Wine).

## FF-009 tests

- Set-up scenes for the keepers on both sides, and whole matches in which a keeper never has the ball in his hands outside his box.
- 120 matches on NORMAL compared with 0.2.19; EASY and HARD are the same as before to the last step.
- The boards looked at on all four sides of the pitch and at penalties.
- All tests of the version before again, the main ones also with checks for memory errors, and the update from 0.2.19.
- Not yet done: a run on a real Windows PC (it was tried in Wine).

## FF-010 tests

- 360 free kicks of each sort on the three levels, with both after touch settings, and the computer's free kicks.
- 40 whole matches compared with 0.2.20.
- All tests of the version before again, and the update from 0.2.20 on Batocera. Checks for memory errors for free kicks and goalkeepers.
- Not finished when this was put in: a whole match in Wine and the longer checks for memory errors. Not yet done: a run on a real Windows PC.

## FF-011 tests

- The changed pages were looked at, and the other menu pages.
- All tests of the version before again, and the update from 0.2.21 on Batocera and in Wine.
- The checks that were not finished for 0.2.21 (FF-010) are finished without a fault: a whole match in Wine and the longer checks for memory errors.
- Not yet done: a run on a real Windows PC.

## FF-012 tests

- Every club against every other: no two sides look alike, and the home side always wears its own kit.
- The changed pages and kits were looked at.
- All tests of the version before again, the main ones also with checks for memory errors, and the update from 0.2.22 on Batocera and in Wine.
- Not yet done: a run on a real Windows PC.
