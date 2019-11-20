Welcome to the Jorne keyboard hardware wiki!

Jorne is essentially [Corne keyboard](https://github.com/foostan/crkbd) with an extra key for brackets and international layouts.

## Disclaimer

_Like I said, you can go to the moon without a computer, so, you know, the thing we are talking about is 40% keyboard, which means only 40 keys. It's very hard to type Chinese, Japanse, Russian with 40% keyboard. It's like doubling your work. Yeah, you can. But if you need to type that two hours a day you gonna see a doctor within a month._ ([Xah Lee](https://youtu.be/7ix1l3GHVdY?t=2116))

## Firmware

Please read Jorne QMK firmware wiki: https://github.com/joric/qmk/wiki/jorne

## Hardware

All the latest gerbers and drawings are in the hardware repository: https://github.com/joric/jorne

## Bill of Materials

Use trackable shipping if it's the same seller, it's faster and more reliable than economy shipping.

* [128x32 White OLED](https://www.aliexpress.com/item/32798439084.html) $1.57 (need 2), [Pro Micros](https://www.aliexpress.com/item/32849563958.html) $3.20 (need 2), [1N4148](https://www.aliexpress.com/item/32346066945.html) (need 44), same seller
* [SK6812 3535 BL](https://www.aliexpress.com/item/32623583544.html) LEDs, you need 12 (6 per half for ambient), or 56 for RGB ($6.56 for 50 pcs)
* [TRRS sockets, PJ320A (20 pcs)](https://www.aliexpress.com/item/32368285821.html), $1.32
* [M2 screws](https://www.aliexpress.com/item/32950593680.html) (6mm 28 pcs), [M2 standoffs](https://www.aliexpress.com/item/32597776358.html) (6mm 14 pcs, 10mm 4 pcs), nainine shop

Use 6mm standoffs for the 3mm plate (8mm standoffs for the 1.5mm plate), 10mm for OLED.

### Optional

* [TRRS cable (angled, 15 cm)](https://www.aliexpress.com/item/32887579795.html), $1.59 (also works via 3-wire audio TRS cable, doesn't need TRRS)
* [1N5819 (SMD Shottky diodes, SOD-123)](https://www.aliexpress.com/item//32849879904.html) $0.86 for 100 pcs (0.5mm thinner than barrel diodes)
* [3.5mm pin headers](https://www.aliexpress.com/item/32888288845.html) to hotswap OLED and Pro Micros
* [Black 3m bumpons](https://www.aliexpress.com/item/32912066603.html), also [clear ones](https://www.aliexpress.com/item/32680543746.html) to make keyboard legs (height is 3mm)
* [DIP 3x6x4.3mm tactile push button (30 pcs)](https://www.aliexpress.com/item/32901277211.html), $0.56
* [M5 screws](https://www.aliexpress.com/item/32970872802.html) for tilting/tenting (need 30mm and 16mm), [m5 nuts](https://www.aliexpress.com/item/4000076297379.html), nainine shop
* [Chicago screws](https://www.aliexpress.com/item/4000014718800.html) (M5x10mm), if you're not using tilting/tenting but want to plug the holes.

## Pro Micro socketing

Pro Micro is prone to MicroUSB tearing off. I am using [3.5mm headers](https://www.aliexpress.com/item/32888288845.html) with thick pins. Also see:

* http://www.40percent.club/2018/03/sockets.html
* http://www.40percent.club/p/socketing-pro-micro.html

Also I've tried Japanese spring pin headers (no soldering), but they're expensive:

* https://yushakobo.jp/shop/a01mc-00/ (4 pcs cost $20 with shipping via zenmarket)

## PCB Manufacturers and laser cutting services

### [JLCPCB.com](https://jlcpcb.com)
*  $13.15 for 5x black Jorne Classic PCBs (152x92mm) including shipping and $5 shipping coupon (was $9.88 total in early 2019).

### [Elecrow](https://www.elecrow.com)

Cuts acrylic glass for cheap (ask techsupport@elecrow.com for a quote).

* Ordered 5 sets ([20x30cm](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai)) for $35 (including shipping) in 3mm black translucent acrylic
* 5 half-sets ([15x20cm](https://github.com/joric/crkbd/raw/jorne/dxf/jorne-tilted.dxf)) would probably cost ~$20 with shipping (they ship in multiple of 5)
* You use also try this form: https://www.elecrow.com/5pcs-acrylic-laser-cutting-service.html
* Elecrow cuts SS and other metals but expensive ([$125](https://i.imgur.com/1un6vrP.jpg) for 2 steel plates, [$90](https://i.imgur.com/nekHJft.jpg) for aluminum)
* Full Lily58 case (2 sets of plates) in black opaque acrylic (502) quoted $9 (plus $4 shipping)

Black 3mm translucent acrylic (color 2025) looks like this ([maybe use 4mm](https://i.imgur.com/mkYrKNo.png) for 3 layers):

![](https://i.imgur.com/rl9kyWJ.jpg)

### [AllPCB](https://www.allpcb.com/online_pcb_quote.html)

* Makes aluminum plates for cheap ([$1.7 a pcs](https://i.imgur.com/iHIoq3L.jpg) plus shippping). Read more about aluminum PCBs here: https://www.allpcb.com/pcb/aluminum_substrate.html
It's [the very same](https://i.imgur.com/wSkKd1G.jpg) material [keeb.io](https://keeb.io/) used in [nyquist plates](https://keeb.io/collections/cases-plates/products/stainless-steel-nyquist-plates).
They are NOT REVERSIBLE so you'd have to order a large sheet with both plates laying flat (they are 1.5mm raw aluminum on one side and 0.1mm dielectric layer with copper and mask on the other side).
* AllPCB also has a daughter company that cuts acrylic: https://www.jrpanel.com/panel/acrylicbuy/ but it's not cheap.

### [GDCTECH Store at Aliexpress](https://www.aliexpress.com/item/32966756953.html)
* Cuts 1.5mm carbon, $67 including shipping for 40x50cm sheet

### [Laserboost](https://laserboost.com)
* 40 EUR for steel and 60 EUR for aluminum for 12x35cm sheet (plus 14 EUR shipping)

### [Ponoko](https://make.ponoko.com)
*  quotes [tilting-tenting-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai)
(3mm clear acrylic) for [$14.85](https://github.com/joric/crkbd/raw/jorne/images/quote.png) (with free shipping to USA, **shipping to other countries starts from $65**, unfortunately). They have gray translucent acrylic in stock.
Mind that hotswap version needs 1.5mm plate or switches won't snap.

## Soldering

Please refer to [corne build guide](https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md) by foostan, it's about the same. Useful LED order picture from there (Jorne pinky LED is the last in the strip, would be number 28):

![](https://user-images.githubusercontent.com/736191/40731604-62cee61e-646c-11e8-865f-829a48fa6be0.png)

## Modification

In order to make your own Corne clone, you need to do the following:

* Fix "find segment with an endpoint" errors on Alt+3 (https://github.com/foostan/crkbd/pull/21)
* Fix the schematic (add extra key to the free row, extra LED to the strip)
* Press Ctrl+Q to update the PCB (uncheck "Delete extra footprints")
* Fix the 1.75u footprint for the autorouting (move pads a little bit apart)
* Export "Specctra DSN" file, run Freerouting, import Specctra session file
* Use "Create Corner" for the Zone Outlines, move corners to match the new outline
* Plot with "Use Protel filename extensions", drill with "PTH and NPTH in a single file"

Note I did not reroute the whole board, just autorouted a few new traces and it worked.

## Trackpoint

Moved to a separate article, [[Trackpoint]].

## Pictures

![](https://i.imgur.com/mUDNrDy.jpg)

![](https://i.imgur.com/Z33wqHx.jpg)

![](https://i.imgur.com/riiHjx8.jpg)

![](https://i.imgur.com/82Dx6WD.jpg)

![](https://i.imgur.com/MofjJuP.jpg)

More pictures: https://imgur.com/a/T2GXaLw

## TODO

* ALLPCB version with embedded trackpoint/trackball/nrfmicro daughter PCBs
* Extra mosfet circuit for cutting power off RGB LEDs and OLED screen
* Maybe use double-row (4x2) header for OLED (Pro Micro still has 4 unused GPIOs)
* Li-Po battery header
* Speaker header
* Larger mounting holes for Nylon standoffs (?)

## Archive

Moved to a separate article, [[Archive]].

## References

* https://github.com/joric/qmk/wiki/jorne (Jorne QMK firmware article)
* https://github.com/joric/qmk/wiki/crkbd_ble (nRFMicro firmware in progress)

