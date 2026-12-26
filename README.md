<p align="center">
<img src="pictures/hero.png" width="818" alt="Avain HUD: what your combat log was trying to tell you. On the left the raw log of a fight, on the right the same fight on the overlay: damage dealt and taken, the target, and how well each weapon hits.">
</p>

<p align="center">
<a href="../../releases/latest"><img src="pictures/download.png" width="330" alt="Download for Windows"></a>
<a href="../../releases/latest"><img src="pictures/download-mac.png" width="278" alt="Download for Mac"></a><br>
<sub>Windows 10 and 11, 64-bit · no administrator rights · updates itself, never mid-fight</sub><br>
<sub>macOS 13 or newer · Apple silicon and Intel · macOS stops it the first time: <a href="#on-a-mac"><b>how to open it</b></a></sub>
</p>

<p align="center">
<img src="pictures/hitting.png" width="407" alt="Are you hitting? One word for every weapon as you fire, Hitting or Partly, and the last five hits.">
<img src="pictures/near.png" width="407" alt="Who's near? Intel reports and kills, counted in jumps: a hostile two jumps out, with the list open.">
<img src="pictures/local.png" width="407" alt="Who's in Local? One line for 32 pilots, five dangerous and four who fly together, with the list of the most dangerous open.">
<img src="pictures/fleet.png" width="407" alt="How is everyone doing? Four pilots on one HUD, with the damage of each.">
<img src="pictures/isk.png" width="407" alt="What does it pay? Bounties of the site and the session and ISK an hour, with its wallet and ESS parts.">
<img src="pictures/capacitor.png" width="407" alt="How long do you last? Neutralizers against your recharge, from full to empty in 1:06.">
</p>

*Who's near* starts once you tick your intel channels. With your community's
Avain it also shows the latest kills near you, and needs no channel for them.
*Who's in Local*, and the danger figure beside a pilot, need that Avain too.
*How long do you last* needs your fit, pasted once. Also on board: alerts with
a sound, a recap of every fight, a calendar of every month, the English and
the Russian game client.

## Three steps

