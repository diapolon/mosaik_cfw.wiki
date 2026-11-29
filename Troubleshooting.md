## The console doesn't turn on with the card

Check that you wrote the image for your model: `smartpro` or `brickpro` in the file name. With the wrong one the console doesn't start, but nothing gets damaged: write the right image. Without the card the original system starts as usual.

## Black or red screen at startup

1. Hold the power button for 10-20 seconds.
2. Remove the card and look in the `Arcade/Logs` folder: if startup stopped with an error, `passi.txt` and a `dmesg` file describe what happened.
3. If the card is damaged, write the image again. Copy your saves to your computer first.

## A console has no games, or the emulator is missing

Since 0.9.20 emulators are installed from the [Store](Store). A new card has none: open the Store from the home screen. An archived emulator comes back with **Download again**, with its games and saves.

## A game won't start

- The console tells you itself: when a game can't start, **Game diagnosis** says what's missing and where to copy it. You can also open it from the game details: press X, then choose **Game diagnosis**.
- Run **Verify ROMs** and open the game's details page: it shows what's missing, including a BIOS.
- Neo Geo games need `neogeo.zip` in `Arcade/Bios`.
- Console games: check that the file is in the right folder (`Roms/SNES` for Super Nintendo, `Roms/GBA` for GBA…) and, if zipped, that the zip contains one game.

## A game is slow or the audio crackles

- Try the **Performance** profile in Settings → Games.
- Some 3D arcade games are too heavy for these consoles or aren't supported by the included emulators.
- Try the same arcade ROM with the other emulator, if it's in both.

## Brick Pro: freezes and restarts while Wi-Fi starts

A few seconds after Wi-Fi turns on, a Brick Pro could freeze and restart by itself. The cause is in the TrimUI firmware ([details](https://github.com/diapolon/mosaik_cfw/issues/1)). **Fixed in 0.9.17:** while Wi-Fi starts the buttons pause for a moment, then everything works as usual. Since 0.9.20 a notice at the top of the screen, **Wi-Fi starting: buttons paused**, shows the pause, and the buttons come back as soon as the first network scan ends (tested with 500 Wi-Fi starts, no freeze). With older versions, update to 0.9.17; until then, turning Wi-Fi off in **Settings → System** avoids the freeze.

## Black screen after Restart or Power off while charging

With the charger connected, the console could stay on a black screen after a restart or a power off: the power button did nothing, only volume down + power, then power, brought it back ([details](https://github.com/diapolon/mosaik_cfw/issues/2)). **Fixed in 0.9.17:** with the charger connected the console powers off properly and turns on normally with the power button; **Restart** becomes a power off, with a message. With older versions, unplug the charger before restarting or powering off.

## Only about 2 GB of space on a big card

At its first start Mosaik expands its partition to the whole card. If the card still shows only about 2 GB, install **SD card space** from **Store → Apps** (from 0.9.53, works on every version with the Store) and open it from **Apps**: it shows the size of the card and of the partition, expands it with **A** (then power off and on again; your files stay), or tells you why it can't. Use version **1.3** or newer of the app: it also fixes cards whose partition table already reaches the end of the card while the partition stayed small (before, it answered there was nothing to do). Cards written from 0.9.53 also write the reason in `Arcade/Logs/sdgrow.txt`; from 0.9.59 the first start checks the partition table and the file system before writing.

## The computer asks to format the card

Say no. The card contains boot partitions your computer can't read: that's normal. The one with your files is called `MOSAIK` (`ARCADE` on cards installed before 0.9.6).

## `FSCK0000.000` or `FSCK0000.REC` files on the card

- **`FSCK0000.000` files or folders inside your folders:** macOS sometimes gives two files in the same folder the same short (8.3) name, and after a forced power-off the card check renamed one of them. Since 0.9.16 the console finds and fixes these names when it starts. If you still find one, copy the affected game or files again from your computer.
- **`FSCK0000.REC` files in the main folder of the card:** pieces of data recovered by the card check after a forced power-off, not part of any game. You can delete them. From 0.9.54 the menu tells you when there are new ones, with **Delete** or **Keep**; with **Files** 1.9 you can also see them on the console under **SD card**, at the top of the Arcade folder.

## Damaged files or odd errors after copying

Cheap cards and readers can damage files without reporting errors. Try another reader and, if the problem persists, another microSD.

## mosaik.local won't open

The name works only while **Transfer files** is open on the console. Write it with `http://` (`http://mosaik.local`), and use a computer on the same Wi-Fi network. Some Android phones don't know `.local` names: scan the QR code or use the address with numbers shown in the window.

## Covers won't download

Check that Wi-Fi is connected and that the date and time are right. Some lesser-known games may have no images. Console games are recognised from the ROM itself: hacks, translations and modified ROMs are often not in the database.

## Dreamcast: saves lost or the game won't close

Always leave a Dreamcast game from the emulator's own menu (**Menu**, then quit): Deadcast on the Brick Pro, Flycast on the Smart Pro. The memory-card saves are written only then. With Deadcast Mosaik's game menu is not available; with Flycast holding Menu opens it, but quit from Flycast's menu anyway. Holding power powers off.

## Sound on the wrong side

Fixed in 0.9.66. **Settings → Display and sound → Channel test** plays a sound on the left, then on the right, with the side lit up: if the sound comes from the other side, tell us.

## Menu stuck on loading, or music that stops

Menu music plays only from `Music/Menu` and is off by default (from 0.9.61). From 0.9.67, if it gets stuck the launcher restarts at once and writes `Arcade/Logs/musica-blocco.txt`. If the card does not answer after sleep, the console shows the window to restart (from 0.9.63).

## Need more detail

Logs are off by default. Turn them on in **Settings → Updates → Diagnostic log**, restart the console, reproduce the problem and look at the files in `Arcade/Logs`.

## I took the card out with the console on

From 0.9.114 the system runs from memory, so nothing breaks: a window says **Card removed** and counts down to turning off or sleeping (**Settings → System → Card removed**), with **Sleep now** and **Turn off now**. The LEDs blink red. Nothing is written while the card is out.

- **Put the same card back**: the console checks it and carries on where you were. A game pauses and resumes; a disc game (PlayStation, Sega CD, PC Engine CD) is saved and reopened at the same point; a Linux game or app closes and you go back to the menu.
- **A card that is only half in** counts as still out: push it in properly and the countdown stops.
- **A different card** makes the console restart, without writing anything on it.
- **Don't take the card out while the console sleeps**: a card changed on a computer and put back before waking may not be noticed. Turn the console off first, or use **Transfer files**.

What happened is written in `Arcade/Logs/scheda-tolta.txt`.
