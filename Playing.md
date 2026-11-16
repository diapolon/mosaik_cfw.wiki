How to manage a game from its page and from the menu that opens during play: saves, performance, picture size, filters, bezels, controls.

## The game page

From 0.9.64 the first item of every game list is **Random game** (a die): **A** picks one of the games shown and opens its page.

In the library, press **X** on a game to open its page: picture, platform, play time and when you last played. From here **A** starts the game, **Y** adds it to favorites or removes it, **X** opens the game options.

![Game page](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/game-page.png)

### Game options

![Game options](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/game-options.png)

| Item | What it does |
|---|---|
| Collections | One checkbox per collection: A adds or removes the game. The number is how many games are in it. |
| New collection… | Creates a collection and puts the game in it. Rename or delete collections in **Settings → Games → Collections**. |
| Hide this game | Removes it from the lists, for example a BIOS or a duplicate. Find it again in **Select → Collection → Hidden**, where the same item reads **Show this game again**. |
| Genre | Changes the genre of this game only, or creates a new one. To rename or merge genres: **Settings → Games → Game genres**. |
| Game diagnosis | Checks that the emulator, the game files and the BIOS are there and match, and says what to copy where. |
| Reset game | Clears this game's settings, game options (DIP switches) and high scores. A second question asks whether to delete the save states and battery saves too. The ROM always stays. |
| Start at power on | From 0.9.64: the game starts by itself at power on, from the beginning (a game to resume comes first); leaving it goes back to the menu. One game only; remove it here or in **Settings → Games → Start a game at power on**. |

## The in-game menu

During an arcade or console game press **Menu**. The game pauses; **B** goes back to it. What you change here applies **to this game only**, or to all the games of the console with **Change for**; the general defaults are in [Settings](Settings) (Games section).

![In-game menu](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/ingame-menu.png)

| Item | What it does |
|---|---|
| Resume | Back to the game |
| Switch game | Your last games in a row, with the picture of where you left them (from 0.9.52): pick one and the game you are playing goes to its autosave, the other starts from its own. Games without an autosave, Linux games, Dreamcast, N64 and PSP start from the beginning. Also with **Select** on the home screen |
| Save state / Load state | Saves or loads the current slot (slot 1 unless you chose another one in Save states) |
| Save states | The page with all the slots, below |
| Disc | Changes disc in games on more than one disc (loaded with an `.m3u` file) |
| Change for | From 0.9.62: **This game** or **All <console> games**. The rows below (and Filter settings, Game options, Controls) then change this game only, or every game of the console that has no choice of its own. Next to a value, *game* or *console* says where it comes from; without a word it comes from Settings. It goes back to **This game** each time you open a game |
| Aspect ratio | **Original** keeps the game's proportions; **Integer pixels** makes every pixel the same size, for the sharpest picture, with black borders; **Full screen** stretches it to fill the screen |
| Video filter | Sharp, Smooth, Scanlines, LCD grid, CRT; with the Shaders package from the Store (Store → Filters) also Sharp pixels, Curved CRT, CRT with glow |
| Bezel | A frame around the game, below |
| Screen rotation | Normal, or 90° left or right to play vertical arcade games with the console turned (TATE) |
| Performance profile | How fast the processor runs, below |
| Filter settings | The adjustable parts of a shader filter (for example the curvature of Curved CRT): Left/Right change the value, A restores the default. Grey when the filter has none |
| Game options | The emulator's options for this game. In arcade games also the DIP switches (difficulty, lives, language) and the service menu. Some apply after **Restart** |
| Controls | Which console button each game control uses |
| Shortcuts | The list of combinations with Menu |
| Like the other games / Like Settings | With **Change for: This game**, removes this game's choices, so it follows the console again; with **All <console> games**, removes the console's choices, so its games follow Settings (choices made for single games stay). Rotation, saves and states stay |
| Restart | Starts the game again from the beginning; unsaved progress is lost |
| Exit to menu | Back to the library |

From 0.9.63 you can also set aspect ratio, filter, bezel and processor for all the games of a console without starting one: on **Platforms**, press **Y** (**Options**) on the console. These are the same choices as **Change for: All <console> games**; controls and game options stay in the game menu.

![More items](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/ingame-settings.png)

## Saves

There are two kinds of save, and they are independent.

**Battery saves.** Games that save by themselves (Zelda, Pokémon, RPGs) write their memory as on the real cartridge. Mosaik keeps it in `Arcade/Saves/<console>/<game>.srm`, plus `.rtc` for the cartridge clock (Pokémon Gold, Silver, Crystal). It is written as soon as it changes and every time you leave, even with a flat battery. Nothing to do: just save inside the game as usual.

**Save states.** A photograph of the whole game at that instant, which works in any game. Open **Menu → Save states**:

![Save states](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/ingame-saves.png)

