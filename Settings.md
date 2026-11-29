Settings open with **Start** and are organized in eight sections. How they look depends on the theme: cards in Tessera, a numbered menu in Cabinato, buttons at the top in Onda (L/R switch section).

![The Mosaik settings, organized in categories](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/settings.png)

## Display and sound

| Option | Description |
|---|---|
| Brightness, Volume | Also apply in games. From 0.9.66 the 20 volume levels are equal steps, and headphones are recognised when plugged in and get their own, lower range. |
| Channel test | From 0.9.66: a sound on the left, then on the right, with the side lit up. If the sound comes from the other side, tell us. |
| Speaker at rest | Brick Pro: against the faint hiss at idle, switches the speaker amplifier off after 4 seconds without sound and back on at the next sound. Off (A) and Off (B) are two ways of doing it: tell us which one pops less. Default: always on. |
| Music | Background music for the menu, from the files in the `Music/Menu` folder. Off by default (from 0.9.61): choose a volume to turn it on. A skips to the next track. After you listen to something in the Music player app, the menu stays silent until the next start. |
| LEDs | Light effect: off, steady, breathing or pulse. On low battery they blink red. While charging the light is orange, and green when full. |
| LED colour and brightness | “Theme” uses the main colour of the chosen theme. |

## Appearance

| Option | Description |
|---|---|
| Theme | Tessera, plus the themes installed from the [Store](Store) (Cabinato, Onda, Cover, Starry…). Each one changes the home screen, Games, the game page and the settings. From 0.9.63 each theme remembers its variant and home covers. |
| Theme variant | The color scheme. Tessera: Coral, Sage, Night and more; Cabinato: Phosphor, Cobalt, Ruby and more. |
| Language | Italian, English, German, Spanish, French and Portuguese. |
| Home covers | Size of the covers, in carousel themes. |
| Reset theme | From 0.9.63: variant and home covers of the current theme as it was installed. |
| Box art as cover | For console games, shows the box as the cover, once it has been downloaded, instead of the screenshot. On by default. |
| Screensaver | Your games' screenshots or a blank screen, after 2 or 5 minutes. |

## Games

| Option | Description |
|---|---|
| Game aspect ratio | Original, Integer pixels (sharp image) or Full screen. |
| Video filter, Game bezels | Picture effects and a frame around the game. |
| Duplicate games | If an arcade game is in both FinalBurn Neo and MAME, show both or only one. |
| Games without ROM | Also shows arcade catalog games you don't have. |
| Game genres | Rename and merge genres. |
| Collections | Rename or delete your collections. |
| Performance profile | Power saving extends battery life, Performance helps heavier games. It applies in games: when idle, the launcher slows down by itself to run cooler. |
| Resume last game at power on | If you power off during a game, it starts again from there. |
| Start a game at power on | From 0.9.64: shows the game chosen with **Start at power on** in its options; **A** removes it. |
| Save when leaving a game | Off by default. When on, leaving a game to the menu puts it in the automatic save, and you pick it up from the home screen with “Resume”. |

## Controls

| Option | Description |
|---|---|
| Controllers | Chooses whether an external controller is player 1 or 2. |
| Button test | Shows every button you press and the position of the sticks. Hold B to exit. |
| Calibrate sticks | For a stick that doesn't return to the centre or doesn't reach the edge: keep the sticks still, rotate them to the edges, save. If you cancel nothing changes, and you can go back to the default values at any time. |
| F1, F2 and HOME buttons | Brick Pro only: what they do during arcade and console games. |

## System

