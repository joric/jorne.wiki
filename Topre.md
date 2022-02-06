**New!** There's an opensource Topre PCB for Helix, available at https://github.com/ginjake/ec_helix_build

## Corne ECWL

Topre-based Сrkbd clone entirely made by [sekigon-gonnoc](https://github.com/sekigon-gonnoc) (NOT foostan). (ECWL = Electro Capacitive + WireLess)

See https://www.reddit.com/r/MechanicalKeyboards/comments/lfomvh/my_first_electro_capacitive_keyboard

Here's the list:

* Corne ECWL PCBs: https://nogikes.booth.pm/items/2371017 (PCBs only, 12000 JPY a pair ~ $110)
* Pro Micro (or BLE Micro Pro if you want to try the Bluetooth option)
* NIZ EC Switches: https://www.nizkeyboard.com/collections/ornaments/products/2019-new-niz-ec-switch
* Silicon Domes: https://www.nizkeyboard.com/collections/ornaments/products/ec-silicone-domes-35g-45g-55g
* Springs (not sure they ship internationally): https://btoshop.jp/2020/09/25/adelcps

You can find the firmware here: https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/crkbd_ecwl

![](https://s2.booth.pm/9eb59d13-a644-4951-8279-08a5340df148/i/2371017/b3a830f6-bd7b-44a5-8d6f-64752af68114_base_resized.jpg)

### Switches

See https://aficionerds.com/en/blog/20210205_crkbd_ec/

_I would recommend the NIZ. The BTO switches have a large gap between the switch cover and the stem, making them very difficult to type, much more so than the switches on Gatetron’s cheapest model._

NIZ | BTO
---|---
![](https://i.imgur.com/KZEYs1l.jpg) | ![](https://i.imgur.com/o5LSW7y.jpg)

### Springs

A lot of issues with parts, you can buy NIZ switches here but no springs

* https://www.nizkeyboard.com/collections/ornaments/products/2019-new-niz-ec-switch ($40 for 100 pcs)

Japanese shops apparently sells complete switches:

* https://btoshop.jp/2020/09/25/adelcps

Author of Conundrum (November 2018, see https://geekhack.org/index.php?topic=97975.0):

_First of all, the springs - springs used in such designs aren't readily available, so they had to be designed and manufactured for this specific use case. I have already received some prototypes from the factory and - while they were a bit too stiff, something I have addressed in the 2nd revision - they did work correctly with "major brand's" electro-capacitive keyboard PCB. 2nd prototype batch is on the way._

### Build guide

* https://github.com/sekigon-gonnoc/CorneECWL

![](https://github.com/sekigon-gonnoc/CorneECWL/raw/main/img/img3.JPG)

![](https://github.com/sekigon-gonnoc/CorneECWL/raw/main/img/img2.JPG)

### Schematic

There's documentation in PDF that's pretty detailed you can build the keyboard pretty easily:

* https://nogikes.booth.pm/items/2373281

I uploaded files here so you don't need to create an account:

* https://github.com/joric/jorne/releases/download/v2.1/corne-ecwl-book.pdf
* https://github.com/joric/jorne/releases/download/v2.1/corne-ecwl-pcb.pdf
* https://github.com/joric/jorne/releases/download/v2.1/corne-ecwl-sch.pdf

Sensing scheme is very similar to HHKB, not sure why use dedicated multiplexer though.

Components are 74HC4051 multiplexer and LTC6255 operational amplifier, that's, basically, it.
Analog mulitiplexer seems unnecessary but it works as a final amplifier and evens out varying analog inputs from columns to a digital level.

![schematic](https://i.imgur.com/Z4VUR3p.jpg)

There's no kicad source but there is schematic and high-res drawings of the PCB so you can replicate it in like 15 minutes.

* https://github.com/joric/jorne/releases/download/v2.1/corne-ecwl-sch.pdf (schematic)
* https://github.com/joric/jorne/releases/download/v2.1/corne-ecwl-pcb.pdf (PCBs)

![](https://i.imgur.com/n9kcvWI.png)

## Firmware

Controller is either a regular Pro Micro (!) or BLE Micro Pro. Firmware is open source and available here:

* https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/crkbd_ecwl (Pro Micro)
* https://github.com/joric/qmk_firmware/tree/dev/crkbd_ecwl (my copy, just in case)
* https://github.com/sekigon-gonnoc/qmk_firmware/tree/dev/ble_micro_pro/keyboards/crkbd_ecwl (BLE Micro Pro)

## Donors

NIZ 108 ([NIZ x108 White](https://www.nizkeyboard.com/products/niz-2019-new-x108-electro-capactive-bluetooth-keyboard-non-rgb)) seems like a perfect candidate ($159 + $10 shipping, 108 switches, 45g is preferable):

![](https://i.imgur.com/StUbbSf.png)

## References

* https://www.reddit.com/r/MechanicalKeyboards/comments/lfomvh/my_first_electro_capacitive_keyboard/
* https://aficionerds.com/en/blog/20210205_crkbd_ec/
* https://github.com/tomsmalley/custom-topre-guide
* https://github.com/ginjake/ec_helix_build