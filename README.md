# My Lily58 build (dongle, ZMK Studio)

This is based on [MC Technology's zmk-config](https://github.com/mctechnology17/zmk-config). It holds the firmware configuration for my wireless Lily58 from PandaKB.

## What I changed and why

- **No OLED screens on the keyboard halves.** I originally built the board with an OLED on each half, but a soldering mishap damaged the OLED. I removed the screens and fitted a bigger battery.
- **Dongle.** A dongle acts as the central device, so the two halves use less power. The dongle connects to the computer over Bluetooth or USB.
- **Bluetooth profiles.** I switch between my work PC and my personal MacBook.
- **ZMK Studio.** I can change keycodes on the fly, similar to Vial.
- **Config edits.** I adjusted `lily58.conf` and the dongle overlay (`lily58_dongle_pro_micro.overlay`) for this setup.
- **Separate encoders.** Each half has a rotary encoder. The left encoder is sensor 0 (volume) and the right encoder is sensor 1 (display brightness), so each can have its own `sensor-bindings` in `config/lily58.keymap`.
- **Right half shield name.** The right half builds as `lily58_right_peripheral`, not `lily58_right`. ZMK's built-in shields take priority over same-named shields in this repo, so `lily58_right` would silently use ZMK's files and both encoders would report as sensor 0. The left half uses `lily58_left_peripheral` for the same reason.
- **Removed leftovers.** I deleted the Corne, Sofle and Aurora Sofle configs, the Xiao dongle files, `build_full.yaml` and the prebuilt `firmware/` folder from the original repo.

## Building

Push a change to this repo and GitHub Actions builds the firmware. Download the `.uf2` files from the Actions run and flash each half and the dongle: `lily58_left_peripheral.uf2`, `lily58_right.uf2` and `lily58_dongle.uf2`. The keymap lives on the dongle, so keymap-only changes need only the dongle reflashed.

## Credits
Based on [mctechnology17/zmk-config](https://github.com/mctechnology17/zmk-config). See that repo for its full documentation, including the other keyboards and dongle designs it supports.
