# Football Fiesta

**The spiritual successor to Kick n Run. A Dan made tribute.**

![Football Fiesta](picture.png)

Kick n Run was a sleeper-hit soccer game back in 1986 for Taito. Here the gameplay is back but remixed into a new format. The players run and feel the same, the gameplay has the Kick n Run feel, but it's presented in a retro gaming package with a top-down view, built for gamepads on Windows and Batocera. It has cup competitions, league formats plus 2 player exhibition. And now the refs are here: some are strict, others are blind.

11 against 11, for **Batocera** and **Windows**. One file, nothing to install, no ROM needed.

By Dan Lee, a personal project.

Exhibition for one or two players, the **Jolly Rimac Cup** for one or two players, a league of two divisions with transfers and contracts, and a practice mode.

## Inspired by Kick and Run

The game play is inspired by **Kick and Run**, the classic arcade football game, just applied to a different format and layout:
the pitch is seen from above, there are 11 against 11, and around the matches there are a cup, leagues, transfers, tactics and a practice mode.
Football Fiesta is a new game written from scratch. It is a tribute, not a copy, and has no connection with the makers of Kick and Run.

## Get it

Newest version: **v0.2.23** (27 December 2026)

| For | File |
|---|---|
| Batocera 44, 64-bit PC | [Football Fiesta.sh](v0.2.23/Football%20Fiesta.sh?raw=true) |
| Windows 10 and 11, 64-bit | [Football Fiesta.exe](v0.2.23/Football%20Fiesta.exe?raw=true) |

**Batocera**

1. Put `Football Fiesta.sh` into the Ports folder (`roms/ports`).
2. Start > Game settings > Update gamelists.
3. Open Ports and start Football Fiesta.

**Windows**

1. Put `Football Fiesta.exe` into a folder of your own and start it.
2. The first time Windows may say "Windows protected your PC", because the file is not signed: **More info**, then **Run anyway**.
   To be sure you have the right file, compare its SHA-256 with `v0.2.23/SHA256SUMS`.

## Buttons (by their place on the controller)

| Button | With the ball | Without the ball | Key |
|---|---|---|---|
| Stick or d-pad | Run | Run | Arrows |
| Bottom | Pass | Press him, tap to tackle | S |
| Right | Long ball, cross | Slide | D |
| Left | Shoot | A team mate presses too | A |
| Top | Through ball | The keeper comes out | W |
| R1 | Sprint | Sprint | E |
| L1 | With the top button: over the top | Change player | Q |
| R2 | With the left button: placed shot | Stand up to him | R |
| Start | Pause | Pause | Escape |

CONTROLS on the title page shows all of them.

- **Leave the game:** on Batocera Hotkey + Start; on Windows Alt + F4 or Select + Start. **F11** on Windows: window or full screen.
- **Controllers** are found when you switch them on. If the buttons of an older one are mixed up on Windows, set it to its Xbox mode.
- **Two players:** EXHIBITION, AGAINST: PLAYER 2, or the Jolly Rimac Cup. Each picks his team and tactics with his own controller. One of them can use the keyboard.

## The Jolly Rimac Cup

Sixteen clubs, knock-out, one or two players. Two players can only meet in the final. Tiredness can stay from match to match, also for the
computer's clubs: hardly any on EASY, some on NORMAL, a lot on HARD, so rest your men. A draw goes straight to penalties, seen from behind the taker:

- **You shoot:** hold the stick where the ball shall go. Hold the left button for a placed shot or the right one for power, and let go. No target is shown: you have to judge it.
- **You are in goal:** hold the stick where you want to dive. Right button: a fast dive. Left button: a slow one, with surer hands.

## The referees

One of 26 referees runs every match and is named before the kick-off. Some are strict, others are blind. **SETTINGS > Referees: OFF** and there are no fouls.

- A slide from behind is far more often a foul. Advantage is played.
- Yellow and red cards. Who is sent off misses the next match in the league or the cup.
- Free kicks work like corners: move the target, then press.
- A foul in the box is a penalty, seen from behind the taker.
- Every time the referee stops the match, 20 seconds are added at the end. From the 85th minute it is shown.
- Five changes in three stoppages; half time does not count.

## Good to know

- **Passes and through balls:** the longer you hold the button, the faster the ball travels. In the red zone of the bar it strays.
- **After a shot:** pull the stick back and the ball lifts. At a free kick it goes over the wall and dips.
- **SETTINGS > Pitch:** GRASS, ASTRO TURF or MUD. On mud the ball is held, and the slower it gets, the more: hold the pass button longer, or play it through the air. The cup has its own choice, also RANDOM.
- **SETTINGS > Offside:** ON or OFF. A yellow line shows the last defender, a red ring where the man stood. The ring under the man your pass would go to turns red while he is offside.
- **SETTINGS > Game speed:** OFF, +10%, +20% or +30%. Only the men run faster.
- **Crosses:** Circle from the wing; R2 + Circle high, L1 + Circle early and curled, twice low, three times along the ground. All of them also while you sprint.
- **Batocera and Windows** play the same game with the same saves of leagues, cups and settings. On Windows they are in `%APPDATA%\Football Fiesta`.
- Every club has 22 men, NORTHSPUR 40 in an exhibition.
- A league or a cup of an earlier version goes on with its squads. The new men can be signed in the league.

## Updates

At the start the game looks here for a newer version. If there is one, **UPDATE TO V...** appears on the title page. Nothing is fetched
until you choose it. The game checks the new file, takes it and starts again; settings and league are kept.

It only reads `update.txt` and the game file from this page and sends nothing about you or your matches. Without a network it plays as always.

## Your settings and league

- Batocera: `saves/football-test`
- Windows: `%APPDATA%\Football Fiesta`

## Versions

Every version stays in its own folder. What changed is in [CHANGE-CONTROL.md](CHANGE-CONTROL.md).

| Version | Date | |
|---|---|---|
| v0.2.23 | 27 December 2026 | The visitors change their kit when two sides look alike; faces easier to see; the CHARACTERS page is gone |
| v0.2.22 | 27 December 2026 | CONTROLS page tidied up: boxes line up, fewer words |
| v0.2.21 | 27 December 2026 | Free kicks near the goal are worth something: lifted over the wall about three in ten go in |
| v0.2.20 | 27 December 2026 | Cleverer goalkeepers on NORMAL; advertising boards of joke companies |
| v0.2.19 | 27 December 2026 | Menus in a 16-bit look; a muddy pitch; nobody of the other side in the centre circle at a kick-off |
| v0.2.18 | 27 December 2026 | Offside, with a switch in the settings |
| v0.2.17 | 27 December 2026 | Bigger squads, faster passes and through balls the longer you hold, fewer goals from far out, keepers who stay in front of the goal, clear box at goal kicks, a wall that works at free kicks, every pass and cross checked on the controller, practice with kick-offs, game speed, two more referees |
| v0.2.16 | 27 December 2026 | Referees, fouls, cards, free kicks, penalties in play, stoppage time, penalties without a target, five changes |
| v0.2.15 | 27 December 2026 | Jolly Rimac Cup, penalties, champions, the ball in the net, new result page |
| v0.2.14 | 27 December 2026 | First version here: Batocera and Windows, updates from inside the game |

## Not in it yet

Levels of zoom.

## Names and licences

Clubs, players and referees have joke names; it is a parody and has nothing to do with any real club or person. The game uses the library SDL 3
([licence](LICENSE-SDL3.txt)). The game itself is free to play; please link to this page instead of putting the files elsewhere.
