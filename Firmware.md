Jorne is officially suppored by ZMK, see https://zmk.dev/docs/hardware. I recommend [SuperMini](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-nrf52840) as a wireless controller.

* Jorne ZMK Firmware Wiki: https://github.com/joric/nrfmicro/wiki/Firmware
* Jorne QMK Firmware Wiki: https://github.com/joric/qmk/wiki/jorne


Download Jorne firmware for nRFMicro 1.3 [here](https://github.com/joric/jorne-zmk-config/releases), unzip the archive, press reset twice, upload uf2 file to the USB drive.

**Upd.** Jorne firmware is a part of ZMK now, newest firmware is here: https://zmk.dev/docs/hardware

#### Jorne Config

This is the latest ZMK for Jorne (clone the repo to rebuild and download artifacts, or get firmware.zip from releases):

* https://github.com/joric/jorne-zmk-config

Keymap editor (fork the repository above and use it on your fork):

* https://nickcoutsos.github.io/keymap-editor

#### Jorne branch

This is really outdated and includes patches that are already in the mainstream ZMK but you can peek RGB configuration here.

Direct links to the latest release with RGB sync (this is for nRFMicro 1.3+, double press reset and upload .uf2 to disk as usual):

* [jorne_left_nrfmicro_13_rgb.uf2](https://github.com/joric/zmk/releases/latest/download/jorne_left_nrfmicro_13_rgb.uf2) (left half, central)
* [jorne_right_nrfmicro_13_rgb.uf2](https://github.com/joric/zmk/releases/latest/download/jorne_right_nrfmicro_13_rgb.uf2) (right half, peripheral, won't work without central)

You may also need erasing the flash to reset bonds if nothing else helps:

* [erase_flash.uf2](https://github.com/joric/nrfmicro/releases/download/1.4/erase_flash.uf2)

Direct link to the releases section:

* https://github.com/joric/zmk/releases (sorry I'm not maintaining it too actively)

This firmware supports OLED screens, per-key RGB leds and VCC power saving.

* https://github.com/joric/zmk/tree/jorne (my base repository)

#### Jorne Patches

I had to merge a few patches into my base repository, some are already merged to upstream (follow zmk github)

* https://github.com/zmkfirmware/zmk/pull/675 adds delayed init after wakeup, fixes OLED and other issues (closed) 
* https://github.com/zmkfirmware/zmk/issues/288 autorepeat of multitap keys, e.g. shift + backspace (closed)
* https://github.com/zmkfirmware/zmk/pull/547 RGB is sometimes out of sync, this patch fixes that (merged locally)
* https://github.com/zmkfirmware/zmk/pull/516 ties RGB Underglow into sleep statuses
* https://github.com/zmkfirmware/zmk/pull/669 sets RGB min, max and start brightness

## Layouts

### Jorne

![jorne-layout](https://github.com/user-attachments/assets/a6488654-5ce8-4cc7-849a-fb941cb01917)

### Jian

* https://github.com/KGOH/Jian-Info
* https://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f
* https://t.me/devAlphaSierra/582

### Watchman

There's super cool jian-like layout for crkbd by Absolute Watchman, you can use it for the original Corne.

* https://github.com/aroum/Watchman-layouts

![42Хватит всем](https://github.com/joric/jorne/assets/852547/5af7bc5a-8bb4-459a-ad60-2f818cfab9a8)
<br>_42 keys are enough for everybody (https://github.com/aroum/Watchman-layouts)_

![](https://i.imgur.com/lEEkaxx.png)

Also see mini layouts for Ferris/A-Dux (34-key):

* https://github.com/manna-harbour/miryoku (36/34-key)
* https://github.com/ChuseCubr/mini-ryoku (34-key)
* https://github.com/aroum/keeper-layouts (34-key) by Watchman

### Mriya

* https://github.com/themaxbang/MRIYA
* https://raw.githubusercontent.com/themaxbang/mriya-zmk-config/refs/heads/master/images/mriya-keymap.png

![mriya-keymap](https://github.com/user-attachments/assets/4e3087b7-befc-4b68-9184-69dc34386047)

