# Football Fiesta

**The spiritual successor to Kick n Run. A Dan made tribute.**

![Football Fiesta](picture.png)

A football game seen from above, 11 against 11, for **Batocera** and **Windows**. One file, nothing to install, no ROM needed.

By Dan Lee, a personal project.

Exhibition for one or two players, a league of two divisions with transfers and contracts, and a practice mode.

## Inspired by Kick and Run

The game play is inspired by **Kick and Run**, the classic arcade football game, just applied to a different format and layout:
the pitch is seen from above, there are 11 against 11, and around the matches there are leagues, transfers, tactics and a practice mode.
Football Fiesta is a new game written from scratch. It is a tribute, not a copy, and has no connection with the makers of Kick and Run.

## Get it

Newest version: **v0.2.14** (27 December 2026)

| For | File |
|---|---|
| Batocera 44, 64-bit PC | [Football Fiesta.sh](v0.2.14/Football%20Fiesta.sh?raw=true) |
| Windows 10 and 11, 64-bit | [Football Fiesta.exe](v0.2.14/Football%20Fiesta.exe?raw=true) |

**Batocera**

1. Put `Football Fiesta.sh` into the Ports folder (`roms/ports`).
2. Start > Game settings > Update gamelists.
3. Open Ports and start Football Fiesta.

**Windows**

1. Put `Football Fiesta.exe` into a folder of your own and start it.
2. The first time Windows may say "Windows protected your PC", because the file is not signed: **More info**, then **Run anyway**.
   To be sure you have the right file, compare its SHA-256 with `v0.2.14/SHA256SUMS`.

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
- **Two players:** EXHIBITION, AGAINST: PLAYER 2. Each picks his team and tactics with his own controller. One of them can use the keyboard.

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
| v0.2.14 | 27 December 2026 | First version here: Batocera and Windows, updates from inside the game |

## Not in it yet

A cup, referees on the pitch, fouls, cards, free kicks, penalties, offside.

## Names and licences

Clubs, players and referees have joke names; it is a parody and has nothing to do with any real club or person. The game uses the library SDL 3
([licence](LICENSE-SDL3.txt)). The game itself is free to play; please link to this page instead of putting the files elsewhere.
