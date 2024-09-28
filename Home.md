Welcome to the Jorne keyboard hardware wiki!

Jorne is an extended [Corne](https://github.com/foostan/crkbd) with extra keys for brackets and international layouts (100% original Corne if keys snapped off).

* Hardware is here https://github.com/joric/jorne, firmware is here https://github.com/joric/qmk/wiki/jorne
* Wiki articles in the reading order: [[Home]], [[Trackpoint]], [[Topre]], [[Status]], [[Archive]], [[Free PCBs]]
* **New!** Corne v4 Pro Micro edition: https://github.com/klouderone/cornev4promicroedition

Also check out my [nRFMicro](http://github.com/joric/nrfmicro/wiki) and [Jorian](https://github.com/joric/jorian/wiki). Also see [Awesome Split Keyboards](https://github.com/diimdeep/awesome-split-keyboards), [Dao](https://github.com/yumagulovrn/dao-choc-ble), [Nijuni (RT-22)](https://github.com/krikun98/nijuni), [Chokofi](https://github.com/krikun98/chocofi), [Khonsu](https://github.com/snark013/khonsu) and [Mriya](https://github.com/themaxbang/MRIYA).

## TL;DR
Download PCB gerbers here: [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) Upload to [JLCPCB](https://jlcpcb.com) (default settings, 1.6mm 2-layer PCB, 5 or 10 pcs), pay something. Order parts on Aliexpress. Read this wiki for two weeks. Get the mail. You can snap off pinky keys and use standard Corne case, if needed. How to order PCBs if you are in the sanctioned countries: https://t.me/devAlphaSierra/359

## Disclaimer

_Like I said, you can go to the moon without a computer, so, you know, the thing we are talking about is 40% keyboard, which means only 40 keys. It's very hard to type Chinese, Japanse, Russian with 40% keyboard. It's like doubling your work. Yeah, you can. But if you need to type that two hours a day you gonna see a doctor within a month._ ([Xah Lee](https://youtu.be/7ix1l3GHVdY?t=2116))

[![jorne_keyboard_2019-11-21_9skmn](https://user-images.githubusercontent.com/852547/178308360-b524a0ab-d786-4eb5-a4a7-77a7b2f412fe.jpg)](http://xahlee.info/kbd/corne_jorne_keyboard.html)

## Versions

There are 3 base versions of Jorne (all versions are 44 keys, RGB, MX spacing):

* [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) - reversible PCB, soldering only (no hotswap), Cherry MX or Kailh LP, north-facing. Cheapest.
* [jorne-cherry-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-2.1-gerbers.zip) - reversible PCB, hotswap only (needs Cherry MX sockets, no LP support), north-facing.
* [jorne-cherry-3.0-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-3.0-gerbers.zip) - non-reversible PCBs (left / right), hotswap only (Cherry MX, no LP support), south-facing.

The main idea behind Jorne is that it turns into Corne (same schematic/dimensions) if you snap off the extra keys.

* Jorne is a remix of Corne (by [u/foostan](https://www.reddit.com/u/foostan)) and [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f) (by [u/KgOfHedgehogs](https://reddit.com/u/KgOfHedgehogs)).
* Corne (Helidox) is a remix of [Minidox](https://github.com/That-Canadian/MiniDox_PCB) (by [u/That-Canadian](https://reddit.com/u/That-Canadian)) and [Helix](https://github.com/MakotoKurauchi/helix) by ([u/pluis9](https://www.reddit.com/u/pluis9/)).

### 2.1 vs 3.0

3.0 was added as a courtesy to Foostan just to have an option. I strongly recommend 2.1.

* 3.0 is more expensive, 3.0 PCB is not reversible so you need two different designs, it's about 2x the price.
* 3.0 needs two LED types which is also more expensive. SK6812MINI-E are easier to solder, but not by much.
* 3.0 south-facing switches are questionnable. Most RGB caps have legends on top so they don't work with south facing switches. Using opaque caps with RGB is dumb (they block 90% of the light). Front-printed RGB caps are pretty rare.

## Bill of Materials

Aliexpress Saver shipping is combined with the Standard shipping now, so use Saver where possible to get everyhing at once.

Picture | Component&nbsp;name,&nbsp;description&nbsp;and&nbsp;buying&nbsp;instructions | Need | Store
--|--|:-:|:-:
![Pro Micro](https://ae01.alicdn.com/kf/H6a44f31e315d491884e76b8e781cf810E/TENSTAR-ROBOT-Pro-Micro-With-the-bootloader-Black-Blue-ATmega32U4-5V-16MHz-Module-controller-Mega32U4-leonardo.jpg_640x640.jpg)|Pro Micros (18mm wide, need 2). Black MicroUSB (recommended) and blue USB-C are compatible with the [Spring pin headers](https://github.com/joric/nrfmicro/wiki/Sockets#spring-pin-headers), purple USB-C and blue MicroUSB are not (holes >0.85mm). Large blue USB-C [don't support C-C cables](https://github.com/joric/jorne/issues/19).| 2 | [Aliexpress](https://www.aliexpress.com/item/32840365436.html)
![OLED](https://ae01.alicdn.com/kf/H2072a0f30d894c9491adf17a51592eb0z/0-91-inch-OLED-module-0-91-white-Blue-OLED-128X32-OLED-LCD-LED-SSD1306-Display.jpg)|White OLED screens, 128x32, cost about $1.50 a pcs.|2|[Aliexpress (Great-Wall)](https://www.aliexpress.com/item/32798439084.html)
![Headers](https://ae01.alicdn.com/kf/HTB1fBQzJ3aTBuNjSszfq6xgfpXaq/5Pcs-2-54mm-Female-Header-PH3-5-5-5-7-7-1-8-5mm-Straight-1X40P.jpg)|3.5mm pin headers to hotswap displays and Pro Micros. Optional. Also see [Sockets](https://github.com/joric/nrfmicro/wiki/Sockets).|2|[Aliexpress ($2.99/5)](https://www.aliexpress.com/item/32899635835.html) [Aliexpress ($4.99/10)](https://www.aliexpress.com/item/32888288845.html)
![1N5819 SOD-123](https://ae01.alicdn.com/kf/H123c319600024bce842f40f5857b6fb5W/100pcs-SMD-diode-0805-SOD-123-1N5819-1N4007-1N4148-SOD123-SOD-323-1206-1N4148WS-1N5819WS-B5819WS.jpg_Q90.jpg_.webp)|1N4148 diodes ([LL4148](https://aliexpress.com/item/32761525337.html) substitute in SMD package). I use small 1N5819 in SOD-323 both in Jorne and nRFMicro, they work fine. You can use large 1N4148 in SOD-123, they're much easier to solder.|44|[Aliexpress (Yanxy)](https://www.aliexpress.com/item/32849879904.html)
![TRRS](https://ae01.alicdn.com/kf/HTB1gGGbpYsTMeJjy1zcq6xAgXXa4/20PCS-DIP-PJ320A-3-5MM-Headphone-Audio-Socket-PJ-320A-PJ320-PJ-320-4-pins-Audio.jpg)|TRRS sockets, PJ-320A. About $1.32/20. See pinout here: [TRRS](#trrs).|2|[Aliexpress (black)](https://www.aliexpress.com/item/32368285821.html) [Aliexpress (white)](https://www.aliexpress.com/item/4001057809352.html)
![Buttons](https://ae01.alicdn.com/kf/H2b369d1911694d7d9019adbb523c49512/30pcs-2-Pin-DIP-Light-Touch-Keys-Keyboard-3-6-4-3-Panel-PCB-Momentary-Tactile.jpg)|DIP 3x6x4.3mm tactile button. Also [side buttons](https://aliexpress.ru/item/32902763037.html) if you prefer those.|2|[Aliexpress (black/white)](https://www.aliexpress.com/item/1005002490728099.html)
![TRRS Cable](https://ae01.alicdn.com/kf/H4e94bcddf6534a07b20ea0ee07bbac52Q/3-5mm-TRRS-4-Pole-90-Male-Angled-to-3-5mm-Angled-3-Ring-Male-Jack.jpg)|TRRS Cable, Angled, 30cm, $0.69 a pcs (15 cm may be a little bit too short). Note that any TRS 3-pin audio cable is ok, so this is optional. |1|[Aliexpress (30cm)](https://www.aliexpress.com/item/4000104350398.html) [Aliexpress (15cm)](https://www.aliexpress.com/item/32887579795.html)
![Bumpons](https://ae01.alicdn.com/kf/HTB1UIuhKh1YBuNjy1zcq6zNcXXaq/100pcs-set-Silicone-Pad-Self-Adhesive-Feet-Bumpers-Clear-Semicircle-Bumpers-Door-Cabinet-Drawers-Buffer-Pads.jpg)|Black 3m bumpons for legs (height 3mm), also [clear ones](https://www.aliexpress.com/item/32680543746.html), they sell for about $1.30/100 pcs.|10|[Aliexpress (black)](https://www.aliexpress.com/item/32912066603.html) [Aliexpress &nbsp; (clear)](https://www.aliexpress.com/item/32680543746.html)
![M2 screws](https://ae01.alicdn.com/kf/Hcd5637fcff534d46b13c73a3e9c22ba5V/DIN912-M1-6-M12-Black-High-strength-12-9-Level-Alloy-Steel-Screw-Hexagon-Socket-Head.jpg)|Cap head hexagon screws. Use M2 6mm (28 pcs) for the keyboard. Optional screws for tilting/tenting are M5 (2x30mm + 2x16mm).|28|[Aliexpress ($1.70/50)](https://www.aliexpress.com/item/32970872802.html) [Chrome](https://aliexpress.com/item/32990350554.html) [Countersink](https://www.aliexpress.com/item/32950593680.html) [Laptop](https://www.aliexpress.com/item/32976056190.html)
![M2 standoffs](https://ae01.alicdn.com/kf/Hf0043e96aee648e5af3d0bcb4acab6feV/M2-Copper-Standoff-Screw-Spacer-Circular-Double-pass-Pillars-Security-Surveillance-Cameras-Spacing-Screws-B037.jpg)|M2 Standoffs, 8mm for 1.5mm plate (or 6mm for 3mm plate) - 10 pcs, 10mm for OLED - 4 pcs. Nylon hexagonal standoffs are too thick for PCBs, don't buy nylon.|14|[Aliexpress ($1.24/20)](https://www.aliexpress.com/item/32597776358.html) [Aliexpress (inserts)](https://www.aliexpress.com/item/32595518584.html)
![SK6812MINI](https://ae04.alicdn.com/kf/HTB1xrHhcUuF3KVjSZK9q6zVtXXai/SK6812MINI-3535-SMD-RGB-LED-Chip-Lamp-Beads-IC-SK6812.jpg)|Jorne V2.1 only. Small 3.5x3.5 mm 3535 LEDs SK6812MINI. Pinout is NOT compatible with reverse mount SK6812MINI-E (rotated by 90).|56|[Aliexpress ($9.54/100)](https://www.aliexpress.com/item/32623583544.html)
![SK6812MINI-E](https://ae01.alicdn.com/kf/H7a426c87dc9b4e9da844fc91a134d044I/50-2000PCS-SK6812-MINI-E-RGB-similar-with-WS2812B-SK6812-3228-SMD-Pixel-LED-Chip-Individually.jpg)|Jorne V3 only. Small 3.5x3.5 mm SK6812MINI-E 3535LEDs (reverse mount). Per-key only (need 44).|44|[Aliexpress ($7.68/50)](https://www.aliexpress.com/item/4000475685852.html)
![WS2812B](https://ae04.alicdn.com/kf/H64c779e3bc7042578683efabefbe92f89/Individually-Addressable-SK6812-Mini-3535-5050-SMD-RGB-LED-Chip-Digital-Pixels-White-Black-as-WS2812B.jpg)|Jorne V3 only. Large 5x5mm WS2812B 5050 LEDs (planar SK6812MINI-E like pinout). Ambient only (need 12).|12|[Aliexpress ($3.45/50)](https://www.aliexpress.com/item/32623583544.html)
![Kailh](https://ae01.alicdn.com/kf/HTB1a_ycXzfguuRjSspaq6yXVXXa6/Kailh-hot-swapping-pcb-sockets-for-mx-cherry-gateron-outemu-kailh-switches-for-xd75-series-smd.jpg)|Kailh hotswap sockets for the hotswap version. Optional, Cherry (hotswap) versions only. Jorne doesn't support Choc sockets, only MX ones. Cost $0.10 a pcs.|44|[Aliexpress (black)](https://www.aliexpress.com/item/32903471019.html) [Aliexpress (white)](https://www.aliexpress.com/item/1005003166749340.html)|Optional
![](https://ae01.alicdn.com/kf/H32b193a9eb6c409ab0be47bd271cf264L/Outemu-SMD-RGB-3-pin-MX-Switch-Brown-Blue-Red-Silent-White-Gray-OTM-For-GK61.jpg)|Cheapest silent 3-pin switches (I only use silent ones) by Outemu (180 CNY ~ $27 for 200 pcs ~ 13 cents a switch on Taobao, $45/200 ~ 22 cents a switch on Aliexpress). Silent grey is tactile, silent white is linear (recommended). |44|[Reddit](https://www.reddit.com/r/MechanicalKeyboards/comments/g2eq8f/switch_review_outemu_silent_white) [Taobao](https://item.taobao.com/item.htm?id=613203033621) [Aliexpress](https://www.aliexpress.com/item/4000778436304.html) [Aliexpress (cheaper)](https://www.aliexpress.com/item/4000903885289.html)
![](https://ae01.alicdn.com/kf/H248985b1c3cf487fbba2032064f4b194p/Blue-Red-Switch-LED-SMD-Switches-3Pin-Cherry-MX-Mechanical-Keyboard-Switch-Compatible-with-MX-Switch.jpg)|Cheapest non-silent 3-pin MX switches ever, marked YUSYA. $6.15/110 ~ 5 cents a switch. Price may vary. There are other cheap noname switches, like CONTENT. |44|[Aliexpress (YUSYA)](https://www.aliexpress.com/item/1005003522671152.html) [Aliexpress (CONTENT)](https://aliexpress.com/item/1005004871514825.html)
![](https://cdn.shopify.com/s/files/1/2711/4238/products/kailhlowprofile-1_600x.jpg?v=1617001047)|Cheap Kailh LP (Choc, CPG1350) switches. I like red ones (yellows are too heavy, browns are too scratchy considering reduced travel). They costed $0.35 back in 2018, now the price is $0.55-0.75. They need 1.2 mm top plate to snap onto (or no plate).|44|[Aliexpress](https://www.aliexpress.com/item/32838369089.html) [KPRepublic](https://kprepublic.com/search?type=product&q=low+profile+switches) [MKUltra](https://mkultra.click/choc-switches) [Aliexpress (superlight)](https://www.aliexpress.com/item/4000907409650.html)
![ABS](https://user-images.githubusercontent.com/852547/154075609-7a6e8758-170a-4950-8151-866962d2c53f.jpg)|Cheapest backlit MX keycaps, white and black, you can buy them in bulks for about $5 a 104-key set (order by price and free shipping)|1|[Aliexpress (direct)](https://aliexpress.ru/item/1005002930915227.html) [Aliexpress (search)](https://www.aliexpress.com/wholesale?SearchText=Translucent+Backlight+Keycaps)
![](https://ae01.alicdn.com/kf/HTB1sM5OfEFWMKJjSZFvq6yenFXaE/Cool-Jazz-pbt-keycap-dsa-1u-mixded-color-green-yellow-blue-white-Transparent-keycaps-for-gaming.jpg)|Optional DSA MX keycaps (Cool Jazz), many colors including translucent black, ~$0.20 a cap|44|[Aliexpress (color)](https://www.aliexpress.com/item/32830177884.html) [Aliexpress (black)](https://www.aliexpress.com/item/32832417476.html)
![](https://booth.pximg.net/d7445e33-4e86-4a54-a020-f42e746f736a/i/1359717/8ffe8709-51c7-41ad-a57f-94d545ec52aa_base_resized.jpg)|Optional expensive MDA VoID, MX keycaps with 1u Raise/Lower, made especially for 40% keyboards, $78 + shipping (use https://zenmarket.jp for shipping) |1|[Booth.pm](https://booth.pm/ja/items/1359717)
![](https://ae01.alicdn.com/kf/HTB1cRPiV7PoK1RjSZKbq6x1IXXaF/Kailh-Low-Profile-Keycaps-for-box-1350-chocolate-switch-translucent-white-black-color-gaming-DIY-mechanical.jpg)|Cheap Kailh LP Keycaps from Kailh, they sell in bulks, $15.99 a 60 pcs/lot ~ $0.26 a cap. Transparent choc keycaps are more comfortable but they're NOT Choc spacing (larger than 18x17 mm), so they won't fit Ferris etc. Buy black or white keycaps for Choc spacing (white are rather yellow-ish so maybe only buy black ones). |44|[Aliexpress (various)](https://aliexpress.com/item/32979973961.html) [Aliexpress (backlit)](https://aliexpress.com/item/32915900901.html)
![](https://cdn.shopify.com/s/files/1/0227/9171/6941/products/MBK_Planck_Tiles_7d7aad5d-8859-4736-81c2-f955a762b8a5_452x300_crop_center.jpg?v=1610736043)|Optional expensive MBK choc (LP) keycaps ([Corne-ish Zen](https://lowprokb.ca/) uses them). Choc spacing (17.5x16.5 mm). |44|[SplitKB](https://splitkb.com/products/mbk-choc-low-profile-keycaps) [Littlekeyboards](https://www.littlekeyboards.com/products/mbk-choc-low-profile-keycaps) [Boardsource](https://boardsource.xyz/store/5f6ef2d68e3bf05ab838f918)
![](https://ae04.alicdn.com/kf/S4d3d25d077b44688a6d989d0711751f7n/PBT-Kailh.jpg)|MBK Clone choc keycaps (Chocfox), Cost $25/50 pcs. Official dimensions are 16.5x16.5mm so they DO fit choc spacing boards (18x17mm PCBs), see [chocfox site](https://chosfox.com/products/chocfox-cfx-keycaps-for-choc-switch-by-chosfox). They are square, so there are 1mm horizontal gaps on choc spacing, a bit worse than MBK.| 1 | [Aliexpress](https://aliexpress.com/item/1005004558327406.html) [Chosfox](https://chosfox.com/products/chocfox-cfx-keycaps-for-choc-switch-by-chosfox)

Note you cannot hotswap Chocs (Kailh LP) switches on Jorne, there's no PCB for Choc sockets, so soldering only.

If you want Space Invaders switches, someone discovered 2408 new old stock NMB keyboards in Germany, bought out the lot for 2408 eur. All keyboards except ~2% use Hi-Tek 725 Space Invaders (2 and 3 generation). Shipping space invaders keeb to europe starts from 30 EUR + 20 EUR for the keeb ~ 50 EUR total ([GH](https://deskthority.net/viewtopic.php?f=2&t=25763)), join discord here: https://discord.gg/9FTQhfV7uq

## Equipment

See https://github.com/joric/nrfmicro/wiki/Soldering

## Side View

PLEASE REFER TO THIS PICTURE BEFORE ASKING QUESTIONS, GRID IS 1x1 mm.

![jorne_standoffs](https://user-images.githubusercontent.com/852547/163595754-12ad0bda-f5cf-4a2b-a4be-3b645c60a341.PNG)

* **WARNING! Don't use 1.5mm acrylic for the top plate, it's too fragile. Use FR4, steel or aluminum.**
* **Don't use 6mm standoffs for 1.5mm plate because they are too short! Use 8 mm standoffs.**

## Build guide

See Corne (Helidox) build guides (the PCB is the same, except pinky key that can be snapped off).

* https://likipiki.gitlab.io/posts/jornebuild Гайд по сборке клавиатуры Jorne (Russian)
* https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md
* https://thomasbaart.nl/2018/11/26/corne-keyboard-helidox-build-log

### Diodes

Diodes are polarized components, they have a specific orientation that has to be connected properly in order to work.

![Untitled-1](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/283189333-be290d7a-ee32-4af8-9696-da14a9dd8595.jpg)

The key (a spot or a line) on the diode should match the key on the footprint, e.g. for LL4148 diodes:

![diodePosition](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/283185144-dcb3db3c-8f81-41cc-9b78-64cdc5e7007a.jpeg)

### Pro Micro

TL;DR: **footprints are ASYMMETRICAL**. One of the pro micros is shifted one row of pins closer towards the edge.

![assymetry](https://user-images.githubusercontent.com/852547/147859610-e139bc99-ffef-4e75-a7d8-5540b8793570.jpg)

Solder OLED jumpers from the face side only. Do NOT solder OLED jumpers from the back side, this is the same as shorting VCC and GND together.

LEFT half is different from RIGHT half. LEFT half is flush with the edge, RIGHT half is shifted 1 row of pins to the right. Controllers must be installed face down.

![Untitled-1](https://user-images.githubusercontent.com/852547/132728705-a7b38f69-91dd-49a8-845e-de1c2f02d082.JPG)

Remember, desoldering is much harder than soldering, so think twice before you solder something with many legs.

[![](https://preview.redd.it/l7c9dtzs75d61.jpg?width=640&auto=webp&s=e185f484b3ce8a530482d02943e4e5d9b2ee0375)](https://www.reddit.com/r/MechanicalKeyboards/comments/l3jy5m/recent_experience/)

### TRRS

MJ-4PP-9 (TRRS socket, I use PJ-320A as a substitute) pinout is counterintuitive, so here is a picture:

![trrs](https://github.com/joric/jorne/assets/852547/059b7a6f-1f2b-47cb-82c9-49da0815513f)

On some Ergogen keyboards (e.g. [A.Dux](https://github.com/tapioki/cephalopoda/tree/main/Architeuthis%20dux)) TRS cables short VCC and GND together, there's no fix because the narrow (symmetric) footprint used there already shorts Sleeve and Tip so we only get 2 usable pins on TRS. See issue [#15](https://github.com/tapioki/cephalopoda/issues/15).

QMK uses single-wire duplex serial since Helix so you can use TRS (3-wire stereo cables) and don't need to solder i2c resistors and lose OLED.
TRS connectors short together DATA (RX) pad and I2C (floating) pad, but it doesn't affect data transfer.

Note that TRS/TRRS don't support hotplug, there's no safe way to reorder the pins so just power off the keyboard beforehand.

### RGB LEDs

You need different LEDs for different versions (you have to solder ambient LEDs first, they use the same strip):

* Jorne V2.1: all leds are the same SK6812-MINI, you need 56 (12 ambient + 44 per-key).
* Jorne V3: 2 types of LEDs: 12 WS2812B (ambient) + 44 SK6812MINI-E (per-key)

LEDs are chained, order can't be skipped without a jumper wire. Jorne adds LED 28 on the pinky key, LED mapping:

[![](https://i.imgur.com/wLeU6Vn.jpg)](https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md)

Use 220-230C for soldering or you overheat and kill the LEDs. Educational video:

[![](https://img.youtube.com/vi/aRs_QNY3y_8/0.jpg)](https://youtu.be/aRs_QNY3y_8?t=38)

There are also reverse mount [SK6812MINI-E](https://www.aliexpress.com/item/4000475685852.html) (with E) - they are easier to solder but they won't work on Jorne 2.x. You WILL however need them for [Jorne V3](https://github.com/joric/jorne/tree/jorne/corne-cherry/pcb_v3) (the version with two non-symmetrical PCBs laid out on a single sheet). Also Jorne V3 needs large planar 2812B LEDs for backlighting.

#### SK6812MINI

Jorne V2.1 only. Note reversible PCBs are much cheaper than 2 different PCBs for V3.

* [SK6812 3535 BL](https://www.aliexpress.com/item/32623583544.html) 3.5mm LEDs, 12 (6 per half) for ambient, 56 for full RGB ($9.74 for 100 pcs)

![](https://i.imgur.com/I8zzeaQ.png)

SK6812MINI pinout is different from WS2812, it's rotated by 90 and pins don't reach the pads in this position. Here's how SK6812MINI looks on a WS2812 footprint (flipped to see the pads):

![image](https://user-images.githubusercontent.com/852547/120986104-ac515d00-c795-11eb-93a5-83149484aa41.png)

#### SK6812MINI-E

SK6812MINI-E is much closer to WS2812B than SK6812MINI, the pinout is the same, there's no 90 degree rotation.

Jorne V3-only (version with [2 different PCBs](https://www.littlekeyboards.com/collections/new-products/products/corne-mx-hotswap-pcb-kit-v3), left and right, laid out on a large sheet). 

* [SK6812MINI-E](https://www.aliexpress.com/item/4000475685852.html) Reverse-mount LEDs for switches, need 44 (Jorne V3 only)

![](https://i.imgur.com/urkBRZl.png)

You may also use SK68128MINI-E to replace large WS2812s but you'd need a lot of solder because there's about 1 mm gap from the pins to the board (or just bend the legs):

![image](https://user-images.githubusercontent.com/852547/120986148-b6735b80-c795-11eb-88cb-803d50c6d19d.png)

#### WS2812B

* [WS2812B](https://www.aliexpress.com/item/32623583544.html) large 5mm LEDs for ambient, need 12 (Jorne V3 only)

![](https://i.imgur.com/5BnLvYh.png)

Don't overheat top-mount WS2812 if you're using a fan either, or you end up with something like this (it still works, but it doesn't look too well, maybe just use an iron, pins stick out a little bit).

![image](https://user-images.githubusercontent.com/852547/120993465-fa1d9380-c79c-11eb-8240-5e927a2702ae.png)

Use brackets on the PCB to determine the LED key position:

![1_dyQd48yS4ZIOwrYtzsgOBQ](https://user-images.githubusercontent.com/852547/149623241-6efcc2a6-4485-4bf7-bd0d-12bdfa8b604e.jpeg)

Note that old LEDs with a large chip may light up if there's no data so better buy new ones (video):

[![](https://img.youtube.com/vi/tOkUNVnuroQ/maxresdefault.jpg)](https://youtu.be/tOkUNVnuroQ)


## PCB Manufacturers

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

#### Issues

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

##### Plated cutouts

You can modify the plate to make plated cutouts for switches using JLCPCB, if you convert them to oval slots.

* https://github.com/Uselessful/kukozhpad/blob/master/case/hybrid_plate.kicad_pcb

![](https://i.imgur.com/tcnPELC.png)

Plated cutouts are much more durable than exposed FR4 and generally look nicer.

![](https://i.imgur.com/hAyWjqU.png)

It's been confirmed a few times that it works with JLCPCB. You'd still have to break off the tabs though.

**Upd**. It doesn't work anymore. They want slots to be 6 mm max, it's 13 mm. They don't even want to charge extra.

![](https://i.imgur.com/k9D6qiE.jpg)

### AllPCB

* https://www.allpcb.com/online_pcb_quote_new.html

Makes aluminum plates for cheap ($1.7 a pcs plus shippping). Read more about aluminum PCBs here: https://www.allpcb.com/pcb/aluminum_substrate.html

**New!** You can now order aliminum plates on [JLCPCB](https://jlcpcb.com)!

It's [the very same](https://i.imgur.com/wSkKd1G.jpg) material [keeb.io](https://keeb.io/) used in [nyquist plates](https://keeb.io/collections/cases-plates/products/stainless-steel-nyquist-plates).
They are NOT REVERSIBLE so you'd have to order left and right plates separately (they are 1.5mm raw aluminum on one side and 0.1mm dielectric layer with copper and mask on the other side). I only have design files for the FR4 substrate so you'd have to do the aluminum version yourself.

![](https://i.imgur.com/iHIoq3L.jpg)

## Cases

### Acrylic

#### Elecrow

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

#### Ponoko

* https://make.ponoko.com

Quotes [tilting-tenting-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai)
(3mm clear acrylic) for $14.85 (with free shipping to USA). They have gray translucent acrylic in stock. **Shipping outside USA starts from $65, unfortunately.**

![](https://github.com/joric/crkbd/raw/jorne/images/quote.png)

### Carbon

#### GDCTECH

* https://www.aliexpress.com/item/32966756953.html

Cuts 1.5mm carbon, $67 including shipping for 40x50cm sheet. Quoted 2 154x154mm sheets (one Jorne case), 1.5mm carbon fiber for $33.04 total.

![](https://i.imgur.com/48I8iua.jpg)

### Sheet Metal

#### Laserboost

* https://laserboost.com

40 EUR for steel and 60 EUR for aluminum for 12x35cm sheet (plus 14 EUR shipping)

### CNC

#### Bestcreating

* https://aliexpress.com/store/4415195

Cuts anodized aluminum CNC cases. $200 with shipping for the Corne IMK case clone (I don't have design files for anything). Cheaper in bulks (e.g. $800 for 10 orders). Also cuts acrylic, steel, makes injection molding (ask for a quote at info@bestcreating.com).

Used for custom Corne cases by @bizunov. Costed about $200 total. Files are unavailable.

![photo_2020-01-15_21-37-22](https://user-images.githubusercontent.com/852547/160249871-eb461836-edb1-4553-a211-616da7976df6.jpg)

You can also contact foggy from geekhack he runs CNC miling joint prices could be even better.

#### JLCPCB

* https://jlc3dp.com/cnc-machining

Makes aluminum anodized CNC, see Ergonaut One model:

* https://github.com/ergonautkb/one/blob/main/cases/3d/modern/stl/top.stl

It's claimed that it is several times cheaper and better quality than Bestcreating.

Posted here (2 Jan 2024): https://t.me/klavaorgwork/478324 (costed about $130 for 2 upper halves).

![ergonaut-one](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/293629602-880b8cb7-c110-41ca-8078-0673bb848986.jpg)

#### Dadesign

* https://www.dadesin.com/cnc-machining.html

Expensive high quality stuff. Untested. Example keyboard: https://t.me/laversa_kbd/599

#### ALLPCB

* https://www.allpcb.com/cncOrder/CncMillingService

Makes CNC now. Untested.

### Factory-made Cases

**If you break extra keys off you get 100% original Corne**, then it can use Corne cases from these manufacturers:

* https://www.littlekeyboards.com/collections/corne-cases
* https://keyhive.xyz/corne
* https://shop.beekeeb.com/product-category/case-plate

It's also fully firmware-compatible with the original Crkbd (the extra key is on the thumb row so it doesn't change the matrix).

### Screen Protectors
You can also buy glass screen protectors separately on Keyhive (there are LOTS of them!):

* https://keyhive.xyz/shop/corne-helidox-oled-acrylic-covers

![image](https://user-images.githubusercontent.com/852547/124509587-b47bd700-ddeb-11eb-9e95-4dff5b326c07.png)

### 3D Printed Cases

![spider](https://user-images.githubusercontent.com/852547/152059405-c264b8f1-2bb4-42be-a918-2c1d551910d1.jpg)

#### Jorne Tented Case

I've forked the tilted case for Crkbd. You may download beta version here (uploaded 2020-12-23):

* https://www.thingiverse.com/thing:4690764

![jorne-tilted-case](https://cdn.thingiverse.com/assets/bd/8d/63/85/42/featured_preview_jorne_left.png)

BTW the thingiverse site is terrible. I heard the site is written in lua. there were some lua error messages. A bit unusual. also heavy caching. I can see updated page as anonymous but not as logged in. Hope they redesign the site soon. You can try https://www.printables.com by Josef Prusa, it's much better but doesn't have much stuff.

#### Aliexpress case

![Jorne-Corne-case-for-ergo-split-DIY-keyboard-plastic-3D-printing-3D-printing-Keyboard-keyboard-case (1)](https://user-images.githubusercontent.com/852547/162370004-e6e975f5-b377-4b03-868a-36989cc5445e.jpg)

![Jorne-Corne-case-for-ergo-split-DIY-keyboard-plastic-3D-printing-3D-printing-Keyboard-keyboard-case](https://user-images.githubusercontent.com/852547/162370007-673b8d93-1b48-4ff3-b044-036a3226920c.jpg)

![Screenshot 2022-04-08 102210](https://user-images.githubusercontent.com/852547/162370080-e8bcd2e9-8992-4656-901f-bbcaf641c80f.jpg)

Jorne 3d printed case by CaseKraken Store. Aliexpress link:

* https://www.aliexpress.com/item/1005004001860235.html

#### Jorne Keyboard Hi-Pro Case

* https://www.thingiverse.com/thing:4647173

![](https://i.imgur.com/3D8PJZN.jpg)

#### Jorne split keyboard thick plates

There are also Jorne plate and backplates by kabbi (February 12, 2021):

* https://www.thingiverse.com/thing:4759948

plate|backplate
---|---
![](https://cdn.thingiverse.com/assets/53/d9/5d/fb/6a/featured_preview_cherryplate.png) | ![](https://cdn.thingiverse.com/assets/38/a1/2c/f3/05/featured_preview_backplate-nofeet.png)

#### Jorne Hi-Pro with m5 tenting

There is also Jorne hi-pro with tenting and m5 holes:

* [Jorne Hi-Pro with m5 tenting v1.stl](https://github.com/joric/jorne/raw/jorne/stl/Jorne%20Hi-Pro%20with%20m5%20tenting%20v1.stl)

![jorne-m5](https://user-images.githubusercontent.com/852547/147506430-1384d122-7abf-424d-bc17-21118579e2d4.jpg)

#### CRKBD / Jorne Keyboard Case v2

By theoregnier. Available on printables.

_I have added the slot for the extra key for Jorne Keyboard from model designed by Coumbaya. Also the tilted version..._

* https://www.printables.com/model/481678-crkbd-jorne-keyboard-case-v2

![large_display_272966427_289781063253167_1815938447000288489_n_481678](https://github.com/joric/jorne/assets/852547/df7d7cc9-565e-432d-bdf2-aa454a0f88cf)

#### Corne cases

There are also good Corne cases that you can use if you break off extra keys, namely:

##### Lenbok

Tall IMK-like corne case with integrated plate by Lenbok:

* https://github.com/Lenbok/scad-keyboard-cases/tree/master/crkbd

![](https://i.imgur.com/z279Kfy.jpg)

##### Hatzelencio

Crkbd case with standoffs by hatzelencio:

* https://www.thingiverse.com/thing:4759449

plate | backplate
---|---
![](https://cdn.thingiverse.com/assets/3d/de/70/4a/c3/featured_preview_crkbd_case_right_with_standoffs.png)|![](https://cdn.thingiverse.com/assets/07/71/f2/be/7f/featured_preview_crkbd_left_buttom_plate.png)

![](https://i.imgur.com/qXu77sb.jpg)

![photo_2021-07-27_19-12-18](https://user-images.githubusercontent.com/852547/169654365-459e3893-b123-4f95-b25e-fb8a051b0e6b.jpg)

![photo_2021-07-27_19-14-17](https://user-images.githubusercontent.com/852547/169654367-a33fd1a5-eade-48bb-901d-c88fa89dd855.jpg)

##### Kunai

The Kunai - Corne Case, Ergonomic Corne case designed to work with acrylic and FR4 Cornes plates by mell0w.

* https://www.printables.com/en/model/317496-the-kunai-corne-case/files (2022-10-18)
* [the-kunai-corne-case-model_files.zip](https://github.com/joric/jorne/files/13233726/the-kunai-corne-case-model_files.zip) (STL files)

![20230625_160027](https://github.com/joric/jorne/assets/852547/2dbf9d3e-5c21-48ad-ac28-4e992ebf3fbb)

There's an also an open source attempt to fix the (severely broken) Kunai:

* https://makerworld.com/en/models/212790 (2024-02-19)

_The original model is a great design, thank you for mell0w's design sharing. However, there are many broken surfaces. Some of the broken surfaces, especially the large gap at the top, have been repaired based on the original model._

**Chinese case**

There's a Kunai-shaped closed source case sold by Xianyu (Taobao second hand market) user @wellxx. If you know where to get a model of that case, let me know. I'm not quite sure what case was first this one or Kunai, because these posts are more recent than the Kunai publishing date.

* https://www.zfrontier.com/app/flow/3aGkP9lbNraL (2023-04-05)
* https://www.zfrontier.com/app/flow/ZbamNnObEWJY (2023-04-05)
* https://www.reddit.com/r/ErgoMechKeyboards/comments/1cbopy2/the_evathemed_split_keyboard/

![4715f42da885647af0bef7272f7a8c05-cover960](https://github.com/joric/jorne/assets/852547/bd51521b-61ae-4706-890c-dbebde21bb65)

#####  Nusumu

Nusumu is a new case, made from scratch, with Kunai used as an inspiration. The model is free and the shape and the topology is better than Kunai.

* https://www.printables.com/model/763144-nusumu-corne-keyboard-case
* https://www.reddit.com/r/ErgoMechKeyboards/comments/1ca2arw/nusumu_corne_keyboard_tented_case/

![nusumu_over](https://github.com/joric/jorne/assets/852547/f72dda49-342b-48a9-9fb3-da1cba1cb5ab)

#### Misc

Also I'd like to endorse a few very nice 3d-printed keyboards that use wireless controllers and ZMK, namely:

* https://github.com/Bastardkb/TBK-Mini (wireless: https://redd.it/mkibr1), PCBs are NOT opensouce https://bastardkb.com
* https://github.com/Bastardkb/Skeletyl (there's a tenting base in the [V2-tenting-base](https://github.com/Bastardkb/Skeletyl/tree/main/V2-tenting-base) branch)
* https://github.com/Bastardkb/Dactyl-Manuform-PCB-Plate

![bastardkb](https://github.com/Bastardkb/TBK-Mini/blob/master/pics/5.JPG?raw=true)

## Tilting/Tenting

What is tilting/tenting (from https://docs.splitkb.com/hc/en-us/articles/360019770320-What-are-tenting-and-tilting-):

![tilting-tenting](https://user-images.githubusercontent.com/852547/166423378-fba3ec24-da62-4984-a49f-9fae5c9d4382.png)

I do NOT recommend tiliting/tinting acrylic cases, they are prone to cracking. If you want to try them you'll need more screws:

* [M2 and M5 hexagon screws](https://aliexpress.ru/item/32970872802.html) (M5, 2 x 30mm and 2 x 16mm)
* [M5 hexagonal anti-loose nuts for tilting/tenting](https://aliexpress.ru/item/4000076297379.html)
* [Chicago screws](https://www.aliexpress.com/item/4000014718800.html) (M5x10mm), used as plugs if you're not using tilting/tenting.

3mm acrylic case, M2 countersink screws and 6mm standoffs, tenting made of M5 screws (2x30mm and 2x16mm).

![jorne-tenting](https://github.com/joric/jorne/assets/852547/91871075-f9e7-482e-ad6f-bfb3705063dc)

You may use Chicago screws to lay the case flat (screws are M5x10 mm, acrylic case 3 mm):

![Chicago](https://user-images.githubusercontent.com/852547/163886670-f06d07c8-b502-4599-8871-847d2157ee86.jpg)

There are a few solutions aside from tilted/tenting case:

### Ergodox-EZ Legs

* https://ergodox-ez.com/products/tilt-tent-kit (Ergodox-EZ legs, they cost $45 + shipping for a set of 6)

![](https://cdn.shopify.com/s/files/1/1152/3264/products/IMG_5672_x0x1_6c0cb3bc-c559-4826-9ee1-546a40739c80.jpg)

### Manfrotto Pocket Tripod

* https://splitkb.com/products/manfrotto-pocket-tripod (this is essentially a low profile photo tripod). People claim it's rigid.

![](https://cdn.shopify.com/s/files/1/0227/9171/6941/products/Unfolded.jpg)

Video:

[![](http://img.youtube.com/vi/5c4P5cO1tKk/hqdefault.jpg)](https://youtu.be/5c4P5cO1tKk)

* https://splitkb.com/collections/keyboard-parts/products/tenting-puck (tenting pucks for the tripod)

![](https://cdn.shopify.com/s/files/1/0227/9171/6941/products/Puck_Silver_Double.jpg)

### Speaker Bumpers

* https://www.amazon.com/Extender-Speakers-amplifiers-Appliance-Bumpers/dp/B07PDJ7T71 (self-adhesive tall bumpers)

![](https://i.imgur.com/8XDR46h.jpg)

### Phone Stands

![photo_2021-12-21_14-11-38](https://user-images.githubusercontent.com/852547/146903661-d3221068-cb46-4434-83bf-e38b8ababb05.jpg)

![photo_2021-12-21_14-11-23](https://user-images.githubusercontent.com/852547/146903692-6517f8b0-f735-499a-82f3-d8c249fdb015.jpg)

These stepless steel phone stands. The manufacturer is called "BSOON", the rest is from German Amazon so it probably won't help you much (assuming you're not in Germany). But it's also available on AliExpress. It's a very sturdy hinge, it holds ipad pro 12.9 without trouble.

* https://www.aliexpress.com/item/1005001861368415.html

Alternatives:

* https://www.aliexpress.com/item/1005003565110509.html (ugly one)
* https://www.aliexpress.com/item/1005002033463732.html (cheap one)

### Laptop legs

Foldable laptop/keyboard legs, sell on aliexpress for about $8 a 2 pcs set. Haven't tried but they look pretty neat.

* https://aliexpress.com/item/1005003557570061.html

![photo_2022-09-03_22-59-51](https://user-images.githubusercontent.com/852547/188283393-65e3dcc6-5947-4be2-83c1-1da053be68f0.jpg)

Double level ones:

* https://aliexpress.com/item/1005003844214485.html

![NILLKIN](https://user-images.githubusercontent.com/852547/188283488-72cd3e98-5643-481e-b093-e06427b2d925.jpg)

Another ones:

* https://aliexpress.com/item/1005002364217977.html

There are much more:

* https://aliexpress.com/wholesale?SearchText=laptop+legs

#### Totem

Legs used for the Totem keyboard (tenting version)

* https://github.com/BertPlasschaert/TOTEM-Tenting
* https://github.com/GEIGEIGEIST/TOTEM
* https://youtu.be/rvM2BthjEI4

![Screenshot 2024-09-21 124130](https://github.com/user-attachments/assets/871f06aa-2779-42c7-85aa-e08f19dab426)

You can just search for "Universal Laptop Stand Mini" on Aliexpress, they are very cheap (about $1-$2 a piece):

* https://aliexpress.com/item/1005005445341882.html
* https://aliexpress.com/item/1005005861392427.html
* https://aliexpress.com/item/1005006462062888.html

## Wrist Rests

### Deltahub

A fancy wrist rest, with its own instagram page. It costs 70 eur a pair:

* https://deltahub.io
* https://www.instagram.com/deltahub.io

![deltahub](https://user-images.githubusercontent.com/852547/154852628-1ccde8c2-97d0-4fa8-bb4e-3e08248bb73c.jpg)

### Other wrist rests

There are a lot of mouse pads and keyboard pads on Aliexpress that you can use as wrist rests. This one looks interesting but it's only for the right hand:

* https://aliexpress.ru/item/1005002329398554.html

![wrist-rests](https://github.com/joric/jorne/assets/852547/7595e01c-445e-47c6-8619-04cdaf47136e)

## Alternative layouts

### Watchman

There's super cool jian-like layout for crkbd by Absolute Watchman, you can use it for the original Corne.

![42Хватит всем](https://github.com/joric/jorne/assets/852547/5af7bc5a-8bb4-459a-ad60-2f818cfab9a8)

* https://github.com/aroum/Watchman-layouts

![](https://i.imgur.com/lEEkaxx.png)

Also see mini layouts for Ferris/A-Dux (34-key):

* https://github.com/manna-harbour/miryoku (36/34-key)
* https://github.com/ChuseCubr/mini-ryoku (34-key)
* https://github.com/aroum/keeper-layouts (34-key) by Watchman

## Keycaps

### Custom legends

Custom Cherry MX keycaps can be ordered on WASD website:

* http://www.wasdkeyboards.com/index.php/products/keycap-set/104-key-cherry-mx-keycap-set.html
* http://www.cy384.com/projects/atreus-keyboard.html (example design)

![atreus-keys](https://github.com/joric/jorne/assets/852547/5ea5ae71-c039-4138-b1b3-11e79917f762)
![atreus-revisited](https://github.com/joric/jorne/assets/852547/5218eaa9-e18b-47f0-ad79-ddc5a906c551)

Rolio46 keyboard uses custom MBK keycaps (choc profile) with backlighting:

* https://fkcaps.com/custom/FGE2DW (example design)
* https://github.com/MickiusMousius/Rolio46Keyboard (example keyboard)

![FGE2DW](https://github.com/joric/jorne/assets/852547/a556cb24-f001-40a4-a405-ce8e67b62a39)

![photo_2024-04-04_00-47-22](https://github.com/joric/jorne/assets/852547/aee6b879-7bff-4f9a-97ca-e4753f6eb6c9)

### DIY legends

You can do your own dye-sublimation using dye-sublimation toner and curling flat iron (video):

* https://youtu.be/jNZkzK4l0F8

![Screenshot (13)](https://github.com/joric/jorne/assets/852547/5525b51e-7fd8-463b-86ab-ba7c693232a6)

You can also do laser toner transfer using 3d printer with a laser etching mount:

* https://mysku.club/blog/diy/84746.html

You can also do black laser toner transfer the same way as you do DIY PCBs, it works just as well.

## Archive

Steel plates and other files moved to [[Archive]].

## Testimonials

* http://xahlee.info/kbd/corne_jorne_keyboard.html
* https://github.com/BenRoe/awesome-mechanical-keyboard
* https://habr.com/ru/post/526338/

## Links

I realized I didn't provide a list of keyboard generators and layout editors, so here they are:

* http://www.keyboard-layout-editor.com - (KLE) Most popular tool, exports to SVG
* http://builder.swillkb.com - plate and case builder
* https://kbfirmware.com - Keyboard Firmware Builder (makes QMK config, helps with handwiring)
* https://ergogen.cache.works - PCB/plate generator, used for as A.Dux and Sweep

Lesser known:

* https://github.com/soundmonster/samoklava PCB generator in github automation scripts
* https://keyboardsimulator.xyz - shows KLE layouts in 3d

## References

* Jorne software wiki: https://github.com/joric/qmk/wiki/jorne
* https://imgur.com/a/T2GXaLw Imgur album (lots of pictures!)
* [Official English Corne build guide by Foostan](https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md) (please read)
* [Corne build by pcbgogo, with pictures](https://www.pcbgogo.com/Ask/How_to_make_a_construction_process_of_open_source_ergonomic_Keyboard_PCB_project_.html) (could be useful)
* https://yushakobo.jp/shop/a01mc-00/ (spring headers)
* https://www.40percent.club/2016/07/diodes.html
* [Corne build manual by temofeev (russian)](https://temofeev.ru/info/articles/mekhanicheskaya-razdelnaya-ortolineynaya-besprovodnaya-klaviatura-corne-build-guide/)
* https://kbd.news/The-Japanese-duplex-matrix-1391.html (Japanese duplex matrix, not used, but just in case)
* [Гайд по корпусам для разработчиков электроники](https://formlab.ru/blog-page/199-razrabotke-korpusov) (FORMLAB 2023, Rus, PDF download form below)
* https://dtf.ru/u/970007-duhovnaya-nishanka/2954764-lyudi-realno-polzuyutsya-takimi-klaviaturami-i-schitayut-chto-vse-normalno

## Memes

<details>
<summary>Click to expand</summary>

![larger-corne](https://i.imgur.com/fxcWiB4.jpg)
<br>_Always check sizes before cutting (internal cutouts should be 14x14 mm)_

![larger-numpad](https://preview.redd.it/af3w24h5hie41.jpg?width=1024&auto=webp&s=6cbac82540386133ddfa27af9105ed624a237c3d)
<br>_Slightly larger 3x3 numpad, see [reddit](https://www.reddit.com/r/MechanicalKeyboards/comments/exoatw/i_ordered_acrylic_cuts_for_3x3_pad_but)_

![no-cutouts](https://user-images.githubusercontent.com/852547/181705172-11c45d1f-cb28-46e9-93f0-d51413d7e851.jpg)
<br>_Look, ma, no cutouts! (By ALLPCB, see https://github.com/joric/jorne/wiki/Free-PCBs)_

![cursed-moonlander](https://user-images.githubusercontent.com/852547/148458366-fe832893-8c88-426f-89c5-a4c47001a100.JPG)
<br>_Cursed 40% jorne-moonlander from @nevenkitasuno (this one is actually pretty cool, I approve)_

![photo_2021-11-24_10-42-34](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/250399113-f4f9935f-7454-4f51-8b73-1d7ef86b672b.jpg)
<br>_Твой билд Жорне - билд Жорне от Жорика._ (https://goo.gl/maps/G7M4n6TmQcnbDfieA)

![enZK-jOt7IE](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/276881737-da15025b-4e8c-4466-84ee-5bad267f1a29.jpg)
<br>_Ну что за пиздец! Как на этом в игры играть?_ 

![ortho](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/277973811-36d4164f-5fb4-46e2-9f50-5a76f9859e88.jpg)
<br>_Alice keyboard (Ортопедическая поебень), [Geekhack](https://geekhack.org/index.php?topic=95009.msg2587179#msg2587179)_

![photo_2020-03-16_16-53-56](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/287170801-4e0d584f-9d25-462c-a189-107c9f636165.jpg)
<br>_На этом можно в игры играть!_

![photo_2020-07-15_06-36-09](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/287170904-3c8acdc1-c224-4675-87e4-fc8790a45892.jpg)
<br>_Silent Hill_

![photo_2020-12-19_21-27-52](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/287170993-8f2b1e86-2ac2-4469-aeab-550730cb6c61.jpg)
<br>_Cyberpunk 2077 ([Jorne 3D printed case](https://www.thingiverse.com/thing:4690764))_

![photo_2020-12-15_19-29-29](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/287171506-740fd962-65c6-46de-a3be-80de9d9cca5b.jpg)
<br>_Cyberpunk 2077 ([MDR XB950BT Hinge - Now Solder Less](https://www.thingiverse.com/thing:2733958))_

![photo_2020-06-13_16-15-17](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/287171368-d03d60a4-b634-4a17-8744-a36d33c887fb.jpg)
<br>_Look how they massacred my boy_

![photo_2020-12-02_19-09-20](https://github-production-user-asset-6210df.s3.amazonaws.com/852547/287171781-662b2c1b-ab37-47d5-84da-14748440411e.jpg)
<br>_Dumang DK6 vs Klavaorg_

![photo_2024-04-29_17-12-35](https://github.com/joric/jorne/assets/852547/4220cf77-bb43-44c7-9e29-8586a64f655e)
<br>_Ice-cream-stick keyboards (from https://t.me/klavaorgwork/90128)_

![photo_2023-11-13_22-48-20](https://github.com/joric/jorne/assets/852547/fa85f91a-2a89-448b-9628-7a2ce15cf46c)
<br>_As seen by Klavaorg_

![photo_2024-01-10_19-30-30](https://github.com/joric/jorne/assets/852547/2d328046-59ef-4a8c-884c-5211336bbfbd)
<br>_Keyboard meetup in Vancouver, Matias factory_

![image](https://github.com/joric/jorne/assets/852547/81ce74f3-e9f3-4380-84e6-2bbad377d161)
<br>_jopian (original keyboard by @vandr0iy)_

![photo_2023-11-01_00-49-27](https://github.com/joric/jorne/assets/852547/77c29380-a003-4aa2-bbad-04d972813825)
<br>_[Manuform](https://geekhack.org/index.php?topic=46015.0) c номеронабирателем_

![U1dj8nq](https://github.com/joric/jorne/assets/852547/4e08d3c8-bdea-432f-a64c-33cf79bc6a32)
<br>_[Unprofessional! Remove Immediately!](https://www.reddit.com/r/MechanicalKeyboards/comments/4lw3ua/photos_i_brought_my_atreus_to_work/) (reddit)_

![atreus](https://github.com/joric/jorne/assets/852547/2ec1f57e-1dc5-40b2-b205-850244059b48)
<br>_Atreus vs thumbs_

![photo_2024-03-11_15-39-26](https://github.com/joric/jorne/assets/852547/1f10ae1f-71fb-466a-9de1-9b7a542e17ef)
<br>_Corne of the future! (Note the left display isn't even a display, it's a note holder.)_

![photo_2020-10-20_15-53-51](https://github.com/joric/jorne/assets/852547/a76a39a1-b1ac-43b2-b54b-ee219de5240a)
<br>_Почему у меня нет друзей ([nRFMicro soldering](https://github.com/joric/nrfmicro/wiki/Soldering#irons), [Клавиатуры и дизайн](https://tonsky.livejournal.com/321097.html), [Паять просто](https://habr.com/ru/articles/455244/))_

![hhkb](https://github.com/user-attachments/assets/79bfb90c-fe15-4527-9481-617e0961e987)
<br>_midjourney, нарисуй 40% hhkb (ххкб без цифр)_

[![](https://img.youtube.com/vi/eI4qHdzCdo8/0.jpg)](https://youtu.be/eI4qHdzCdo8)
<br>_[Почему Ergodox в 2019 - отстой](https://youtu.be/eI4qHdzCdo8) (Video)_

![Proto10b](https://github.com/user-attachments/assets/7f4bd71f-50b9-4893-972e-2d9781d332df)
<br>_https://github.com/pseudoku/ErgoWarp_

![warp](https://github.com/user-attachments/assets/52bd2df0-1a65-448c-92b4-04dbc393d399)
<br>_[It's not even my final form!](https://www.reddit.com/r/MechanicalKeyboards/comments/b9k9s5/warp/) (Reddit)_

![g8cqayvhopva1](https://github.com/user-attachments/assets/efda8802-65ba-4584-83b4-45f7c6be2e0e)
<br>_[Anyone tried the ErgoWarp?](https://www.reddit.com/r/ErgoMechKeyboards/comments/12wbog1/anyone_tried_the_ergowarp/) (Reddit)_

![photo_2022-08-31_19-23-43](https://github.com/user-attachments/assets/6374fa00-2067-4487-9e84-162793097d2f)
<br>_Only chavs wear Marks & Spencer jackets https://en.wikipedia.org/wiki/Neil_Bratchpiece_

![smaller_ass](https://github.com/user-attachments/assets/80094cf2-6ff2-4443-a894-4629240ce19b)
<br>_Some infographics on HHKB 2019 classic and hybrid models: Big ass ([Deskthority](https://deskthority.net/viewtopic.php?p=456948#p456948))_

![hunchback](https://github.com/user-attachments/assets/14190b40-3e5e-449a-b486-9841db006866)
<br>_Quasimodo vs Esmeralda ([Deskthority](https://deskthority.net/viewtopic.php?p=456948#p456948))_

![zoomer](https://github.com/user-attachments/assets/4b3a2ba6-3289-4628-be8a-f266de73b4a5)
<br>_Boomer + zoomer ([Deskthority](https://deskthority.net/viewtopic.php?p=456948#p456948))_

![j6mrve8ohhrc1](https://github.com/user-attachments/assets/efcdf48d-1813-427e-8009-a3f1b2bef330)
<br>_I make a dongle display for my retro Cygnus keyboard ([Reddit](https://www.reddit.com/r/ErgoMechKeyboards/comments/1brjqy0/i_make_a_zmk_keyboard_macintosh_dongle_display/)) ([Github](https://github.com/rain2813/zmk-cygnus-oled))_

![photo_2024-04-05_20-09-07](https://github.com/user-attachments/assets/11314b09-de2f-4806-b0fe-42f447042bee)
<br>_Enki natural environment ([Telegram](https://t.me/kbdAE/5353))_

![photo_2021-08-31_09-39-02](https://github.com/user-attachments/assets/11ac054a-9276-4e12-945a-744813b5f757)
<br>_Why it doesn't work I wonder ([Telegram](https://t.me/toxickb/1853))_

</details>
