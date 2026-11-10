## The console doesn't turn on with the card

Check that you wrote the image for your model: `smartpro` or `brickpro` in the file name. With the wrong one the console doesn't start, but nothing gets damaged: write the right image. Without the card the original system starts as usual.

## Black or red screen at startup

1. Hold the power button for 10-20 seconds.
2. Remove the card and look in the `Arcade/Logs` folder: if startup stopped with an error, `passi.txt` and a `dmesg` file describe what happened.
3. If the card is damaged, write the image again. Copy your saves to your computer first.

## A game won't start

- Since 0.9.7 the console tells you itself: when a game can't start, **Game diagnosis** says what's missing and where to copy it. You can also open it from the game details: press X, then choose **Game diagnosis**.
- Run **Verify ROMs** and open the game's details page: it shows what's missing, including a BIOS.
- Neo Geo games need `neogeo.zip` in `Arcade/Bios`.
- Console games: check that the file is in the right folder (`Roms/SNES` for Super Nintendo, `Roms/GBA` for GBA…) and, if zipped, that the zip contains one game.

## A game is slow or the audio crackles

- Try the **Performance** profile in Settings → Games.
- Some 3D arcade games are too heavy for these consoles or aren't supported by the included emulators.
- Try the same arcade ROM with the other emulator, if it's in both.

## Brick Pro: freezes and restarts while Wi-Fi starts

A few seconds after Wi-Fi turns on, a Brick Pro could freeze and restart by itself. The cause is in the TrimUI firmware ([details](https://github.com/diapolon/mosaik_cfw/issues/1)). The Development channel has a fix: while Wi-Fi starts the buttons don't respond for 2–3 seconds, then everything works as usual. With the stable version, turning Wi-Fi off in **Settings → System** avoids the freeze.

## Black screen after Restart or Power off while charging

With the charger connected, the power chip switched the console back on right after a restart or a power off, and the TrimUI boot loader stopped with a black screen: the power button did nothing, only volume down + power, then power, brought it back ([#2](https://github.com/diapolon/mosaik_cfw/issues/2)). From build 0.9.16 20261110.2211 in the Development channel the console powers off through the chip and turns on normally with the power button; a restart with the charger connected becomes a power off. With older versions, unplug the charger before restarting or powering off.

## The computer asks to format the card

Say no. The card contains boot partitions your computer can't read: that's normal. The one with your files is called `MOSAIK` (`ARCADE` on cards installed before 0.9.6).

## `FSCK0000.000` or `FSCK0000.REC` files on the card

- **`FSCK0000.000` files or folders inside your folders:** macOS sometimes gives two files in the same folder the same short (8.3) name, and after a forced power-off the card check renamed one of them. Since 0.9.16 the console finds and fixes these names when it starts. If you still find one, copy the affected game or files again from your computer.
- **`FSCK0000.REC` files in the main folder of the card:** pieces of data recovered by the card check after a forced power-off, not part of any game. You can delete them.

## Damaged files or odd errors after copying

Cheap cards and readers can damage files without reporting errors. Try another reader and, if the problem persists, another microSD.

## Covers won't download

Check that Wi-Fi is connected and that the date and time are right. Some lesser-known games may have no images.

## Need more detail

Logs are off by default. Turn them on in **Settings → Updates → Diagnostic log**, restart the console, reproduce the problem and look at the files in `Arcade/Logs`.
