## Connecting to Wi-Fi

1. Open **Settings → System → Wi-Fi**. Left and right turn Wi-Fi on and off.
2. Press **A** to see the networks and choose yours.
3. Type the password on the on-screen keyboard: **X** switches between uppercase, lowercase and symbols.

Networks are remembered. With Wi-Fi connected the time sets itself, once per power on (**Settings → System → Automatic time**, from 0.9.64). After power-on the console connects in about 15 seconds: the Wi-Fi icon pulses until then.

## Transferring files over Wi-Fi

You can copy files to and from the card without taking it out of the console.

![The Transfer files window on the console](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/transfer.png)

1. Connect the console to Wi-Fi and open **Settings → Card and data → Transfer files**. The window shows a QR code, an address and a PIN.
2. **From a phone:** scan the QR code with the camera. The page opens and you are already in.
3. **From a computer** on the same Wi-Fi network: open **http://mosaik.local** in the browser (write the `http://`) and type the PIN. If `mosaik.local` doesn't open, use the address with numbers shown just below it. Tick **Remember this browser** to skip the PIN next time.

![The transfer page in a browser](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/transfer-page.png)

From the page you can:
- **upload** ROMs, BIOS files, images, music, videos, Linux games, apps and themes, as single files or whole folders, also by dragging them onto the page (folders only from a computer);
- **download** any file, or a whole folder as a zip, for example all your saves or the logs;
- **create folders, rename and delete**.

You can write only in `Roms`, `Bios`, `Saves`, `Media`, `Music`, `Video`, `Linux`, `Apps`, `Bezels` and `Themes`. The rest of the system can only be downloaded, and the Wi-Fi passwords are never shown. A file appears on the card only when it has arrived complete: if the power goes off during an upload, the half-copied file is removed the next time you open the window. When you close the window, new games and images show up in the library right away.

The transfer stays on only while the window is open, and the PIN changes every time. **Forget browsers**, in the window, removes all remembered browsers.

## Backup and restore

On the transfer page, the **Backup** box in the main folder:

- **Download backup** saves one zip (`mosaik-backup-….zip`) with your saves, settings (also those of each console and theme), favorites, collections, play time, BIOS files and the bezels you added. It also lists the emulators, apps and themes installed from the Store, so they can come back after a restore. Tick the boxes to add the Wi-Fi networks (with their passwords: keep the zip private), **Also images, music and videos** (game images and the `Music` and `Video` folders) and **Also the games** (ROMs, Linux games and the apps you added yourself, with their size shown; only up to about 3.5 GB). Apps from the Store are not copied: they are downloaded again.
- **Restore backup** uploads a backup zip. The console lists its parts (saves, settings and lists, BIOS files, Wi-Fi networks, images, music and videos, games and apps) with the number of files, all ticked: untick what you don't want, for example to bring back only the saves. It then writes the files and restarts with the backup's settings. Before writing anything it checks the free space and every file of the zip: a damaged backup changes nothing.

A backup moves from a Smart Pro to a Brick Pro and back; the stick calibration stays with each console. You can also copy a backup zip to the main folder of the card, for example after writing a new one: at the next start (on a new card, right after choosing the language) the console asks whether to import it, once per file. Emulators are not in the backup, only their list: after a restore, once the Wi-Fi is connected, the console asks **Reinstall emulators and apps?** and downloads them all from the [Store](Store), one after the other (the ones that fail are offered again at the next start). This works with backups made with 0.9.29 or later; with older ones, install the emulators again from the Store. A backup without games reminds you to copy the ROMs again.

## Updating the system

1. Connect the console to Wi-Fi.
2. Open **Settings → Updates → Update system**.
3. Choose **Download**. When the download has been checked, choose **Install**. The console restarts when it's done.

**Battery:** the download works at any charge, but below 30% the update installs only with the charger connected, because a power cut while files are being replaced is the risky moment.

**Charger:** with the charger connected the console powers off at the end instead of restarting: turn it back on with the power button.

**Writing the card again:** a few changes, in the part of the card the console starts from, can't arrive over Wi-Fi. When one is worth having, the update window says so and the release notes explain what it is: [how to write the card again without losing anything](Installation#writing-the-card-again-without-losing-anything).

> ROMs, saves, settings and the emulators you installed are left untouched (emulators update from the [Store](Store)). Every update is signed and checked before it is installed. The replaced files are kept until the new system reaches the menu: if the power goes off while installing, or the new system fails to start three times, the console goes back to the previous version with all its files. This does not cover every failure: in the worst case, write the image to the card again.

## Update channel

**Settings → Updates → Update channel** lets you choose between **Stable** and **Development** (from version 0.9.4). Development receives test builds, which may have problems. Going back to Stable applies from the next stable version.
