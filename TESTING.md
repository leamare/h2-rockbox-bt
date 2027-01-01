# Testing the H2 v2.4 battery-power build

This build is for a HiFi Walker H2 with hardware revision 4 (stock firmware v2.4, PMU AXP2101). The change is in `power_init()` for the AXP2101, which runs in **both** the bootloader and Rockbox. A Rockbox-only zip is not enough if the installed bootloader still leaves the AXP2101 TS pin unconfigured: the player can die on battery before Rockbox starts. Play+Power uses that same bootloader path.

Do **not** flash anything for this test. Load the bootloader into RAM with jztool.

## What you need

- The player, charged, with the SD card that already has a `.rockbox` folder
- `jztool` and a USB cable
- Artifacts from the GitHub Actions run on this branch:
  - `bootloader.erosq`
  - `rockbox.zip`

## Load into RAM

1. Unpack `rockbox.zip` onto the SD card, replacing `.rockbox`. Leave the currently installed bootloader on the player.
2. Power the player off. Insert the SD card.
3. Hold the key that puts the X1000 into USB boot (Menu on this family) and connect USB.
4. Load the new bootloader into RAM only:

   ```sh
   jztool erosqnative load bootloader.erosq
   ```

   The installed bootloader in NAND is not overwritten. The next cold boot without jztool still uses the old bootloader.

5. The RAM bootloader should start Rockbox from the SD card. Confirm the screen is the right way round and the player is usable.

## What to observe

### Unplug USB after boot

With Rockbox running from the RAM-loaded bootloader, unplug the USB cable.

- **Pass:** the player stays on, the screen stays lit, and the buttons still work. Open **System > Debug > Battery** (or the AXP debug screen) and confirm a normal battery voltage, not 0 mV.
- **Fail:** the player turns off as soon as USB is removed.

Leave it unplugged for at least a minute, including with the backlight on, so a delayed shutdown is not missed.

### Power-on from off

A cold start on battery, with no cable, still uses the bootloader stored in NAND. This RAM test cannot replace that bootloader. The TS register write is already in the RAM bootloader from the previous build; if that bootloader was only loaded with jztool, a later press of Power with the cable unplugged does not run it.

After the unplug test:

1. Shut the player down from the Rockbox menu, or hold Power until it turns off.
2. Unplug USB if it is still connected.
3. Press Power only.

- If the RAM-loaded bootloader was the one that kept the battery path alive, this cold start can still fail until a bootloader with the same fix is installed. That install is a separate, later step and is not part of this safe test.
- If the player turns on from battery with no cable, note that. If it stays dark, note that too, and whether the USB unplug test passed.

Also try Play+Power with no cable only after the unplug test, and only as an observation. Original firmware lives in NAND; the RAM bootloader is gone after power-off, so this again uses the installed bootloader.

## If the unplug test fails

Stop. Do not flash the new bootloader. Report whether Rockbox stayed up while USB was connected, and whether the AXP debug screen showed V_bat, V_bus, and V_sys.
