Welcome to the Jorne keyboard wiki! Also see my [nRFMicro](http://github.com/joric/nrfmicro/wiki), [Jorian](https://github.com/joric/jorian/wiki) and [QMK](https://github.com/joric/qmk/wiki) wikis.

Jorne is an extended [Corne](https://github.com/foostan/crkbd) with extra keys for brackets and international layouts (100% original Corne if keys snapped off).

* Firmware is here: https://github.com/joric/qmk/wiki/jorne, hardware is here: https://github.com/joric/jorne
* Wiki articles in reading order: [[Cases]], [[Legs]], [[Pads]], [[Keycaps]], [[Displays]], [[Tracking]], [[Topre]], [[Free PCBs]], and [[Memes]].

Also see [Dark Matter](https://youtu.be/ZPc1X_WpiRA), [Nijuni](https://github.com/krikun98/nijuni), [Chokofi](https://github.com/krikun98/chocofi), [Khonsu](https://github.com/snark013/khonsu), [Corne-UL](https://github.com/petejohanson/crkbd/tree/board/corne-ultralight/corne-ultralight), [Corne v4 PME](https://github.com/klouderone/cornev4promicroedition), [Ergonaut One](https://github.com/ergonautkb/one) ([XIAO](https://github.com/joric/nrfmicro/wiki/alternatives#xiao)), [PNCATEHO](https://github.com/aroum/PNCATEHO), [Lapka](https://github.com/braindefender/lapka), and [Mriya](https://github.com/themaxbang/MRIYA).


## TL;DR
Consider a prebuilt Corne from [Aliexpress](https://aliexpress.com) first (search for Corne Keyboard). As of mid-2024 there are plenty (even wireless). Or, download PCB gerbers here: [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) Upload to [JLCPCB](https://jlcpcb.com) (default settings, 1.6mm 2-layer PCB, 5 or 10 pcs), pay something. Read [nRFMicro](https://github.com/joric/nrfmicro/wiki) wiki. Order parts on Aliexpress. Get the mail. You can snap off pinky keys and use Corne case, if needed. Ordering PCBs in the sanctioned countries: [NextPCB](https://www.nextpcb.com/) (redirects to [Aliexpress](https://aliexpress.ru/item/1005007581555445.html)), [PCBWave](https://www.pcbwave.com)  (supports MIR), [Telegram](https://t.me/devAlphaSierra/359).

## Disclaimer

_Like I said, you can go to the moon without a computer, so, you know, the thing we are talking about is 40% keyboard, which means only 40 keys. It's very hard to type Chinese, Japanse, Russian with 40% keyboard. It's like doubling your work. Yeah, you can. But if you need to type that two hours a day you gonna see a doctor within a month._ ([Xah Lee](https://youtu.be/7ix1l3GHVdY?t=2116))

[![jorne_keyboard_2019-11-21_9skmn](https://user-images.githubusercontent.com/852547/178308360-b524a0ab-d786-4eb5-a4a7-77a7b2f412fe.jpg)](http://xahlee.info/kbd/corne_jorne_keyboard.html)

## Versions

There are 3 versions of Jorne (all versions are 44 keys, RGB, MX spacing):

* [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) - reversible PCB, soldering only (no hotswap), Cherry MX or Kailh LP, north-facing. Cheapest.
* [jorne-cherry-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-2.1-gerbers.zip) - reversible PCB, hotswap only (needs Cherry MX sockets, no LP support), north-facing.
* [jorne-cherry-3.0-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-3.0-gerbers.zip) - non-reversible PCBs (left / right), hotswap only (Cherry MX, no LP support), south-facing.

The main idea behind Jorne is that it turns into Corne (same schematic/dimensions) if you snap the extra keys off.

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
![Pro Micro](https://ae01.alicdn.com/kf/H6a44f31e315d491884e76b8e781cf810E/TENSTAR-ROBOT-Pro-Micro-With-the-bootloader-Black-Blue-ATmega32U4-5V-16MHz-Module-controller-Mega32U4-leonardo.jpg_640x640.jpg)|Pro Micros (18mm wide, need 2). Black MicroUSB (recommended) and blue USB-C are compatible with the [Spring pin headers](https://github.com/joric/nrfmicro/wiki/Sockets#spring-pin-headers), purple USB-C and blue MicroUSB are not (holes >0.85mm). Large blue USB-C [don't support C-C cables](https://github.com/joric/jorne/issues/19). Also see [Alternatives](https://github.com/joric/nrfmicro/wiki/Alternatives). | 2 | [Aliexpress](https://www.aliexpress.com/item/32840365436.html)
![OLED](https://ae01.alicdn.com/kf/H2072a0f30d894c9491adf17a51592eb0z/0-91-inch-OLED-module-0-91-white-Blue-OLED-128X32-OLED-LCD-LED-SSD1306-Display.jpg)|White OLED screens, 128x32, cost about $1.50 a pcs. Also see nice!view display on Aliexpress [here](https://aliexpress.com/item/1005007797630509.html). Also see [[Displays]] article. |2|[Aliexpress (Great-Wall)](https://www.aliexpress.com/item/32798439084.html)
![Headers](https://ae01.alicdn.com/kf/HTB1fBQzJ3aTBuNjSszfq6xgfpXaq/5Pcs-2-54mm-Female-Header-PH3-5-5-5-7-7-1-8-5mm-Straight-1X40P.jpg)|3.5mm pin headers to hotswap displays and Pro Micros. Optional. Also see [Sockets](https://github.com/joric/nrfmicro/wiki/Sockets).|2|[Aliexpress ($2.99/5)](https://www.aliexpress.com/item/32899635835.html) [Aliexpress ($4.99/10)](https://www.aliexpress.com/item/32888288845.html)
![1N5819 SOD-123](https://ae01.alicdn.com/kf/H123c319600024bce842f40f5857b6fb5W/100pcs-SMD-diode-0805-SOD-123-1N5819-1N4007-1N4148-SOD123-SOD-323-1206-1N4148WS-1N5819WS-B5819WS.jpg_Q90.jpg_.webp)|1N4148 diodes ([LL4148](https://aliexpress.com/item/32761525337.html) substitute in SMD package). I use small 1N5819 in SOD-323 both in Jorne and nRFMicro, they work fine. You can use large 1N4148 in SOD-123, they're much easier to solder.|44|[Aliexpress (Yanxy)](https://www.aliexpress.com/item/32849879904.html)
![TRRS](https://ae01.alicdn.com/kf/HTB1gGGbpYsTMeJjy1zcq6xAgXXa4/20PCS-DIP-PJ320A-3-5MM-Headphone-Audio-Socket-PJ-320A-PJ320-PJ-320-4-pins-Audio.jpg)|TRRS sockets, PJ-320A. About $1.32/20. See pinout here: [TRRS](#trrs).|2|[Aliexpress (black)](https://www.aliexpress.com/item/32368285821.html) [Aliexpress (white)](https://www.aliexpress.com/item/4001057809352.html)
![Buttons](https://ae01.alicdn.com/kf/H2b369d1911694d7d9019adbb523c49512/30pcs-2-Pin-DIP-Light-Touch-Keys-Keyboard-3-6-4-3-Panel-PCB-Momentary-Tactile.jpg)|DIP 3x6x4.3mm tactile button. Also [side buttons](https://aliexpress.ru/item/32902763037.html) if you prefer those.|2|[Aliexpress (black/white)](https://www.aliexpress.com/item/1005002490728099.html)
![TRRS Cable](https://ae01.alicdn.com/kf/H4e94bcddf6534a07b20ea0ee07bbac52Q/3-5mm-TRRS-4-Pole-90-Male-Angled-to-3-5mm-Angled-3-Ring-Male-Jack.jpg)|TRRS Cable, Angled, 30cm, $0.69 a pcs (15 cm may be a little bit too short). Note that any TRS 3-pin audio cable is ok, so this is optional. |1|[Aliexpress (search)](https://aliexpress.ru/wholesale?SearchText=trrs+cable)
![Bumpons](https://ae01.alicdn.com/kf/HTB1UIuhKh1YBuNjy1zcq6zNcXXaq/100pcs-set-Silicone-Pad-Self-Adhesive-Feet-Bumpers-Clear-Semicircle-Bumpers-Door-Cabinet-Drawers-Buffer-Pads.jpg)|Black 3m bumpons for legs (8x2mm), also clear ones, they sell for about $1.30/100 pcs.|10|[Aliexpress (search)](https://aliexpress.ru/wholesale?SearchText=Self+Adhesive+Round+Silicone+Rubber+Bumpers)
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

See https://github.com/joric/nrfmicro/wiki/Sockets

## Build guide

See Corne (Helidox) build guides (the PCB is the same, except pinky key that can be snapped off).

* https://likipiki.gitlab.io/posts/jornebuild Гайд по сборке клавиатуры Jorne (Russian)
* https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md
* https://thomasbaart.nl/2018/11/26/corne-keyboard-helidox-build-log

### Diodes

There are a few types of diodes (rectifying, switching, schottky, etc). Keyboard matrix is pretty slow and works with any type, except LEDs (if you'd find a LED with a forward voltage of less than 0.9V it would work as well).

_According to the AtMega32U4 [datasheet](http://www.atmel.com/Images/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf), at a Vcc of 5volts, for a pin to read as low it must be below 0.9volts. To read as high it must be over 1.9volts. When a switch is pressed that column (data pin) is pulled to ground through the diode and should read as low. When no switch is pressed that column remains in a high state, pulled to Vcc through a built in resistor. The 4 rectifying diodes all pull the voltage down to below 0.9volts. The two LEDs do not._ ([40% Keyboards: Diodes](https://www.40percent.club/2016/07/diodes.html))

BYV10-40 | 1N34A | 1N4148 | 1N4001 | Red LED | White LED
---|---|---|---|---|---
![image](https://github.com/user-attachments/assets/07d84997-7a26-4457-878a-7705b7ddb0cd)|![image](https://github.com/user-attachments/assets/571ad913-5904-41bc-a106-d6c6a25a5497)|![image](https://github.com/user-attachments/assets/f26e5fbc-44e6-4714-baea-da08400bb604)|![image](https://github.com/user-attachments/assets/d97ce4b2-d927-4f1b-b857-9a545737333f)|![image](https://github.com/user-attachments/assets/a13907a0-1519-4c50-be56-ae2190096ff7)|![image](https://github.com/user-attachments/assets/08c89a21-4f05-47b2-9a19-dd46a89a90cc)

I use S4 (1N5819), got a LOT of them from nRFMicro. The cheaper substitutes would be T4 (1N4148) or M4 (1N4004) diodes.

_Did some very rough numbers,  I think with 10k keypresses a day, you’d expect a loss of about 0.263 mAh with the 1N4148 and 0.131 mAh with the 1N5819, just from the forward voltage drop (not considering reverse leakage). Depending on how scanning is handled, I’d estimate reverse leakage in the 0.2–0.5 mAh/day range in a worst-case scenario for the 1N5819._ ([Discord](https://discord.com/channels/719497620560543766/1157825408130101349/1370020440923312178))

TL;DR: apparently 1N5819 leaks more due to its 1000x larger reverse leakage (1 mA for 1N5819 vs 1uA for 1N4148).

* If the diode is mostly in forward conduction (e.g., active keyboard use), the 1N5819 is more efficient.
* If the diode is reverse-biased most of the time (e.g., standby/low-activity), the 1N4148 might save more energy.

Also see reddit: https://www.reddit.com/r/ErgoMechKeyboards/comments/1i9hmt5/choosing_diodes_1n4148_vs_1n5819/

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

* Q: Do I need TRRS (4-pin) cable?
* A: FUCK NO. Since [Helix](https://github.com/qmk/qmk_firmware/tree/master/keyboards/helix) (2020) all splits (except [Ergogen](https://ergogen.xyz/), i.e. [A.Dux](https://github.com/tapioki/cephalopoda/tree/main/Architeuthis%20dux)) use duplex serial, so TRS (3-pin) cable is enough.

MJ-4PP-9 (TRRS socket, I use PJ-320A as a substitute) pinout is counterintuitive, so here is a picture:

![trrs-update](https://github.com/user-attachments/assets/c70acabe-60c5-46eb-a779-83d3c0f8d53b)

So, as you can see, unless firmware forces i2c communication, we only need pins BCD (234), namely DATA, GND and VCC.

On some Ergogen keyboards (e.g. [A.Dux](https://github.com/tapioki/cephalopoda/tree/main/Architeuthis%20dux)) TRS cables short VCC and GND together, there's no fix because the narrow (symmetric) footprint used there already shorts Sleeve and Tip so on TRS we only get 2 pins total. See issue [#15](https://github.com/tapioki/cephalopoda/issues/15).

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

10 reversible PCBs (2.1) cost $15.10 (Feb 2021):

![](https://i.imgur.com/95nBuWA.png)

5 reversible PCBs cost just $9:

![](https://i.imgur.com/2BXaK5M.png)

#### Issues

Since Mar 9 2021 they ocassionally want charge extra $6 for "3 designs", depending of the reviewer:

![](https://i.imgur.com/6TNvPf8.jpg)

Don't pay them! Say there's one design, and they need to look once more, it usually helps. They can't charge money if there are common connections between segments.

#### FR4 plates

You can also order FR4 top and bottom plates in the same order, it's probably the cheapest way to make a hotswap version (hotswap needs 1.5 mm plate to snap onto). Ambient won't be as bright as with acrylic but still visible.

![](https://i.imgur.com/Tj88tbv.jpg)

**WARNING. As of 14 May 2020, JLCPCB occasionally fails audit on FR4 top plates** _("Hi Sir , please kindly note the space between with slot need 3mm at least , thanks")_. They complain about these connections:

![](https://i.imgur.com/LEryMqJ.png)

Note if you cancel the order you lose the shipping coupons **"So sorry to bother you, if the coupon was canceled, we can't refund it"**.

To fix that, they suggest attaching a note **"please process my order with the connection less than 3mm, i will not make the complaint if there are any problem after it finish"** in the PCB ordering form before putting it into the basket. I just asked them to proceed by email and it worked but it's better to attach the note beforehand.

* [jorne-top-plate-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-top-plate-gerbers.zip)

![](https://github.com/joric/jorne/raw/jorne/images/jorne-top-plate.png)

* [jorne-bottom-plate-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-bottom-plate-gerbers.zip)

![](https://github.com/joric/jorne/raw/jorne/images/jorne-bottom-plate.png)

### AllPCB

* https://www.allpcb.com/online_pcb_quote_new.html

Makes aluminum plates for cheap ($1.7 a pcs plus shippping). Read more about aluminum PCBs here: https://www.allpcb.com/pcb/aluminum_substrate.html

**New!** You can now order aliminum plates on [JLCPCB](https://jlcpcb.com)!

It's [the very same](https://i.imgur.com/wSkKd1G.jpg) material [keeb.io](https://keeb.io/) used in [nyquist plates](https://keeb.io/collections/cases-plates/products/stainless-steel-nyquist-plates).
They are NOT REVERSIBLE so you'd have to order left and right plates separately (they are 1.5mm raw aluminum on one side and 0.1mm dielectric layer with copper and mask on the other side). I only have design files for the FR4 substrate so you'd have to do the aluminum version yourself.

![](https://i.imgur.com/iHIoq3L.jpg)

## References

### Pictures

* https://imgur.com/a/T2GXaLw Imgur album (lots of pictures!)

### Guides

* [Official English Corne build guide by Foostan](https://github.com/foostan/crkbd/blob/master/corne-classic/doc/buildguide_en.md) (please read)
* [Corne build by pcbgogo, with pictures](https://www.pcbgogo.com/Ask/How_to_make_a_construction_process_of_open_source_ergonomic_Keyboard_PCB_project_.html) (could be useful)
* [Corne build manual by temofeev (russian)](https://temofeev.ru/info/articles/mekhanicheskaya-razdelnaya-ortolineynaya-besprovodnaya-klaviatura-corne-build-guide/)
* [Гайд по корпусам для разработчиков электроники](https://formlab.ru/blog-page/199-razrabotke-korpusov) (FORMLAB 2023, Rus, PDF download form below)
* [Corne инструкция по сборке раздельной механической клавиатуры by devpew (russian)](https://devpew.com/blog/corne-rus/)

### Testimonials

* http://xahlee.info/kbd/corne_jorne_keyboard.html
* https://github.com/BenRoe/awesome-mechanical-keyboard
* https://habr.com/ru/post/526338/

### Keyboard Editors

* http://www.keyboard-layout-editor.com - (KLE) Most popular tool, exports to SVG
* http://builder.swillkb.com - plate and case builder
* https://kbfirmware.com - Keyboard Firmware Builder (makes QMK config, helps with handwiring)
* https://ergogen.cache.works - PCB/plate generator, used for as A.Dux and Sweep
* https://github.com/soundmonster/samoklava PCB generator in github automation scripts
* https://keyboardsimulator.xyz - shows KLE layouts in 3d

### Miscellaneous

* https://yushakobo.jp/shop/a01mc-00/ (spring headers)
* https://www.40percent.club/2016/07/diodes.html
* https://kbd.news/The-Japanese-duplex-matrix-1391.html (Japanese duplex matrix, not used, but just in case)

### Split Keyboard Databases

* https://golem.hu/boards/ Split keyboard database
* https://github.com/diimdeep/awesome-split-keyboards/ Awesome Split Keyboards

## Archive

Moved to [[Archive]].

## Cases

Moved to [[Cases]].

## Keycaps

Moved to [[Keycaps]].

## Memes

Moved to [[Memes]].
