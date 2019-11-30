## Build log

* 2019-11-29 Ordered 4 half-sets ([jorne-simple.dxf](https://github.com/joric/crkbd/raw/jorne/dxf/jorne-simple.dxf), 154x154mm) on elecrow ($12.30 + $9.48 shipping)
* 2019-11-21 Got into ahother Xah Lee show https://youtu.be/2dHDCgz9PRo?t=1987
* 2019-11-18 Got mentioned in the article http://xahlee.info/kbd/corne_jorne_keyboard.html
* 2019-10-31 Repository renamed from crkbd to jorne, added wiki
* 2019-10-28 Got into Xah Lee live show, https://youtu.be/7ix1l3GHVdY?t=2116
* 2019-10-10 Received 3mm black acrylic cases from Elecrow (took 20 days)
* 2019-10-09 Uploaded a video, [Jorne Keyboard vs Trackpoint Module](https://youtu.be/n0glg52_nSw), see [[Trackpoint]]
* 2019-09-16 Fixed LED holes in the Jorne Cherry 2.0 board, pushed to version 2.1
* 2019-09-10 Firmware ported to Crkbd layout: https://github.com/joric/qmk/wiki/jorne
* 2019-08-30 Ordered 5 black acrylic cases from Elecrow (costed $35 total)
* 2019-08-22 Ordered hotswap Jorne Cherry PCB 2.0 version from JLCPCB
* 2019-08-21 JLCPCB issues with the second "design" (see [JLCPCB rant](https://github.com/joric/jorne/wiki/Status#jlcpcb-rant))
* 2019-07-15 Fixed mounting holes in Jorne Classic 2.0, pushed to version 2.1
* 2019-07-08 Uploaded a video, [Jorne Keyboard Classic v2.0 vs nRFMicro 0.03](https://youtu.be/MHdYclGr3EE)
* 2019-07-06 Github repository went public (https://github.com/joric/jorne/)
* 2019-07-05 Uploaded a video, [Jorne Keyboard Classic v2.0 PCBs](https://youtu.be/JKPftgYVeUQ)
* 2019-07-04 Asssembled Jorne Classic 2.0 with choc switches and nRFMicros
* 2019-07-03 Got Jorne classic 2.0 PCBs from mail
* 2019-06-19 Created a private Jorne repository with Jorne Classic 2.0

## TODO

* ALLPCB version with embedded trackpoint/trackball/nrfmicro daughter PCBs
* Extra mosfet circuit for cutting power off RGB LEDs and OLED screen
* Maybe use double-row (4x2) header for OLED (Pro Micro still has 4 unused GPIOs)
* Li-Po battery header
* Speaker header
* Larger mounting holes for Nylon standoffs (?)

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

## JLCPCB Rant

Added two nRFMicro boards to the gerbers, NO other changes.

To merge your boards, start pcbnew by itself without starting the entire KiCad application. Then open one of the .kicad_pcb files. Then, use the "File" - "Append Board" command to bring in another PCB layout, edit edge cuts and plot the gerbers.

![picture](https://github.com/joric/crkbd/raw/jorne/images/jorne-cherry-nrfmicro-2.1.png)

JLCPCB apparently treats those two as separate designs and asks for additional $24.

```
from: support@jlcpcb.com

Dear client, thank you for your email.
After checking your file there are 2 different designs in your file.
Due to our company policy, if you have more than 1 design we will charge you extra fee.
And if you wanna pass the system and don't wanna to pay for the extra fee,
I suggest you remove the slot between the 2 boards.

> I was trying to manufacture prototype boards using attached gerbers (also see the
> picture https://i.imgur.com/qTdJm5N.jpg). The PCB got suspended (probably because
> I added my nRFMicro board to the design) despite all those parts are complimentary.
> It's impossible to distinguish those 2 (or 4?) separate designs automatically,
> so I assume human factor, the auditor is just trying to earn some money for the company.
>
> So far I've cancelled the order and refunded the money.
> I'm not going to reorder two bords separately so your auditor just've lost a bunch
> of money instead of saving them.
>
> Could you please tell me how to place those boards properly to pass the audit?
> I wouldn't really like to cut the boards with scissors or something,
> because 1 milled slot doesn't really cost anything and that would be highly illogical
> and weird for the users who would try to order those opensourced boards using JLCPCB.
```

I had to remove miling slot between two different "designs" as stated here: https://support.jlcpcb.com/article/49-pcb-panelization.
They suggest then to use something sharp to cut a groove and break the daughter board off.

**Upd:** Apparently that was not enough, I'm still getting "suspended". **DO NOT ORDER** combined "designs" on JLCPCB, you will lose your coupons on cancelled orders. ALLPCBs might be okay though, as they don't really mind different "designs" as long as it fits PCB's width and height.

## Pro Micro socketing

Pro Micro's MicroUSB is prone to breaking off. I am using [3.5mm headers](https://www.aliexpress.com/item/32888288845.html) with thick pins. Also I've tried [spring pin headers](https://yushakobo.jp/shop/a01mc-00/) (no soldering), but they're expensive (4 pcs cost $20 with shipping).

* http://www.40percent.club/2018/03/sockets.html (article about sockets)
* http://www.40percent.club/p/socketing-pro-micro.html (another article)
* https://yushakobo.jp/shop/a01mc-00/ (spring pin headers, ship via [zenmarket.jp](https://zenmarket.jp))
