## Everywhere

| Button | What it does |
|---|---|
| Power, short press | From 0.9.70 a window with **Cancel**, **Sleep**, **Restart** and **Power off**, everywhere: in the menu, in games (Restart and Power off save the game first), in Linux games and apps; Sleep is already selected, and pressing power again sleeps. Deadcast and PPSSPP still sleep right away. Up to 0.9.69 it only asks whether to sleep. One more press wakes the console and the game continues where it was. |
| Power, held | After a couple of seconds it asks whether to power off or restart. During a game it saves and powers off. |
| Volume + / − | Change the volume, with an on-screen bar even in games. |

## In the launcher

| Button | What it does |
|---|---|
| A | Open, confirm, start the game |
| B | Back |
| X | Game details |
| Y | Add to or remove from favorites |
| Start | Settings |
| Select | Filters and sorting (in Games); **Switch game** on the home screen (from 0.9.52); the emulator guide in Platforms (from 0.9.105) |
| Menu | Quick panel (from 0.9.56): battery, temperature, play time, Wi-Fi, speaker, LED, music, screenshot, sleep, restart, power off, brightness and volume |
| L / R | Switch tabs in Games |

The first button on the home screen opens **Platforms**: one picture per emulator, plus Linux, favorites and collections. A opens the games, B in Games comes back to Platforms, X downloads the images of that emulator (from 0.9.38), **Y** opens the console's **Options**: aspect ratio, filter, bezel and processor for all its games (from 0.9.63). The first item of every game list is **Random game** (from 0.9.64). Emulators come from the [Store](Store): its button is on the home screen too.

### Emulator guide

From 0.9.105, in Platforms **Select** opens the guide of the chosen emulator: a drawing of your console (Smart Pro or Brick Pro) with what each button does in those games, and next to it the folder for the games and the BIOS files they need. The first game of an emulator with its own menu (PSP, Nintendo 64, Dreamcast) shows the guide by itself, once. It is also on each emulator's page in the Store, before you install it, and from 0.9.109 in the apps that bring one (**Select** on the Apps screen): it comes with the next Music player and Video versions.

![The FinalBurn Neo guide](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/guide.png)

## In arcade and console games

Press **Menu** to open the game menu: resume, switch game, save and load state, change for (this game or the whole console), aspect ratio, video filter, bezel, screen rotation, CPU profile, game options, controls, restart, exit. To leave the game choose **Exit to menu**.

### Shortcuts (hold Menu)

| Combination | What it does |
|---|---|
| Menu + R | Save state |
| Menu + L | Load state |
| Menu + R2 | Fast forward |
| Menu + X | Screenshot |
| Menu + Up / Down | Volume |
| Menu + Left / Right | Brightness |

From the menu's **Controls** item you can choose which console button each game control uses, for this game, the whole console or every game (**Change for**). Every item of the menu is explained in [Playing](Playing).

## In Dreamcast games

On the Brick Pro the Dreamcast runs with Deadcast: **Menu** opens Deadcast's own menu, with save states, options and quit; Mosaik's game menu is not available there, and a short press of power sleeps right away. On the Smart Pro it runs with Flycast (experimental, from 0.9.67): **Menu** or **Select** open Flycast's own menu, and **holding Menu** opens Mosaik's menu, with a **Controls** page (from 0.9.76). Always quit the game from the emulator's menu, so the memory-card saves are written. From 0.9.76 A, B, X and Y are the buttons with those letters on the TrimUI (update **Dreamcast** in the Store); controls already changed by hand are kept.

## In Nintendo 64 games

Hold **Menu** for 1 second: Mosaik's menu appears over the paused game with resume, **Save state** and **Load state** (from 0.9.75, one slot, in `Saves/n64/state`), **Controls** (from 0.9.76), volume, brightness and exit. Always leave the game with **Exit to menu**, so the cartridge saves are written.

The **Controls** page shows which TrimUI button does each Nintendo 64 button:

<img src="https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/ingame-n64-controls.png" width="480" alt="Controls page of the Nintendo 64">

| Nintendo 64 | TrimUI |
|---|---|
| A, B | A, B |
| Z | L2 or R2 |
| L, R | L1, R1 |
| Start | Start |
| Stick | Left stick |
| D-pad | D-pad |
| C buttons | Right stick; also Y (C left) and X (C up) |

Up to 0.9.75 the buttons went by position (the N64 A was the TrimUI B): update **Nintendo 64** in the Store. The controls are in `Saves/n64/mupen64plus/mupen64plus.cfg`, which you can edit with **Files** or **Transfer files**; controls changed by hand are kept by the update. To try the heavier Glide64mk2 graphics, write `glide64mk2` in `Saves/n64/video.txt`.

## Analog sticks

The sticks of every player reach the emulators; PlayStation games get a DualShock. In a game that reads the sticks the left stick no longer works as the D-pad; in the others (arcade, NES, Mega Drive…) it still does.

## In Linux games

Hold **Menu** for 1 second: a menu appears over the paused game with resume, volume, brightness and exit. **B** or **Menu** resume the game.

## Extra Brick Pro buttons

| Button | What it does |
|---|---|
| HOME (side) | Back to the launcher |
| The two bars below the screen | Save and load the game |
| FN switch | Turns on maximum performance |

You can choose what HOME, F1 and F2 do during arcade and console games in **Settings → Controls**.
