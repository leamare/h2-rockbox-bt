# Testing the clean H2 v2.4 build (Bluetooth, LCD, battery, settings persistence)

Clean RAM-test build for HiFi Walker H2 rev4 (stock V2.4, AXP2101, ILI9342C v2.4 panel). No diagnostic lines, no colored calibration overlays, no SD PMU logger, and no software framebuffer shift (`x=0, y=0` via normal `shadowfb` DMA).

Relative to branch `h2-bt-v24` (`2cbe5f08`):

- `bootloader/x1000/recovery.c`: standard recovery menu without temporary PMU/LCD debug lines.
- `firmware/target/mips/ingenic_x1000/lcd-x1000.c`: direct `shadowfb` transfer without `panelfb` shifting; panel keeps stock v2.4 init and full `CASET`/`RASET` window from `lcd-erosqnative.c`.
- `apps/settings.c`: on `EROS_QN`, `settings_save()` writes `config.cfg.new` immediately via `flush_config_block_callback()` instead of waiting for storage-idle. Long-press Power cuts battery via the PMIC without `clean_shutdown()`, so delayed saves were lost and theme/font reverted on next boot. On next startup Rockbox's normal `settings_load()` renames `config.cfg.new` over `config.cfg` (FAT rename supports overwrite).

Nothing is flashed to NAND for the RAM test. `jztool` device name is `erosq`.

```sh
# Power off completely (hold Power ~10s if needed), disconnect USB.
# Unpack rockbox.zip to the SD card by merging/overwriting, NOT deleting .rockbox (keep config.cfg).
# Hold Menu, connect USB, then run:
jztool erosq load bootloader.erosq
```

In recovery select **Rockbox** (PLAY). Verify:

1. Screen displays cleanly with `0;0` alignment and Bluetooth menu/settings are present.
2. Unplug USB and confirm the player keeps running on battery for at least 5 minutes.
3. Select the custom theme and font, wait a couple of seconds (or use a normal clean shutdown/reboot from Rockbox), then restart the player and confirm the theme and font are still active after reboot.
4. Note: cold power-on without `jztool` uses the bootloader currently installed in NAND, not the RAM-loaded test bootloader. NAND installation is intentionally not part of this test.
