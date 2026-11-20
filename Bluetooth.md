From 0.9.88 Mosaik connects **Bluetooth headphones and speakers**, on the Smart Pro and on the Brick Pro. Controllers can be paired too, but nobody has tried one yet: they are marked experimental.

## Pairing headphones or a speaker

1. Open **Settings → System → Bluetooth** and turn it on (it is off at first). The Bluetooth symbol appears at the top, next to Wi-Fi; it pulses while Bluetooth starts.
2. Open **Bluetooth devices**. Your paired devices are at the top.
3. Put the headphones in **pairing mode** (usually the light flashes) and press **Y**: the search lasts 30 seconds and the devices appear while it goes on.
4. Choose your headphones and press **A**: the console pairs and connects them. Connected devices are yellow, the others grey.

**A** connects or disconnects a paired device, **X** forgets it (it will need pairing again). The quick panel (**Menu**) has a **Bluetooth** tile that turns it on and off and shows the connected device.

Pairings are kept on the card (also when you update the system) and the console uses the same Bluetooth address every time, even with a new card: the last headphones reconnect by themselves at power-on (about 20 seconds after) and after sleep, if they are on.

## Sound and volume

With headphones or a speaker connected **all the sound goes to them**: menu, menu music and games. When they are turned off or disconnected, the sound goes back to the speaker by itself.

Headphones have **their own volume**, remembered: the volume keys, the quick panel and the game menu change the volume of the output in use, shown by the icon next to **Volume** (speaker, headphones or Bluetooth speaker).

## Good to know

- Bluetooth audio arrives **150-250 ms late**: in fast games you may notice it.
- Linux games, standalone emulators (Nintendo 64, Dreamcast, PSP), the **Music player** and **Video** move to the headphones only when they are started again.
- Wi-Fi and Bluetooth share the same chip: with music in the headphones, downloads over Wi-Fi can be slower.
- Bluetooth uses some battery: turn it off when you don't need it.
- If something does not work, `Arcade/Logs/bluetooth.log` on the card says what happened.

## Security

The console runs the Linux kernel of the TrimUI firmware (4.9.191), which still has the Bluetooth flaws found in 2020 ("BleedingTooth"). Mosaik cannot change that kernel: it belongs to the firmware. While Bluetooth is on, someone nearby with the right tools could at least crash the console (it freezes or restarts). Nobody has shown more than that on these consoles, but it can't be ruled out.

What Mosaik does about it:

- Bluetooth is **off** until you turn it on.
- From 0.9.99, with **no paired device** the console does not accept incoming Bluetooth connections at all: pairing always starts from the console. With paired headphones it accepts them again, because many headphones reconnect by themselves when they are turned on.

What you can do: **turn Bluetooth off when you don't use it**, especially in crowded places, and forget the devices you no longer use (**X** in Bluetooth devices).
