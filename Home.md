Welcome to the Jorne keyboard hardware wiki!

Jorne is essentially [Corne keyboard](https://github.com/foostan/crkbd) with an extra key for brackets and international layouts.

## Disclaimer

_Like I said, you can go to the moon without a computer, so, you know, the thing we are talking about is 40% keyboard, which means only 40 keys. It's very hard to type Chinese, Japanse, Russian with 40% keyboard. It's like doubling your work. Yeah, you can. But if you need to type that two hours a day you gonna see a doctor within a month._ ([Xah Lee](https://youtu.be/7ix1l3GHVdY?t=2116))

[![](https://i.imgur.com/6powZ1H.jpg)](http://xahlee.info/kbd/corne_jorne_keyboard.html)

Also check out [nRFMicro wiki](http://github.com/joric/nrfmicro/wiki) about a wireless controller I'm working on.

## TL;DR

Download PCB gerbers here: [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) Upload to JLCPCB here: https://cart.jlcpcb.com/quote (select 5 pcs, black mask, do not change anything else). Pay whatever they ask for it. Read this wiki for two weeks. Get your PCBs in the mail. 

**If you break extra keys off you get 100% original Corne** (it can use Corne cases from [littlekeyboards](https://www.littlekeyboards.com/collections/corne-cases), [keyhive](https://keyhive.xyz/corne) or [beekeeb](https://shop.beekeeb.com/product-category/case-plate/)). It's also fully firmware-compatible with the original Crkbd (the extra key is on the thumb row so it doesn't change the matrix).

**Contents**
- [Firmware](#firmware)
- [Hardware](#hardware)
- [Archive](#archive)
- [Testimonials](#testimonials)
- [Build guide](#build-guide)
- [Bill of Materials](#bill-of-materials)
  * [Required](#required)
  * [Optional (sockets, etc)](#optional-sockets-etc)
  * [Optional (RGB LEDs)](#optional-rgb-leds)
  * [Optional (standoffs and screws)](#optional-standoffs-and-screws)
- [PCB Manufacturers and laser cutting services](#pcb-manufacturers-and-laser-cutting-services)
  * [JLCPCB](#jlcpcb)
  * [Elecrow](#elecrow)
  * [AllPCB](#allpcb)
  * [GDCTECH](#gdctech)
  * [Ponoko](#ponoko)
  * [Laserboost](#laserboost)
  * [Bestcreating](#bestcreating)
- [3D Printing](#3d-printing)
- [Alternative layouts](#alternative-layouts)
- [Keycaps](#keycaps)
- [Switches](#switches)
- [Tenting](#tenting)
- [Hall of fame](#hall-of-fame)
- [Equipment](#equipment)
- [References](#references)


## Firmware

Precompiled binaries, RGB shortcuts and key placement are in the QMK firmware wiki:
* https://github.com/joric/qmk/wiki/jorne (wired, uses Pro Micro)
* https://github.com/joric/qmk/wiki/jorne_ble (wireless, uses [nRFMicro](http://github.com/joric/nrfmicro/wiki))

## Hardware

All the latest gerbers (Kicad) and drawings (Inkscape-made dxf's) are in the hardware repository:
* https://github.com/joric/jorne

## Archive

Steel plates and other files moved to a separate article, [[Archive]]. Also see [[Trackpoint]] and [[Status]] articles.

## Testimonials

* http://xahlee.info/kbd/corne_jorne_keyboard.html
* https://github.com/BenRoe/awesome-mechanical-keyboard
* https://habr.com/ru/post/526338/

## Build guide

See Corne (Helidox) build guides (the PCB is the same, except pinky key that can be snapped off).

* https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md
* https://thomasbaart.nl/2018/11/26/corne-keyboard-helidox-build-log

TL;DR: **soldering is ASYMMETRICAL**. One of the pro micros is shifted one row of pins closer towards the edge.

![assymetry](https://i.imgur.com/dPgi6EE.jpg)

Remember, desoldering is much harder than soldering, so think twice before you solder something!

[![](https://preview.redd.it/l7c9dtzs75d61.jpg?width=640&auto=webp&s=e185f484b3ce8a530482d02943e4e5d9b2ee0375)](https://www.reddit.com/r/MechanicalKeyboards/comments/l3jy5m/recent_experience/)

## Bill of Materials

Saver shipping gets combined with Standard shipping now, so use Saver shipping where possible.

### Required

* [Pro Micros](https://www.aliexpress.com/item/32849563958.html) (33x18mm, black ones are better, stronger USB connector) $3.20 (need 2)
* [LL4148](https://www.aliexpress.com/item/32346066945.html) or [1N5819 SOD-123](https://www.aliexpress.com/item/32849879904.html) diodes (100 pcs, need 44)
* [White OLED screens, 128x32](https://www.aliexpress.com/item/32798439084.html), $1.57 (need 2)
* [TRRS sockets, PJ320A](https://www.aliexpress.com/item/32368285821.html), $1.32 (20 pcs, need 2)
* [DIP 3x6x4.3mm tactile button](https://www.aliexpress.com/item/4000209910403.html), $0.74 (30 pcs, need 2)
* [TRRS cable](https://www.aliexpress.com/item/32887579795.html) ($1.59, 15 cm) or [another TRRS cable](https://www.aliexpress.com/item/4000104350398.html) ($0.58, 30 cm) or any 3-pin TRS audio cable

### Optional (sockets, etc)

* [3.5mm pin headers](https://www.aliexpress.com/item/32899635835.html) (5 pcs) to hotswap OLEDs and Pro Micros. Also [10 pcs lot](https://www.aliexpress.com/item/32888288845.html) (cheaper).
* [Kailh hotswap sockets](https://www.aliexpress.com/item/32903471019.html) for the hotswap version ($0.10 a pcs, need 44), [another ones](https://www.aliexpress.com/item/4000256333615.html) (cheaper)
* [Black 3m bumpons](https://www.aliexpress.com/item/32912066603.html) for legs, also [clear ones](https://www.aliexpress.com/item/32680543746.html) (3mm height), use Saver for combined shipping

Read more about Pro Micro socketing in the [nRFMicro wiki](https://github.com/joric/nrfmicro/wiki) (in the [Sockets](https://github.com/joric/nrfmicro/wiki/Sockets) article).


### Optional (RGB LEDs)

Jorne V2.1 (Recommended! Symmetrical reversible PCBs are much cheaper than 2 different PCBs for V3).

* [SK6812 3535 BL](https://www.aliexpress.com/item/32623583544.html) 3.5mm LEDs, 12 (6 per half) for ambient, 56 for full RGB ($9.74 for 100 pcs)

Jorne V3-only (version with [2 different PCBs](https://www.littlekeyboards.com/collections/new-products/products/corne-mx-hotswap-pcb-kit-v3), left and right, laid out on a large sheet). 

* [SK6812MINI-E](https://www.aliexpress.com/item/4000475685852.html) Reverse-mount LEDs for switches, need 44 (Jorne V3 only)
* [WS2812B](https://www.aliexpress.com/item/32623583544.html) large 5mm LEDs for ambient, need 12 (Jorne V3 only)

LEDs are chained, order can't be skipped without a jumper wire. Jorne adds LED 28 on the pinky key, LED mapping:

[![](https://i.imgur.com/wLeU6Vn.jpg)](https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md)

Use 220-230C for soldering or you overheat and kill the LEDs. Educational video:

[![](https://img.youtube.com/vi/aRs_QNY3y_8/0.jpg)](https://youtu.be/aRs_QNY3y_8?t=38)

There are also reverse mount [SK6812MINI-E](https://www.aliexpress.com/item/4000475685852.html) (with E) - they are easier to solder but they won't work on Jorne 2.x. You WILL however need them for [Jorne V3](https://github.com/joric/jorne/tree/jorne/corne-cherry/pcb_v3) (the version with two non-symmetrical PCBs laid out on a single sheet). Also Jorne V3 needs large planar 2812B LEDs for backlighting.

SK6812-MINI for V2 (incompatible both with SK6812MINI-E and WS2812B so you can't use them on V3 at all):

![](https://i.imgur.com/I8zzeaQ.png)

Large 5050 LEDs (ambient WS2812B for V3):

![](https://i.imgur.com/5BnLvYh.png)

Reverse mount LEDs (per-key SK6812MINI-E for v3)

![](https://i.imgur.com/urkBRZl.png)

### Optional (standoffs and screws)

* [M2 cap head screws](https://www.aliexpress.com/item/32970872802.html) (6mm 28 pcs), [M2 standoffs](https://www.aliexpress.com/item/32597776358.html) (8mm or 6mm - 10 pcs, 10mm - 4 pcs), same seller
* [M5 screws](https://www.aliexpress.com/item/32970872802.html) for tilting/tenting case (need 30mm and 16mm), [m5 nuts](https://www.aliexpress.com/item/4000076297379.html), same seller
* [(Optional) M2 countersink screws](https://www.aliexpress.com/item/32950593680.html) (or [M2 laptop screws](https://www.aliexpress.com/item/32976056190.html) if you hate countersinking)
* [(Optional) Chicago screws](https://www.aliexpress.com/item/4000014718800.html) (M5x10mm), if you're not using tilting/tenting.

It's implied that countersink screws are the same length as non-countersink screws. 16mm tilting/tenting screws sit flush with the case (you only need to tilt one side). 6 mm standoffs are for 3mm plates, 6 mm are for 1.5mm plates, 10mm for OLEDs.

![jorne-tenting](https://i.imgur.com/aNGaJpM.jpg)

* Use 10mm brass standoffs for OLED display protectors (considering 3.5mm pin headers)
* Use 6mm brass standoffs for 3mm acrylic plates (considering 2 acrylic washers)
* Use 8mm brass standoffs for 1.5mm steel or aluminum or FR4 plates
* Nylon standoffs are too thick for the PCB holes, don't buy nylon!
* Kailh LP swiches don't need the top plate but if anything it's 2 mm max (1.2 mm to snap in).

![jorne-standoffs](https://i.imgur.com/5Z4Yo7h.jpg)

* **Use 1.5mm plate for the hotswap version, switches won't snap onto plates thicker than 1.5 mm!**
* **WARNING! Don't use 1.5mm acrylic, it's too fragile. Use steel or aluminum for the 1.5mm plate.**
* **Don't use 6mm standoffs for 1.5mm plate because they are too short! Use 8 mm standoffs.**

## PCB Manufacturers and laser cutting services

### JLCPCB

* https://jlcpcb.com

Upload the selected gerber file, 5 pcs, black mask, default settings for the rest (FR4, 1.6 mm, 1 oz).

* [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) Jorne Classic PCBs (non-hotswap)

Costed $13.15 total for 5 pcs ($4.00 PCB + $4.80 fee + $8.73 shipping - $5 coupon) in late 2019 ($9.88 in early 2019).

![](https://github.com/joric/jorne/raw/jorne/images/jorne-classic-2.1.png)

* [jorne-cherry-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-2.1-gerbers.zip) Jorne Cherry PCBs (hotswap)

Costed $13.96 total for 5 pcs ($4.00 PCB + $4.70 fee + $10.26 shipping - $5 coupon) in late 2019.

![](https://github.com/joric/jorne/raw/jorne/images/jorne-cherry-2.1.png)

* [jorne-cherry-3.0-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-3.0-gerbers.zip) double sided v3, more expensive

Costs 13.50 + $14.98 for shipping for 5 pcs. Also they ask for extra money: "The order info shows that there is one design, but actually, there are 2 different designs in your file". Note you will need reverse mount MINI-E LEDs for this one (and WS2812B for backlighting).

![](https://github.com/joric/jorne/raw/jorne/images/jorne-cherry-3.0.png)

You may select panel by customer, 2 designs so you will be charged extra $4 automatically without emailing back and forth (Feb 2021):

![](https://i.imgur.com/am01i5A.png)

It's cheaper to order 10 reversible PCBs (2.1) than 5 paired ones (Feb 2021):

![](https://i.imgur.com/95nBuWA.png)

5 reversible PCBs cost just $9:

![](https://i.imgur.com/2BXaK5M.png)

##### Issues

Since Mar 9 2021 they ocassionally want charge extra $6 for "3 designs", depending of the reviewer:

![](https://i.imgur.com/6TNvPf8.jpg)

Don't pay them! Say there's one design, and they need to look once more, it usually helps. They can't charge money if there are common connections between segments.

#### FR4 plates

You can also order FR4 top and bottom plates in the same order, it's probably the cheapest way to make a hotswap version (ambient won't be as bright as with acrylic but still shines through the sides).

![](https://i.imgur.com/Tj88tbv.jpg)

**WARNING. As of 14 May 2020, JLCPCB occasionally fails audit on FR4 top plates** _("Hi Sir , please kindly note the space between with slot need 3mm at least , thanks")_. They complain about these connections:

![](https://i.imgur.com/LEryMqJ.png)

Note if you cancel the order you lose the shipping coupons **"So sorry to bother you, if the coupon was canceled, we can't refund it"**.

To fix that, they suggest attaching a note **"please process my order with the connection less than 3mm, i will not make the complaint if there are any problem after it finish"** in the PCB ordering form before putting it into the basket. I just asked them to proceed by email and it worked but it's better to attach the note beforehand.

* [jorne-top-plate-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-top-plate-gerbers.zip)

![](https://github.com/joric/jorne/raw/jorne/images/jorne-top-plate.png)

* [jorne-bottom-plate-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-bottom-plate-gerbers.zip)

![](https://github.com/joric/jorne/raw/jorne/images/jorne-bottom-plate.png)

#### Plated cutouts

You can modify the plate to make plated cutouts for switches using JLCPCB, if you convert them to oval slots.

* https://github.com/Uselessful/kukozhpad/blob/master/case/hybrid_plate.kicad_pcb

![](https://i.imgur.com/tcnPELC.png)

Plated cutouts are much more durable than exposed FR4 and generally look nicer.

![](https://i.imgur.com/hAyWjqU.png)

It's been confirmed a few times that it works with JLCPCB. You'd still have to break off the tabs though.

![](https://i.imgur.com/k9D6qiE.jpg)

### Elecrow

* https://www.elecrow.com

Cuts 3mm black translucent acrylic for cheap (ask techsupport@elecrow.com for a quote).

You can use this form: https://www.elecrow.com/5pcs-acrylic-laser-cutting-service.html (color 502 is opaque black, so add comment about black translucent).

* 5 full sets ([tilting-tenting-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai), 289x198mm) costed $30 + $5.16 shipping (26 Aug 2019)
* 4 half-sets ([jorne-simple.dxf](https://github.com/joric/crkbd/raw/jorne/dxf/jorne-simple.dxf), 154x154mm) costed $12.30 + $9.48 shipping (29 Nov 2019)
* Do not hesitate asking by email (techsupport@elecrow.com) you get the best price this way!

**WARNING! Don't order OPAQUE black acrylic (color 502), specifically ask for "black translucent".**

![](https://i.imgur.com/UftZCZS.jpg)

* [jorne-tilted.dxf](https://github.com/joric/crkbd/raw/jorne/dxf/jorne-tilted.dxf)

![](https://github.com/joric/jorne/raw/jorne/images/jorne-tilted.png)

* [jorne-simple.dxf](https://github.com/joric/crkbd/raw/jorne/dxf/jorne-simple.dxf)

![](https://github.com/joric/jorne/raw/jorne/images/jorne-simple.png)


### AllPCB

* https://www.allpcb.com/online_pcb_quote.html

Makes aluminum plates for cheap ($1.7 a pcs plus shippping). Read more about aluminum PCBs here: https://www.allpcb.com/pcb/aluminum_substrate.html
It's [the very same](https://i.imgur.com/wSkKd1G.jpg) material [keeb.io](https://keeb.io/) used in [nyquist plates](https://keeb.io/collections/cases-plates/products/stainless-steel-nyquist-plates).
They are NOT REVERSIBLE so you'd have to order left and right plates separately (they are 1.5mm raw aluminum on one side and 0.1mm dielectric layer with copper and mask on the other side). I only have design files for the FR4 substrate so you'd have to do the aluminum version yourself.

![](https://i.imgur.com/iHIoq3L.jpg)

### GDCTECH

* https://www.aliexpress.com/item/32966756953.html

Cuts 1.5mm carbon, $67 including shipping for 40x50cm sheet. Quoted 2 154x154mm sheets (one Jorne case), 1.5mm carbon fiber for $33.04 total.

![](https://i.imgur.com/48I8iua.jpg)

### Ponoko

* https://make.ponoko.com

Quotes [tilting-tenting-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai)
(3mm clear acrylic) for $14.85 (with free shipping to USA). They have gray translucent acrylic in stock. **Shipping outside USA starts from $65, unfortunately.**

![](https://github.com/joric/crkbd/raw/jorne/images/quote.png)

### Laserboost

* https://laserboost.com

40 EUR for steel and 60 EUR for aluminum for 12x35cm sheet (plus 14 EUR shipping)

### Bestcreating

* https://www.aliexpress.com/item/33058198443.html

Cuts anodized aluminum CNC cases. $200 with shipping for the Corne IMK case clone (I don't have design files for anything). Cheaper in bulks (e.g. $800 for 10 orders). Also cuts acrylic, steel, makes injection molding (ask for a quote at info@bestcreating.com).

You can also contact foggy from geekhack he runs CNC miling joint prices could be even better.

## 3D Printing

There is also 3D case on thingiverse, check it out:

* https://www.thingiverse.com/thing:4647173

![](https://i.imgur.com/3D8PJZN.jpg)

I also forked the tilted case for Crkbd. You may download beta version here:

* https://www.thingiverse.com/thing:4690764

![jorne-tilted-case](https://cdn.thingiverse.com/assets/bd/8d/63/85/42/featured_preview_jorne_left.png)

There are also Jorne plate and backplates by kabbi (February 12, 2021):

* https://www.thingiverse.com/thing:4759948

plate|backplate
---|---
![](https://cdn.thingiverse.com/assets/53/d9/5d/fb/6a/featured_preview_cherryplate.png) | ![](https://cdn.thingiverse.com/assets/38/a1/2c/f3/05/featured_preview_backplate-nofeet.png)

There are also good Corne cases that you can use if you break off extra keys, namely:

Tall IMK-like corne case with integrated plate by Lenbok:

* https://github.com/Lenbok/scad-keyboard-cases/tree/master/crkbd

![](https://i.imgur.com/z279Kfy.jpg)

Crkbd case with standoffs by hatzelencio:

* https://www.thingiverse.com/thing:4759449

plate | backplate
---|---
![](https://cdn.thingiverse.com/assets/3d/de/70/4a/c3/featured_preview_crkbd_case_right_with_standoffs.png)|![](https://cdn.thingiverse.com/assets/07/71/f2/be/7f/featured_preview_crkbd_left_buttom_plate.png)

![](https://i.imgur.com/qXu77sb.jpg)

## Alternative layouts

There's super cool jian-like layout for crkbd by Absolute Watchman, you can use it for the original Corne:


* http://www.keyboard-layout-editor.com/#/gists/ac3aeb8844fee4f92e167979eb98936a
* http://www.keyboard-layout-editor.com/#/gists/d5593906579fe6564cd1701fccca1e62
* http://www.keyboard-layout-editor.com/#/gists/246772cb72fa2de02354d5cb1add6b2b
* [keymap.c](https://gist.github.com/joric/251524a1ef0abf5927dc9cf700ef33e4)
* [jian_via_new.json](https://gist.github.com/joric/43001d39819a268c37f54a228f9d7199)

![](https://i.imgur.com/lEEkaxx.png)

## Keycaps

### Cherry MX Keycaps

Cheapest backlit MX keycaps available, you can buy them in bulks for about $5 a 104-key set:

* https://aliexpress.ru/item/33015029067.html

Relatively cheap DSA 1u PBT blank keycaps:

* https://www.aliexpress.com/item/32830177884.html (many colors including translucent black, ~$0.18 a cap)
* https://www.aliexpress.com/item/32832417476.html ("cool jazz" opaque black ones, ~$0.18 a cap)

Expensive MDA VoID, with 1u Raise/Lower keycaps, made especially for 40% keyboards:

* https://yushakobo.jp/shop/mda-ortho-void
* https://booth.pm/ja/items/1359717

### Kailh LP Keycaps

Cheap Kailh LP Keycaps from Kailh, they sell in bulks:

* https://aliexpress.com/item/32979973961.html (60 pcs/lot, concave clear keycaps are the best)
* https://aliexpress.com/item/32915900901.html (backlit set, flat top, hurt your thumbs)

Expensive MBK choc keycaps ([Corne-ish Zen](https://lowprokb.ca/) uses them):

* https://splitkb.com/products/mbk-choc-low-profile-keycaps
* https://www.littlekeyboards.com/products/mbk-choc-low-profile-keycaps
* https://boardsource.xyz/store/5f6ef2d68e3bf05ab838f918

## Switches

### Cherry MX Switches

Cheapest silent switches, I recommend linear Outemu Silent White (grey are tactiles, yellow are stiff linears):

* https://www.reddit.com/r/MechanicalKeyboards/comments/g2eq8f/switch_review_outemu_silent_white/
* https://item.taobao.com/item.htm?id=613203033621 (180 CNY ~ $27 for 200 pcs, 13 cents a switch)
* https://www.aliexpress.com/item/4000778436304.html (same on Aliexpress)

### Kailh LP Switches

Cheap Kailh LP Switches, I like red ones (yellows are too heavy, browns are too short).

* https://kprepublic.com/search?type=product&q=low+profile+switches

Note you cannot hotswap chocs on Jorne, there's no PCB for choc sockets, so classic version only.

## Tenting

There are a few solutions aside from tilted/tenting case:

* https://ergodox-ez.com/products/tilt-tent-kit (Ergodox-EZ legs, they cost $45 + shipping for a set of 6)

![](https://cdn.shopify.com/s/files/1/1152/3264/products/IMG_5672_x0x1_6c0cb3bc-c559-4826-9ee1-546a40739c80.jpg)

* https://splitkb.com/products/manfrotto-pocket-tripod (this is essentially a low profile photo tripod)

![](https://cdn.shopify.com/s/files/1/0227/9171/6941/products/Unfolded.jpg)

Video:

[![](http://img.youtube.com/vi/5c4P5cO1tKk/hqdefault.jpg)](https://youtu.be/5c4P5cO1tKk)

* https://splitkb.com/collections/keyboard-parts/products/tenting-puck (tenting pucks for the tripod)

![](https://cdn.shopify.com/s/files/1/0227/9171/6941/products/Puck_Silver_Double.jpg)

* https://www.amazon.com/Extender-Speakers-amplifiers-Appliance-Bumpers/dp/B07PDJ7T71 (self-adhesive tall bumpers)

![](https://i.imgur.com/8XDR46h.jpg)

## Hall of fame

![](https://i.imgur.com/fxcWiB4.jpg)

Also see (always check sizes before cutting, e.g. add outer size of the sheet or add a note that internal cutouts should be 14x14 mm):

* https://www.reddit.com/r/MechanicalKeyboards/comments/exoatw/i_ordered_acrylic_cuts_for_3x3_pad_but/

![](https://preview.redd.it/af3w24h5hie41.jpg?width=1024&auto=webp&s=6cbac82540386133ddfa27af9105ed624a237c3d)

## Equipment

* https://www.aliexpress.com/item/1005001868376803.html $11 soldering iron, needs DC barrel PSU (e.g from the old laptop), I recommend T13-K tip, it's the most universal one

![](https://ae01.alicdn.com/kf/H733d21d22071435a87b9f582120fc620E/SH72-65W-12-24V-220-400-Adjustable-Soldering-Iron-Station-DC5525-SH-K-SH-KU-SH.jpg_Q90.jpg_.webp)

You can print adapters to use T12 tips on SH72:

[![](http://img.youtube.com/vi/MGnz7gYz3eY/hqdefault.jpg)](https://youtu.be/MGnz7gYz3eY)

* https://www.aliexpress.com/item/32921622250.html $29 soldering fan, all in one (much better than separate PSU + stand), recommended

![](https://ae01.alicdn.com/kf/HTB1RXhnXdW5K1Rjt_XBq6ysuFXae/New-protable-kaisi-8858-Portable-Digital-Hot-Air-Gun-BGA-Rework-Solder-Station-Hot-Air-Blower.jpg)

Or maybe that, it works fine according to reviews, though I haven't tested this one:

* https://www.aliexpress.com/item/32629603875.html

![](https://ae01.alicdn.com/kf/HTB1zaZzkqagSKJjy0Fgq6ARqFXaP/220V-450W-450-Degree-LCD-Adjustable-Electronic-Heat-Hot-Air-Gun-Desoldering-Soldering-Station-IC-SMD.jpg)


* https://www.aliexpress.com/item/1005002253807041.html as for larger stations I recommend moving from T12 towards more powerful and professional JBS T245 (you could use tips with large thermal mass), here's a nice $50 JBC clone:

![](https://ae01.alicdn.com/kf/Hd34eb6e163674482808b125b40a522dfK/T12-Soldering-Station-Infrared-Soldering-Station-Portable-Bga-Rework-Station-With-Soldering-Tips-Welding-Tools.jpg_Q90.jpg_.webp)

T245 soldering tips start from $9: https://www.aliexpress.com/item/4001275345199.html

## Videos

[![](http://img.youtube.com/vi/OTuLZwuB_zU/hqdefault.jpg)](https://youtu.be/OTuLZwuB_zU)

[![](http://img.youtube.com/vi/CsANtp6a3YU/hqdefault.jpg)](https://youtu.be/CsANtp6a3YU)

## References

* https://imgur.com/a/T2GXaLw Imgur album (lots of pictures!)
* https://github.com/joric/qmk/wiki/jorne (Jorne QMK firmware article)
* https://github.com/joric/qmk/wiki/jorne_ble (nRFMicro firmware in progress)
* [Official English Corne build guide by Foostan](https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md) (please read)
* [Corne build by pcbgogo, with pictures](https://www.pcbgogo.com/Ask/How_to_make_a_construction_process_of_open_source_ergonomic_Keyboard_PCB_project_.html) (could be useful)
* https://yushakobo.jp/shop/a01mc-00/ (spring headers)