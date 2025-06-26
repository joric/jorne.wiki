Topre is an analog switch. There are also HE (Hall Effect) and Optical switches-based open-source projects:

* https://github.com/Maka8295/Lucca-58HE (HE)
* https://github.com/geoffder/dometyl-keyboard (HE)
* https://github.com/Dachtire/fercus (Optical)

## Corne EC Revival

New! There's an open-source Corne version made in KiCad:

* https://github.com/Cipulot/CorneECRevival

![corne_hold](https://user-images.githubusercontent.com/852547/166561905-d261ea2c-db41-4e65-8a37-5ee66836a501.jpg)

## Topre Helix

**New!** There's an opensource Topre PCB for Helix, https://github.com/ginjake/ec_helix_build that kind of works (need straight plate and more attachment points). Supports Realforce, NIZ, HHKB switches. Has full building manual (in Japanese).

a|b|c|d
--|--|--|--
![photo_2022-02-06_23-44-06](https://user-images.githubusercontent.com/852547/152696442-29dba8d0-581b-422b-86b4-b115634ddcf7.jpg)|![photo_2022-02-06_23-44-13](https://user-images.githubusercontent.com/852547/152696444-7bf3b7f4-ff73-473a-ae62-65458bad091b.jpg)|![photo_2022-02-06_23-44-16](https://user-images.githubusercontent.com/852547/152696447-5ec063fb-7e5c-4c5c-99c4-9ea594e83421.jpg)|![photo_2022-02-06_23-44-19](https://user-images.githubusercontent.com/852547/152696450-81a85f68-c977-44b7-aa00-16cf77b4ba0d.jpg)
![photo_2022-02-06_23-44-23](https://user-images.githubusercontent.com/852547/152696453-b9902d03-a9d9-48cc-8139-67a39ee49ea8.jpg)|![photo_2022-02-06_23-44-26](https://user-images.githubusercontent.com/852547/152696454-654a3852-ce91-45eb-8555-253586ee6315.jpg)|![photo_2022-02-06_23-44-30](https://user-images.githubusercontent.com/852547/152696457-f29c2d8e-3006-4946-a0b0-74afc3e06e77.jpg)|![photo_2022-02-06_23-44-32](https://user-images.githubusercontent.com/852547/152696458-2eacbd8b-7dc1-42ce-aaac-c50a469519f4.jpg)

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

## Switches

"Tecsee Gel Pad Noise Reduction Free Setting Pre-travel Electro-capacitive (EC) 2-in-1 Mechanical Keyboard Magnetic Mute Switches"

* https://aliexpress.ru/item/1005008848937676.html

Got to check them out but they look like Topre in MX switch case

![Sb61073c74dc844a791e503d55017671fH jpg_640x640](https://github.com/user-attachments/assets/5a3aad29-c99f-47ee-b7d9-cc3ada106632)


## References

* https://www.reddit.com/r/MechanicalKeyboards/comments/lfomvh/my_first_electro_capacitive_keyboard/
* https://aficionerds.com/en/blog/20210205_crkbd_ec/
* https://github.com/tomsmalley/custom-topre-guide
* https://github.com/ginjake/ec_helix_build