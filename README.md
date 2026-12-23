# Avain HUD

A combat-log overlay for EVE Online in the Avain look. It reads the combat
logs the game writes on your PC and shows, over the game:

- **the fight you are in**: your damage and the damage on you, whether your
  weapons are hitting, who drains your capacitor and how long it lasts, the
  last hits, and a recap when the fight ends;
- **your whole fleet**, with several clients running: damage per pilot,
  sites and bounties, ISK an hour, smartbomb pulses, structure shoots,
  alerts;
- **statistics**: every log in the folder, day by day;
- **hostiles nearby**, once you switch it on: what pilots report in your
  intel channels, and how many jumps away each is;
- **how dangerous a pilot is**, with your community's Avain connected: beside
  each one reported, and for everyone you copied from Local at one click.

| One pilot | The fleet | Hostiles nearby | A check of Local |
| --- | --- | --- | --- |
| ![The HUD in a fight](hud.png) | ![The fleet view](fleet.png) | ![The red row for a hostile two jumps away, with the list of reports open](intel.png) | ![One line for 32 pilots: five dangerous, four fly together, with the list of the most dangerous open](check.png) |

The pilots in the pictures are made up: the app's own test runs.

## Install

1. Open the [newest release](../../releases/latest) and download
   `Avain-HUD-Setup-<version>.exe`.
2. Run it. It asks nothing and needs no administrator rights: it puts the app
   in for your Windows user, adds a shortcut to the desktop and the Start
   menu, and starts the app.

Windows 10 or 11, 64-bit.

The installer is not signed, so Windows does not know who made it. On a first
download SmartScreen says "Windows protected your PC": press **More info**,
then **Run anyway**.

## First steps

- The HUD opens at the top right of the main screen. Drag it by its header;
  the padlock locks it, and a locked HUD lets every click through to the game.
- EVE must run in a window (fixed window or windowed), not exclusive
  fullscreen: nothing can draw over that.
- The tray icon has **Run a test fight** and **Run a test fleet**: scripted
  runs that show every block without undocking.
- If the HUD stays on **Waiting for combat** while you fight, open the
  settings and press **Check the logs**: it says what it found and what to
  change.
- It reads the logs of the English and of the Russian game client.
- For **hostiles nearby** open the settings, the Intel page, switch it on and
  tick your intel channels. **Run test intel**, on the same page, shows it
  first. The game writes its chat to files while **Log Chat to File** is on
  (Esc menu, Chat tab), as it is unless you switched it off. Point at the
  yellow mark or the red row for the list of reports: a click on a pilot
  there copies the name, the arrow beside it opens the pilot on zKillboard.
- To check the pilots in Local: connect the app to your community's Avain, on
  the Avain page: one button, and your browser does the rest. In the game
  click a name in Local's list, press Ctrl+A and Ctrl+C, then press the
  magnifier in the HUD's header. Point at its answer for the list. **Run test
  intel** shows this too, on made-up pilots and without an Avain.

## Updates

The app updates itself. At each start, and every six hours while it runs, it
asks this repository for a newer release and downloads it:

- a version found at start goes in at once, with a restart of about ten
  seconds, unless a fight is on or the settings window is open;
- a version found later goes in when you close the app. Until then the About
  page has **Restart now**.

**Update by itself**, on the About page, switches all of it off.

## What it does and does not do

- It reads the game's log files in `Documents\EVE\logs\Gamelogs`. It does not
  read the game's memory, change its files, or send it input.
- With hostiles nearby switched on it also reads chat logs, in
  `Documents\EVE\logs\Chatlogs`: those of the channels you ticked, and your
  Local log for the one line in which the game names your system. Nothing it
  reads there is stored. With an Avain connected, the names of the pilots
  reported near you go to that Avain, to learn how dangerous they are; the
  Intel page has a switch for that. Nothing else of it is sent.
- It reads the clipboard when you press the magnifier, and at no other time:
  the pilots' names on it go to your Avain, a text that is no list of pilots
  goes nowhere. That Avain looks pilots up at CCP and zKillboard; the app
  itself asks neither.
- It opens two kinds of connection and no other: the update check, to
  `github.com` and GitHub's file hosts
  (`release-assets.githubusercontent.com`, `objects.githubusercontent.com`),
  and your community's Avain, once you connect the app to it yourself: the one
  whose address is built into the app, which the Avain page names. The update
  check sends the request and nothing with it: the host sees your PC's
  address and the app's version.
- The arrow beside a pilot opens `zkillboard.com` in your own browser, with
  that one name in the address. The app itself sends nothing there.
- Its own files (settings, fits, statistics) are in `%APPDATA%\Avain HUD`.

## Remove

**Installed apps** in Windows' settings takes the program and its shortcuts.
Your settings, fits and statistics stay in `%APPDATA%\Avain HUD` until you
delete that folder.
