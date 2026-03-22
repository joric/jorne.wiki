Jorne is officially suppored by ZMK, see https://zmk.dev/docs/hardware. I recommend [SuperMini](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-nrf52840) as a wireless controller.

* ZMK firmware wiki: https://github.com/joric/nrfmicro/wiki/Software
* QMK firmware wiki: https://github.com/joric/qmk/wiki/jorne

There is the official config for Jorne (clone the repo to rebuild and download artifacts, or get firmware.zip from releases):

* https://github.com/joric/jorne-zmk-config

**Upd.** Jorne firmware is a part of ZMK now, newest firmware is here: https://zmk.dev/docs/hardware

## Layouts

### Jorne

![jorne-layout](https://github.com/user-attachments/assets/a6488654-5ce8-4cc7-849a-fb941cb01917)

#### ZMK Shortcuts

RGBTOG currently toggles VCC as well (`CONFIG_ZMK_RGB_UNDERGLOW_EXT_POWER=y`). There's no sleep mode or lock shortcuts in ZMK just yet, sleep mode as automatic (15 minutes). 

* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>~</kbd> Turn RGB and OLED off (essentially turns off VCC, key matrix still works)
* <kbd>Raise</kbd> + <kbd>Lower</kbd> + <kbd>Shift</kbd> Reset Bluetooth bonds

See full keymaps here:

* https://github.com/zmkfirmware/zmk/blob/main/app/boards/shields/jorne/jorne.keymap
* https://github.com/joric/zmk/blob/jorne/app/boards/shields/jorne/jorne.keymap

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