- **Slot 1, 2, 3**: yours. Pick one with the D-pad, **X** saves, **A** loads. Each slot shows a picture and when it was saved; the slot marked *In use* is the one used by Save state, Load state and the shortcuts.
- **Automatic**: written by the console when it powers off or sleeps during a game and, if **Settings → Games → Save when leaving a game** is on, when you exit to the menu. The home screen then offers **Resume**, and with **Resume last game at power on** the console starts again right there.
- **Previous copy**: the automatic save before the last one. If the last one came at a bad moment, go back to this one.
- When you load a slot, the game you were playing is first put in the automatic save, so nothing is lost by mistake.

States are in `Arcade/Saves/<console>/` next to the battery saves (`<game>.state`, `.2.state`, `.3.state`, `.auto.state`), with a `.png` preview. A state may not load after an emulator update from the Store: for long games, also save inside the game. **Settings → Card and data → Transfer files** makes a backup of the whole `Saves` folder in one go (see [Wi-Fi and updates](Wi-Fi-and-updates#transferring-files-over-wi-fi)).

## Performance profile (CPU)

| Profile | When to use it |
|---|---|
| Automatic | Uses the general profile from Settings, or the one some heavy games have by default (it says so in a short message when the game starts) |
| Minimum, Power saving | Longer battery life for light games (NES, Game Boy, older arcade) |
| Balanced | The middle ground |
| Performance | Heavier games: CPS3, PlayStation, Dreamcast, PSP. Uses more battery and gets warmer |

If a game slows down or the sound crackles, try **Performance**. On the Brick Pro the **FN** switch forces Performance for as long as it is on, whatever the profile.

## Bezels

A bezel is a picture around the game, in the empty sides of the screen. Turn it on for all games in **Settings → Games → Game bezels**, for a console (**Y** in **Platforms**), or for one game from the menu.

From 0.9.37 the [Store](Store) has a **Bezels** folder with ready-made sets, drawn for Mosaik on both screens: **Handhelds** (the game inside a handheld for Game Boy, GBA, Game Gear, Neo Geo Pocket, Lynx, WonderSwan, Pokémon mini), **Television** (an old TV set for the home consoles) and **Arcade** (the sides of a cabinet, also for vertical games). Install them, then turn the bezels on.

![The bezel sets](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/bezels.png)

You can also use your own pictures. Mosaik looks for a PNG in this order:

1. `Arcade/Bezels/<emulator>/<game>.png`, for example `Arcade/Bezels/fbneo/sf2.png`;
2. `Arcade/Bezels/<game>.png`;
3. `Arcade/Bezels/<console>/_default.png` (from 0.9.37), the bezel of every game of that console, for example `Arcade/Bezels/snes/_default.png`;
4. `Arcade/Bezels/<console>/_mosaik.png`, the one installed from the Store;
5. `Arcade/Bezels/_default.png` for horizontal games, `_default_vertical.png` for vertical ones.

`<game>` is the ROM name without the extension; `<console>` is the folder name used in `Saves` (`gb`, `snes`, `md`, `fbneo`…). Your own pictures always come before the Store ones, and the Store never writes over them. The PNG should be the size of the screen (1280×720 on the Smart Pro, 1024×768 on the Brick Pro) with a transparent window where the game goes: Mosaik finds the window by itself. From 0.9.37 a name ending in `-1024x768`, for example `_default-1024x768.png`, is used only on that screen, so one card can hold a bezel for each model. To place it exactly, add a `.json` with the same name containing `{"viewport": [x, y, width, height]}`. You can copy bezels with the card in a computer or over Wi-Fi with **Transfer files** (the `Bezels` folder is writable).

## Controls

![Controls](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/ingame-controls.png)

On the left the console button, after the dot what it does in the game; **Left/Right** changes the button. The change applies to this game only, or to the whole console with **Change for**; the last item brings back the default controls.

## Shortcuts

![Shortcuts](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/ingame-shortcuts.png)

Hold **Menu** and press: **R** saves, **L** loads (the slot in use), **R2** fast forward, **X** screenshot (in `Arcade/Screenshots`), **Up/Down** volume, **Left/Right** brightness. On the Brick Pro the two bars under the screen save and load too, and **HOME**, **F1**, **F2** can be set in **Settings → Controls**.

## Where a game's files are

| File | Contents |
|---|---|
| `Saves/<console>/<game>.srm`, `.rtc` | Battery save and cartridge clock |
| `Saves/<console>/<game>.state`, `.2.state`, `.3.state`, `.auto.state` | Save states, with a `.png` preview |
| `Saves/<console>/<game>.cfg` | Aspect ratio, filter, bezel, rotation, profile and controls of this game |
| `Saves/<console>/<game>.opt` | Game options and DIP switches |
| `System/console/<console>.cfg`, `.opt` | The choices made with **Change for: All <console> games** (from 0.9.62) |

Deleting the `.cfg` brings the game back to the console's settings and then to the general ones. A game keeps only what you changed for it (from 0.9.62; older files are tidied up the first time). **Reset game** on the game page does the same without a computer.
