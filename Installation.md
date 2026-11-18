Mosaik lives entirely on the microSD. The console's internal storage is left alone: remove the card and the original system starts again.

## 1. Write the image

1. Open the [latest release](https://github.com/diapolon/mosaik_cfw/releases/latest) and, under **Assets**, download **only** the image for your console. There's no need to decompress it.

   | Console | File to download |
   |---|---|
   | TrimUI Smart Pro | `mosaik-<version>-smartpro.img.gz` |
   | TrimUI Brick Pro | `mosaik-<version>-brickpro.img.gz` |

   **Check the file name: with the image of the other model the console won't start.** Nothing gets damaged: just write the right one.

   > **Ignore all the other files** in the release. `file-0`, `file-1`…, `update.txt`, `update.sig` and `store.cat` are for the console's Wi-Fi updater and Store, which download them by themselves. The `store-….zip` files are the emulators, only for a console without Wi-Fi, and they need `store.json` and `store.sig` next to them (step 4). The `.tar.gz` and `.tar.bz2` archives are source code, published for the open-source licenses.
2. Open [balenaEtcher](https://etcher.balena.io/), choose the file and the microSD, then start writing. Etcher checks the copy by itself.

> **Everything on the card is erased.** If your computer asks to format part of the card afterwards, say no.

## 2. First boot

1. Turn the console off, insert the card and turn it on.
2. The first time, the partition grows by itself to fill the card, up to 256 GB, so startup takes a little longer.
3. The launcher appears. From then on, about 5 seconds is enough.

## 3. Set the date and language

- Open the settings with **Start**.
- Language is under Appearance; date, time and time zone are under System.
- With Wi-Fi connected the time sets itself (**Settings → System → Automatic time**, on by default): see [Wi-Fi and updates](Wi-Fi-and-updates).

## 4. Install the emulators

A new card has no emulators. Connect the Wi-Fi (**Settings → System → Wi-Fi**): the console offers to open the **Store**, where you choose the emulators you need. See [Store](Store).

Without Wi-Fi, download from the release the `store-….zip` files of the emulators you want and copy them to the main folder of the card **together with `store.json` and `store.sig`** from the same release: they prove the packages are genuine, and without them a package is refused. At the next start the console offers to install them.

## 5. Copy your games

Turn the console off and connect the card to your computer: a drive called `MOSAIK` (`ARCADE` on cards installed before 0.9.6) appears. The [Loading games](Loading-games) guide explains where the files go.

## Writing the card again without losing anything

The quickest way: before writing, download a backup from the **Transfer files** page ([Backup and restore](Wi-Fi-and-updates#backup-and-restore)), with the games too if they fit; after writing, copy the backup zip to the main folder of the new card and the console offers to restore it at the first start. Then reinstall the emulators from the [Store](Store). By hand:

Some fixes live in the part of the card the console starts from and only arrive by writing a new image. In **Settings → Updates → About** the bottom line shows the **boot area** generation; when it is old, an orange notice appears.

1. Power off the console and connect the card to the computer.
2. From the `Arcade` folder copy to the computer: `Roms`, `Bios`, `Saves`, `Media`, `Music`, `Video`, `Bezels`, `Linux`, from `Dats` the file `arcadedb.tsv` and the `history` folder, and from `System` the files `settings.json`, `wifi.conf`, `favorites.txt`, `recent.txt`, `hidden.txt`, `stats.tsv`, `core-options.txt`, `fuso-orario.txt`, `temi.txt`, `avvio-gioco.txt`, `genre-custom.tsv`, `genre-groups.tsv` and the folders `collections`, `console` and `chiavi` (whichever are there).
3. Write the new image as in step 1, turn the console on until the menu appears and power it off.
4. Copy the saved folders and files back into `Arcade` on the card, replacing what is there. Don't copy back the rest of `System`: that is the new system.
5. Install the emulators again from the [Store](Store).

## Going back to the original system

Turn the console off and remove the card: the TrimUI system starts at the next power on, as before.
