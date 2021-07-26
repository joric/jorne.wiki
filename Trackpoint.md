Trackpoints are the best option if you need mouse control. Unlike joysticks they don't physically move, they reacts to pressure, they are much more precise than other controls and take less space than trackpads (miniature blackberry trackballs are the worst, they were made for navigating a grid). It's confirmed that Lenovo trackpoints work both at 5V and 3.3V (see [ZMK](https://github.com/joric/nrfmicro/wiki/ZMK#trackpoint) article).

**Contents**

- [Video](#video)
- [Alternatives](#alternatives)
- [Trackpoints](#trackpoints)
  * [Where to buy](#where-to-buy)
  * [T60/T400 Trackpoint](#t60-t400-trackpoint)
  * [T40/R40 Trackpoint](#t40-r40-trackpoint)
  * [R61 Trackpoint](#r61-trackpoint)
  * [Size comparison](#size-comparison)
  * [Firmware changes](#firmware-changes)
- [Other trackpoints](#other-trackpoints)
  * [Flexpoint module](#flexpoint-module)
  * [SK8707](#sk8707)
  * [Namando K9](#namando-k9)
  * [AS5013](#as5013)
- [Touchpads](#touchpads)
  * [PS/2 Touchpads](#ps-2-touchpads)
  * [MTCH6102-based](#mtch6102-based)
  * [MPR121-based](#mpr121-based)
- [Trackballs](#trackballs)
  * [PMW3360DM-T2QU](#pmw3360dm-t2qu)
- [Encoders](#encoders)
  * [EVQWGD001](#evqwgd001)
- [Wireless version](#wireless-version)
- [ARM support](#arm-support)
- [References](#references)

## Video

[![](http://img.youtube.com/vi/n0glg52_nSw/0.jpg)](https://youtu.be/n0glg52_nSw)

You only need 4 wires, so it can work as a drop-in module replacement for the OLED screen.

There are no mouse buttons/gestures on the Lenovo trackpoints (mouse button pins are input for PS/2), so just define left and right mouse buttons in your layout.


## Alternatives

The fundamental difference between trackpoints and joystics is that trackpoints are not physically moving, they react to pressure, that puts much less stress on your fingers.

Mind that trackpoints need a stable flat surface, tilted Corne case is especially prone to caving in.

Most of those blackberry trackballs and trackpads and PSP joysticks are not suitable as pointing devices, they either reqiure too much space or not precise enough.

* https://github.com/germ/gergo-trackball, https://youtu.be/Q4Fka2BuQ8c (Blackberry trackball)
* https://github.com/vlukash/corne-trackpad, https://youtu.be/eY_9cieYMEQ (Blackberry trackpad)
* https://hackaday.io/project/167075-thumbmouse/log/166999-of-trackballs-and-trackpads
* https://github.com/ploopyco/mouse (3d printed trackball, uses [PMW3360DM-T2QU](https://www.aliexpress.com/wholesale?catId=0&SearchText=PMW3360DM-T2QU) sensor)

Miniature blackberry trackballs are the worst. [Germ | gboards.ca](https://discord.com/channels/190327149696253952/279347443361906689/631363216190210069): _due to how the rollers are set up, diagonal motion is a bad time. (Remember this thing was for navigating a grid)._

![](https://i.imgur.com/yVH0Zcf.jpg)

## Trackpoints

* https://deskthority.net/wiki/TrackPoint_Hardware (Deskthority wiki)
* T400 deskthority thread: https://deskthority.net/viewtopic.php?f=7&t=7678
* X60 geekhack thread: https://geekhack.org/index.php?topic=8971
* QMK: https://github.com/qmk/qmk_firmware/tree/master/keyboards/handwired/trackpoint
* QMK Trackpoint Tutorial: https://github.com/alonswartz/trackpoint

### Where to buy

* T60/T400 keyboard ($10.32) https://www.aliexpress.com/item/32839727211.html * got that one
* T60/T400 keyboard ($9.50) https://www.aliexpress.com/item/4000195293270.html
* X60/X61 keyboard ($9.50) https://www.aliexpress.com/item/4000195935613.html
* X100 keyboard ($9.80) https://www.aliexpress.com/item/4000195477827.html
* T40 keyboard ($17.99) https://www.aliexpress.com/item/32827348727.html * smaller size

### T60/T400 Trackpoint

![t60](https://i.imgur.com/SoFCdMr.jpg)

The 2.2 uF capacitor can be replaced with larger capacity (10 uF) if needed, it doesn't really matter. The 2.2 uF capacitor and 100K resistor circuit is for resetting the board on power on (you need fewer pins this way). It's 5V but 3.3V works too.

### T40/R40 Trackpoint

You can buy T40/R40 trackpoint, it's smaller than T60/T400, but more expensive. The pinout is compatible.

![t40](https://i.imgur.com/SlLxLln.jpg)

### R61 Trackpoint

* [Stay on Track and get to the Point!](https://www.reddit.com/r/MechanicalKeyboards/comments/ifolwm/stay_on_track_and_get_to_the_point)
* https://github.com/manna-harbour/crkbd/tree/master/trackpoint

Note that R61 comes in 2 parts naturally (T60 trackpoint is easier to get but it needs to be cut in half, this one is already split):

![](https://i.imgur.com/XH3UUA5.jpg)

* See related GitHub project: https://github.com/manna-harbour/crkbd/tree/master/trackpoint

_This trackpoint module can be found in thinkpad keyboard model number MW-89US, but only some parts numbers (including 39T7148 and 42T3241) and not others (including 39T0928), so check the parts number with the seller before purchase._

![](https://i.imgur.com/navZof5.png)

E.g. this one looks like the proper model, 42T3241 (note the 4 black fasteners on the trackpoint). 

* https://www.aliexpress.com/item/32811098315.html (42T3241, $28.03)

You can try other ones with 4 fasteners, at your own risk, I haven't tried them:

* https://www.aliexpress.com/item/32918489415.html (42T3127, $14)
* https://www.aliexpress.com/item/33019028452.html (42T3241, $15)

R61 is used like this, Doesn't stick out when folded under the OLED protector piece.

back | front
---|---
![](https://i.imgur.com/B8Uqwkc.jpg) | ![](https://i.imgur.com/nkJFzMM.jpg)
![](https://i.imgur.com/eJHpBDP.jpg) | ![](https://i.imgur.com/SQWri8d.jpg)

* Album about R61: https://photos.app.goo.gl/6eYa4L8kt3tQWYUj7

### Size comparison

![t60 vs t40](https://i.imgur.com/GFtlBgz.png)

T40 trackpoint is about 26x37mm, T400 trackpoint is 30x30 mm.
T60 might be even better because it can be cut in half to the size of Pro Micro.

You may also try cutting T400 in half, there's no vital traces on the back side, it's the cheapest option (desolder the knob first):

![](https://i.imgur.com/37y6uub.jpg)

### Firmware changes

I only was able to run busywait mode, interrupt mode didn't work for some reason.
There's an interrupt version here: https://github.com/okke-formsma/qmk_firmware/tree/master/keyboards/handwired/test but it uses pd2 and pd3 pins that are reserved for LEDs and TRRS connection on Corne and the matrix scan frequency is still only 100 (same as busywait).

Busywait version:

rules.mk:
```conf
PS2_MOUSE_ENABLE = yes
PS2_USE_BUSYWAIT = yes
```

config.h:
```cpp
//#define SSD1306OLED // no display (in favor of trackpoint)

#ifdef PS2_USE_BUSYWAIT
#   define PS2_CLOCK_PORT  PORTD
#   define PS2_CLOCK_PIN   PIND
#   define PS2_CLOCK_DDR   DDRD
#   define PS2_CLOCK_BIT   0
#   define PS2_DATA_PORT   PORTD
#   define PS2_DATA_PIN    PIND
#   define PS2_DATA_DDR    DDRD
#   define PS2_DATA_BIT    1
#endif

#define PS2_MOUSE_INVERT_Y
#define PS2_MOUSE_SWAP_XY //needs patched ps2_mouse.c
```

ps2_mouse.c:
```cpp
static inline void ps2_mouse_convert_report_to_hid(report_mouse_t *mouse_report) {
...
#ifdef PS2_MOUSE_SWAP_XY
    uint8_t tmp = mouse_report->x;
    mouse_report->x = mouse_report->y;
    mouse_report->y = tmp;
#endif
}
```

![](https://i.imgur.com/O1XTOhJ.jpg)

## Other trackpoints

There are also other modules you can buy in bulks. They don't look much smaller or cheaper or easier to get than thinkpad modules.

### Flexpoint module
Aka Yoda trackpoint module. Sells for $9-$10.

* https://drop.com/buy/tex-trackpoint-module
* https://www.alibaba.com/product-detail/FlexPoint-TM-3-Axis-PS-2_50005591643.html

![](https://sc02.alicdn.com/kf/HTB1syPjMVXXXXcEXVXXq6xXFXXXe.jpg_350x350.jpg)

### SK8707

Module similar to TEX yoda, groupbuy was here:

* https://www.reddit.com/r/MechanicalKeyboards/comments/lbjbwa/interest_check_trackpoint_module_sk8707_group_buy/

![](https://preview.redd.it/lxrolq8t48f61.jpg?width=375&auto=webp&s=1102e8115faf231ca3b9277651a41a1e45a1e3a8)

### Namando K9

Sells for $10 in small batches, $7 in bulks.

* https://www.alibaba.com/product-detail/Wireless-Keyboard-and-Mouse-Combo-Full_62316146523.html

![](https://sc01.alicdn.com/kf/H96083b64bd5340628b6c94f7f6a12b3dW.jpg)

### AS5013

* https://ams.com/as5013adapterboard

The AS5013 Adapter Board allows an easy and fast evaluation of the AS5013 contactless miniature joystick. By moving the EasyPoint module on the front side of the board it is possible to check the functionality of the AS5013. To connect the AS5013 on the adapter board to a microcontroller the single row 2.54mm 8-pin header is used. The adapter board can be easily connected to an existing application.

* https://youtu.be/CYoGwlWlGyo The waterproof EasyPoint™ presented by austriamicrosystems

![](https://cdnamscom.azureedge.net/o/imageoptim/resize/documents/20143/36005/AS5013_IM000186_1-00.png)

## Touchpads

### PS/2 Touchpads

You can try PS/2 touchpad, should work with the same hardware driver as all the PS/2 lenovo trackpoints:

* https://ergonomictouchpad.com/mini_touchpad.php

![](https://ergonomictouchpad.com/images/buy_ps2_mini.jpg)

### MTCH6102-based

You can try making your own touchpad, even build it into the keyboard's pcb, see:

* https://github.com/sekigon-gonnoc/mtch6102_breakout

![](https://i.imgur.com/Plr5qO8.jpg)

### MPR121-based

You can also try MPR121 sensors from aliexpress organize them into a grid. they are special touchpads sensors but it would need software support for interpolation. I got 4 breakout boards $0.64 a pcs haven't tested yet. Those sensors have 12 active channels that you can use for 5x7 or 6x6 or 10x2 grid.

* https://www.aliexpress.com/item/32958216712.html

![](https://ae01.alicdn.com/kf/HTB1XvVKX6LuK1Rjy0Fhq6xpdFXaJ/MPR121-Breakout-v12-Proximity-Capacitive-Touch-Sensor-Controller-Keyboard-Development-Board.jpg)

![](https://i.imgur.com/9H5cdyA.png)

## Trackballs

### PMW3360DM-T2QU

#### Ploopy mouse

* [Ploopy mouse](https://github.com/ploopyco/classic-trackball/wiki/1.-Introduction))

![image](https://camo.githubusercontent.com/81a73caaa00ee4a90f7ef08c9e304c641538d713a08efec719217a1526f86392/68747470733a2f2f6c68332e676f6f676c6575736572636f6e74656e742e636f6d2f6d686c624d784761345a4438424754736d467a2d516f5863345039722d675261495a7656307452466145424356584e3551506b63637641754e434c784f4d7462697441794e6e5278496969577957676a2d426e5432776c47674846325051746a4d524d50727647396d4979514143783462477a6d712d4475724857753263737365764274575778756e2d626942764e78585f4b50546a73326542476b796e4834524a37383674714c39557248645a564e367275794d376f4d7946757178303450527a306d7873426a454d6e59436b6359746766735531522d4c584a587a6262484b43704766546258524f653179465a5f6c67705376494843615f4734625a6242592d6b6956487348557057513736536139576456537a4c305a724f704a566c6a6f4e5a6b384c514632484a312d34723635766c746738667a4a752d526134304b766a46306f726a3264644b667658735775626b4779347173634f314753624935384330775148682d4359712d7a347a557276564f5a657672545743384b70754979684e30376c50364552796b41423750767762675353555276625936506e78535264503976676e6e50595842626f766d757750576459574b796369444569456a42522d4d4233584d7a54336d495f4356565f365962564d32735370704e4135727941364a5453587a504a5774502d6768786b4f347a36485969504b4d6634483471527866574c7730397a424b5532446543797276673071776c4b6854652d466f645332645768725972787531486c70744d37763735667a30517052375f43446a625844416851656f5067516171525f4a46686166457a426b514a54547475785f6a3865397a707a48656b6f79565f71466c6b6d445638365a67495f4a754275524f2d4c65643053487372373341465f7873617a6a684c37776359756c524d784a4738732d33456c35376b65486e31517935544177485a645737326946797769745a5845707a6a53774c474d5f58466b3164537a5a4e6b6a54426c52523470664e6b5564764e79554d70444c6a6939733d77313435342d683936392d6e6f)

#### Keyball46

Injection molded Trackball by [Yowkees](https://mobile.twitter.com/Yowkees/status/1392433010054602756) (breakout PCB is closed source, needs special keyboard, uses [PMW3360DM-T2QU](https://www.aliexpress.com/af/PMW3360DM%25252dT2QU.html) sensor, same as in Ploopy mouse:

* https://github.com/Yowkees/keyball/blob/main/keyball46/doc/rev1/buildguide_jp.md

![image](https://user-images.githubusercontent.com/852547/123711276-a973f480-d889-11eb-945b-babc024f31fe.png)

## Encoders

### EVQWGD001

Panasonic barrel encoder, EVQWGD001, pretty popular lately, sells on Aliexpres:

* https://www.aliexpress.com/item/32990950196.html

Examples:

* https://kbd.news/A-low-profile-portable-BLE-design-564.html

![](https://kbd.news/pic/2021/24/564.jpg)

* https://kbd.news/Rollow-with-thumb-encoders-627.html

![](https://kbd.news/pic/2021/26/627.jpg)

## Wireless version

I don't know of wireless implementation so far. It's probably possible with standard Pro Micro and UART wireless module but haven't been done on nRF52840-based keyboards just yet. I'll post updates here:

* https://github.com/joric/nrfmicro/wiki/ZMK#trackpoint

## ARM support

PS/2 only works on AVR's at the moment, see https://github.com/joric/jorne/issues/1

_Just checked it ends with /protocol/ps2_mouse.c:19:19: fatal error: avr/io.h: No such file or directory. nRF52 is ARM, not AVR, needs patching tmk_core/ps2_mouse.c. there are also ps2_io_avr.c and ps2_io_mbed.c the latter isn't used anywhere in the build files. So yeah you'd need some time and elbow grease to port it to ARM. I'm not interested just yet._

* https://www.reddit.com/r/olkb/comments/bteu7b/ps2_mouse_with_teensy_and_echibios/
* https://github.com/qmk/qmk_firmware/issues/5218 (Proton C when using PS2_MOUSE_ENABLE)
* https://github.com/pelrun/qmk_firmware/tree/ps2-port (PS/2 ARM port, from issue 5218)
* https://github.com/qmk/qmk_firmware/pull/6490 (someone got the bulk of the work done)
* https://github.com/JohSchneider/yamsek.qmk_firmware/blob/33f99188f62d5aabea04dc9ddbf3188c1cf49d4d/docs/feature_ps2_mouse.md

## References

* https://github.com/alonswartz/trackpoint lenovo trackpoint with labret cheek piercing as a stick
* https://deskthority.net/wiki/TrackPoint_Hardware
* https://martin-prochnow.de/projects/thinkpad_keyboard (Lenovo Thinkpad T420)
* https://vlukash.com/2019/01/15/trackpad-in-keycap-corne-crkbd-keyboard/ (trackpad)
* https://github.com/germ/gergo-trackball (gballin, blackberry trackball)
* https://yskoht.hatenablog.com/entry/2018/05/01/011027 (helix mod with analog joystick)
* https://hackaday.io/project/167075-thumbmouse/log/166999-of-trackballs-and-trackpad
* https://www.instructables.com/Make-a-ThinkPad-keyboard-USB-adapter-with-Arduino