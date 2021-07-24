### ALLPCB.com

100x150mm 5 pcs allowed (5 x 0.015 m^2), enough for 5 Jorne v2.1. **It's totally free, free shipping also. You pay nothing!**

You can also order aluminum PCBs but they are limited to 100x100 mm for some reason. FR4 PCBs can be up to 100x150 mm.

* https://www.allpcb.com/activity/free-pcb-prototype-2021.html (since June 2021, 1 coupon/month for every user).

Gerbers available for ordering are Jorne 2.1 and Corne 2.1 (V3 PCBs are too large, also no panelization supported).

(You upload gerbers in the very end when you add the order to the basket.)

* [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) Jorne-classic 2.1 (93 x 154 mm)
* [jorne-cherry-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-2.1-gerbers.zip) Jorne-hotswap 2.1 (93 x 154 mm)
* [corne-classic-gerber.zip](https://github.com/foostan/crkbd/releases/download/corne-classic-v2.0.0/corne-classic-gerber.zip), Corne-classic 2.1 (93 x 134 mm)
* [corne-cherry-gerber.zip](https://github.com/foostan/crkbd/releases/download/corne-cherry-v2.1.0/corne-cherry-gerber.zip), Corne-hotswap 2.1 (93 x 134 mm)

Go to https://allpcb.com, use given dimensions, 5 pcs, click "Quote" it should bring you to the "order now" button (you can choose mask first but it's limited to white or green color only):

![image](https://user-images.githubusercontent.com/852547/126593330-bd4b23c4-ac53-47ad-b347-3e5625c25829.png)

* In the comment form write something like "do not add extra metallization, cut over PTH"
* Use HK shipping, DHL shipping sometimes fails. Try VPN if you're not getting free stuff.
* Audit takes about a hour. They sometimes even put +1..2 extra PCBs.

**Issues**

* "Upload failed, please do not split same PCB design into two orders" - try to repack gerber files or rename them.
* "The hole is on the slot. Should we make as PTH or NPTH?", say "do not add extra metallization, cut over PTH".

The reason they ask for extra metallization is this, you can assure them it's okay to cut over the PTH (Plated) hole and leave
slots as is (Non-Plated, NPTH):

![image](https://user-images.githubusercontent.com/852547/126597297-4ef687d4-2548-4725-8cc8-8693a39eff96.png)