| Option | Description |
|---|---|
| Battery | From 0.9.64: charge over the last hours as a chart and the time left, estimated after about a quarter of an hour of use on battery (sleep does not count). From 0.9.65 also the last sleep and how much charge it cost, drawn as a thin grey line. |
| Wi-Fi | Turns Wi-Fi on or off. When it is on, the console connects about 15 seconds after power-on. |
| Wi-Fi networks | Shows the networks to connect to. |
| Bluetooth | From 0.9.88: turns Bluetooth on or off, for headphones and speakers. See [Bluetooth headphones](Bluetooth). |
| Bluetooth devices | Search (**Y**), pair and connect (**A**), forget (**X**) headphones, speakers and controllers. |
| Automatic time | From 0.9.64, on by default: with Wi-Fi connected the console gets the exact time from the internet, once per power on. |
| Date and time, Time zone | The time also follows daylight saving. From 0.9.39 every time zone is there: **A** on Time zone opens the regions, then the cities with their offset from UTC. |
| Card removed | From 0.9.114: what the console does when you take the card out with it on: turn off or sleep after 30 seconds, 1 or 5 minutes. See [Troubleshooting](Troubleshooting#i-took-the-card-out-with-the-console-on). |
| Auto sleep | Puts the console to sleep after a period without input, in the launcher, (from 0.9.57) in the apps and (from 0.9.113) in Linux games, also while paused; a controller connected after the game started, or a button held down, counts as play. Never while the console is working: downloading, installing, checking, transferring files, playing. A window waiting for your choice does not keep it awake. The power button wakes it. |
| Auto power off | Powers off after a period without input, in the launcher and (from 0.9.57) in the apps, with the same rules as Auto sleep. |

## ROMs and images

| Option | Description |
|---|---|
| Verify ROMs | **Quick** checks that every arcade zip contains the right files; **Full** also reads all the data and finds damaged files, for console games too. |
| Download images | Covers and information, over Wi-Fi, for the emulators you tick (from 0.9.38): for arcade games from ArcadeDB, for console games found from the ROM itself (box, year, publisher, genre, players). From 0.9.48 it needs the **Download images** app from the Store. See [Loading games](Loading-games#covers-and-information). |
| Clean up images | Deletes images of games no longer on the card. |

## Card and data

| Option | Description |
|---|---|
| Transfer files | Manage the card's files from a computer or phone over Wi-Fi, and make or restore a backup. See [Wi-Fi and updates](Wi-Fi-and-updates#transferring-files-over-wi-fi). |
| Reset settings | Settings, lists, collections and Wi-Fi networks back to new, and from 0.9.68 also the settings of each console; games, saves and play time stay. Asks twice, then restarts with the first-run screens. |
| Erase everything | Also erases ROMs, BIOS files, saves, images, music, videos, and the Linux games and apps you copied yourself, like a freshly written card. The system, emulators, apps and Linux games from the Store, themes, bezels, filters and stick calibration stay (Linux games from the Store are kept from 0.9.68). Asks three times: the last time hold A for 3 seconds. |

## Updates

| Option | Description |
|---|---|
| Update system | Downloads and installs the new version over Wi-Fi: see [Wi-Fi and updates](Wi-Fi-and-updates). |
| Update channel | Stable or Development (test builds). |
| Update notice | Once a day, when Wi-Fi is connected, checks for a new version and shows a notice on the home screen. It doesn't download anything. |
| Diagnostic log | Off by default. Turn it on to track down a problem: it writes to `Arcade/Logs`, fully from the next start. |
| About | Space on the card and what uses it; at the bottom the version and the boot area generation, with a notice when some fixes need [writing the card again](Installation#writing-the-card-again-without-losing-anything). |
| Support Mosaik | A PayPal donation to help development: shows a QR code. Also with **Y** on the first settings page. |

Sleep, restart and power off are on the home screen.

## Per-game settings

From the in-game menu you can change aspect ratio, filter, bezel, rotation, CPU profile, options and controls for that game only. With **Change for** in the same menu, or **Y** (**Options**) on a console in **Platforms**, the same choices apply to all the games of that console: see [Playing](Playing#the-in-game-menu). With the CPU profile on Automatic the game uses the general profile; Minimum and Power saving use less power, but heavy games may slow down. When a game has its own profile, a short message says so when it starts.

To bring a game back to how it was the first time, open its details page, press **X** and choose **Reset game**. It clears that game's settings, DIP switches and high scores. Save states and battery saves are deleted only if you confirm it separately.

**Save states** in the in-game menu is a page with three slots, each with a preview and the time it was saved, plus the automatic save and its previous copy: A loads, X saves. When you load a slot, the current game stays in the automatic save. The game page shows which slots are used.
