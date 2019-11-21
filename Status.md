## Build log

* 2019-11-21 Sold an assembled Jorne classic with silent reds and black acrylic
* 2019-10-31 Repository renamed from crkbd to jorne, added wiki
* 2019-10-10 Got 3mm black acrylic cases from Elecrow (took 20 days)
* 2019-10-09 Uploaded a video, [Jorne Keyboard vs Trackpoint Module](https://youtu.be/n0glg52_nSw), see [[Trackpoint]]
* 2019-09-16 Fixed LED holes in the Jorne Cherry 2.0 board, pushed to version 2.1
* 2019-09-10 Firmware ported to Crkbd layout: https://github.com/joric/qmk/wiki/jorne
* 2019-08-30 Ordered 5 black acrylic cases from Elecrow (costed $35 total)
* 2019-08-22 Ordered hotswap Jorne Cherry PCB 2.0 version from JLCPCB
* 2019-08-21 JLCPCB issues with the second "design" (see JLCPCB rant in [[Archive]])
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