1. **Download it and run it.** The buttons open the newest release. For Windows
   take `Avain-HUD-Setup-<version>.exe`. It is not signed, so Windows says
   "Windows protected your PC": press **More info**, then **Run anyway**. For a
   Mac take `Avain-HUD-<version>.dmg`: [On a Mac](#on-a-mac) shows the way,
   step by step.
2. **Drag the HUD where you want it, then lock it.** A locked HUD lets every
   click through to the game. EVE must run in a window, not in exclusive
   fullscreen.
3. **Undock.** Or press **Run a test fight** in the tray menu first (on a Mac,
   the menu bar) and watch every block move from the station.

## On a Mac

One file for Apple silicon and Intel, for macOS 13 or newer.

1. **Download it.** Open the [newest release](../../releases/latest) and take
   `Avain-HUD-<version>.dmg`.
2. **Install it.** Open the file, and in the window that appears drag
   **Avain HUD** onto **Applications**.
3. **Open it: macOS stops it once.** Start Avain HUD from Applications. The app
   has no certificate from Apple, so macOS says "Avain HUD" Not Opened. Press
   **Done**. Not the blue button, **Move to Trash**: that throws the app away.
4. **Let it through.** Open System Settings, **Privacy & Security**, scroll
   down to "Avain HUD" was blocked, and press **Open Anyway**. macOS asks once
   more, and for your password or fingerprint. The button stays for about an
   hour: if it is gone, start the app again.
5. **Let it read the game's logs.** When macOS asks whether Avain HUD may use
   your **Documents** folder, allow it. The game keeps its logs there, in
   `Documents/EVE/logs`, and without them the HUD reads nothing.

The app lives in the menu bar at the top of the screen, not in the Dock: a
click on its mark there opens the menu. No mark to be seen? A full menu bar
hides some. Open Avain HUD from Applications once more, and its settings
window opens.

<details>
<summary><b>A new version on a Mac</b></summary>

The app looks for a new version at the same times as on Windows, and says on
the About page and in its menu that it is out. It cannot replace itself without
a certificate from Apple, so you put the new one in:

1. Press **Open the release page** on the About page, and download the new
   `.dmg`.
2. Quit the app: **Quit Avain HUD** in its menu.
3. Open the file, drag **Avain HUD** onto **Applications**, and replace the old
   one.
4. Open it. To macOS it is a new app: it is stopped once more, and asks about
   the Documents folder again. If you connected it to an Avain, macOS asks
   about the keychain too, where the key to that connection is kept.

Your settings, fits and statistics stay.

</details>

<details>
<summary><b>If the HUD reads nothing on a Mac</b></summary>

- Open the settings and press **Check the logs**: it says what it found and
  what to change.
- Did you not allow the Documents folder? In System Settings, **Privacy &
  Security**, **Files & Folders**, switch it on for Avain HUD. Then quit the
  app and open it again.

</details>

<details>
<summary><b>Remove it from a Mac</b></summary>

Quit the app and drag it from Applications to the Trash. Your settings, fits
and statistics stay in `~/Library/Application Support/Avain HUD` until you
delete that folder.

</details>

## What it does and does not do

It reads the game's log files in `Documents\EVE\logs\Gamelogs`. It does not
read the game's memory, change its files, or send it input.

<details>
<summary><b>Everything else it reads, opens and sends</b></summary>

- With hostiles nearby switched on it also reads chat logs, in
  `Documents\EVE\logs\Chatlogs`: those of the channels you ticked, and your
  Local log for the one line in which the game names your system. Nothing it
  reads there is stored; the settings keep the names of the channels you tick
  and of the pilots you untick. With an Avain connected, the names of the
  pilots reported near you go to that Avain, to learn how dangerous they are;
  the Intel page has a switch for that. Nothing else of it is sent.
- With hostiles nearby switched on and an Avain connected, it also asks that
  Avain every 30 seconds for the newest kills of the whole game, and works out
  on your PC which of them are near. The question says how many minutes back to
  look and nothing of your pilots or where they are. The names of the pilots
  who made a kill near you then go to that Avain too, by the same switch as
  those of reported pilots. The Intel page has a switch for the kills.
- As long as the kills are switched on and an Avain is connected, it also asks
  Windows which of the game's windows are open and reads the pilots' names in
  their titles: a pilot whose client is closed raises no alarm. Those names go
  nowhere. On a Mac it asks whether the game is running.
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
  that one name in the address, and a click on a ship that died opens that kill
  there. The app itself sends nothing there.
- Its own files (settings, fits, statistics) are in `%APPDATA%\Avain HUD`, on
  a Mac in `~/Library/Application Support/Avain HUD`.

</details>

<details>
<summary><b>Install on Windows, in full</b></summary>

1. Open the [newest release](../../releases/latest) and download
   `Avain-HUD-Setup-<version>.exe`.
2. Run it. It asks nothing and needs no administrator rights: it puts the app
   in for your Windows user, adds a shortcut to the desktop and the Start
   menu, and starts the app.

Windows 10 or 11, 64-bit.

The installer is not signed, so Windows does not know who made it. On a first
download SmartScreen says "Windows protected your PC": press **More info**,
then **Run anyway**.

</details>

<details>
<summary><b>First steps, one by one</b></summary>

- The HUD opens at the top right of the main screen. Drag it by its header;
  the padlock locks it, and a locked HUD lets every click through to the game.
- EVE must run in a window (fixed window or windowed), not exclusive
  fullscreen: nothing can draw over that.
- The tray icon, on a Mac the mark in the menu bar, has **Run a test fight**
  and **Run a test fleet**: scripted runs that show every block without
  undocking.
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
- **Kills nearby** stand in the same list, each with a skull: what died, who
  lost it and who did it. They need no channel, only the app connected to your
  community's Avain, on the Avain page, and hostiles nearby switched on. They
  come some minutes late, as zKillboard gets them. A click on the ship that
  died opens that kill on zKillboard.
- An Avain that sends them adds whom each pilot flies for: at the right of a
  line in that list, the tickers of the corporation and the alliance. Point at
  a pilot for the full names.
- One of your pilots travels while the others farm? Untick that one under
  **Your pilots**, on the Intel page: hostiles near only that pilot raise no
  alert then, until you tick the pilot again.
- To check the pilots in Local: connect the app to your community's Avain, on
  the Avain page: one button, and your browser does the rest. In the game
  click a name in Local's list, select all and copy (Ctrl+A and Ctrl+C on
  Windows), then press the magnifier in the HUD's header. Point at its answer
  for the list. **Run test
  intel** shows this too, on made-up pilots and without an Avain.

</details>

<details>
<summary><b>How it updates</b></summary>

On Windows the app updates itself. At each start, and every six hours while it
runs, it asks this repository for a newer release and downloads it:

- a version found at start goes in at once, with a restart of about ten
  seconds, unless a fight is on or the settings window is open;
- a version found later goes in when you close the app. Until then the About
  page has **Restart now**.

**Update by itself**, on the About page, switches all of it off.

On a Mac you put a new version in yourself: see [On a Mac](#on-a-mac).

</details>

<details>
<summary><b>Remove it from Windows</b></summary>

**Installed apps** in Windows' settings takes the program and its shortcuts.
Your settings, fits and statistics stay in `%APPDATA%\Avain HUD` until you
delete that folder.

</details>

<br>

<sub>The pilots in the pictures are made up: the app's own test runs. EVE Online is a trademark of CCP hf. Avain HUD is a fan-made tool, not affiliated with or endorsed by CCP.</sub>
