These are mostly old, outdated files. Use [[Home]] page or repo readme https://github.com/joric/jorne

## Archived case files

In case Inkscape-compatible dxfs don't work for you, here's an archive in .ai (and other) formats:

* Simple case:
[top-bottom-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/top-bottom-jorne.ai)
| [top-bottom-jorne.dxf](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/top-bottom-jorne.dxf)

![top-bottom-jorne.png](https://github.com/joric/crkbd/raw/jorne/images/top-bottom-jorne.png)

* Tilting-tenting case:
[tilting-tenting-jorne.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.ai)
| [tilting-tenting-jorne.dxf](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/tilting-tenting-jorne.dxf)

![tilting-tenting-jorne.png](https://github.com/joric/crkbd/raw/jorne/images/tilting-tenting-jorne.png)

* Metal plate (14.00mm cutouts):
[top-bottom-jorne-plate.ai](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/top-bottom-jorne-plate.ai)
| [top-bottom-jorne-plate.dxf](https://github.com/joric/crkbd/raw/jorne/corne-classic/acrylic_plate/top-bottom-jorne-plate.dxf)

![top-bottom-jorne-plate.png](https://github.com/joric/crkbd/raw/jorne/images/top-bottom-jorne-plate.png)

## PCB Modification in Kicad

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

**Upd:** Apparently that was not enough, I'm still getting suspended. **DO NOT ORDER** combined "designs" on JLCPCB, you will lose your coupons on cancelled orders. Elecrow/ALLPCBs might be okay though, as they don't really mind different "designs" as long as it fits PCB's width and height.

### Jorne Classic 2.0

**WARNING** no mounting holes and ground zones in this revision (lost in conversion). See 2.1 boards in the [hardware repository](https://github.com/joric/crkbd/tree/jorne).

(file deleted from the repository)

![](https://github.com/joric/crkbd/raw/jorne/images/jorne-classic-2.0.png)

### Plated cutouts

You can modify the plate to make plated cutouts for switches using JLCPCB, if you convert them to oval slots.

* https://github.com/Uselessful/kukozhpad/blob/master/case/hybrid_plate.kicad_pcb

![](https://i.imgur.com/tcnPELC.png)

Plated cutouts are much more durable than exposed FR4 and generally look nicer.

![](https://i.imgur.com/hAyWjqU.png)

It's been confirmed a few times that it works with JLCPCB. You'd still have to break off the tabs though.

**Upd**. It doesn't work anymore. They want slots to be 6 mm max, it's 13 mm. They don't even want to charge extra.

![](https://i.imgur.com/k9D6qiE.jpg)

## Jorne Firmware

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


