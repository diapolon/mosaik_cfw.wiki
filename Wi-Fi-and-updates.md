## Connecting to Wi-Fi

1. Open **Settings → System → Wi-Fi**. Left and right turn Wi-Fi on and off.
2. Press **A** to see the networks and choose yours.
3. Type the password on the on-screen keyboard: **X** switches between uppercase, lowercase and symbols.

Networks are remembered. With Wi-Fi connected the time sets itself. After power-on the console connects in about 15 seconds: the Wi-Fi icon pulses until then.

## Updating the system

1. Connect the console to Wi-Fi.
2. Open **Settings → Updates → Update system**.
3. Press **A** to download. When the download has been checked, press **A** again to install. The console restarts when it's done.

**Battery** (Development channel for now): the download works at any charge, but below 30% the update installs only with the charger connected, because a power cut while files are being replaced is the risky moment. With the charger connected the console powers off at the end instead of restarting: turn it back on with the power button. Restarting while charging makes the TrimUI boot loader stop with a black screen ([#2](https://github.com/diapolon/mosaik_cfw/issues/2)).

> ROMs, saves and settings are left untouched. Every update is signed and checked before it is installed, and if a new system fails to start, the console tries to go back to the previous one by itself. This does not cover every failure: in the worst case, write the image to the card again.

## Update channel

**Settings → Updates → Update channel** lets you choose between **Stable** and **Development** (from version 0.9.4). Development receives test builds, which may have problems. Going back to Stable applies from the next stable version.
