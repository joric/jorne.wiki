### ALLPCB.com

Totally free PCBs on https://allpcb.com (free shipping also). 100x150mm 5 pcs allowed (5 x 0.015 m^2), enough for 5 Jorne v2.1.

* https://www.allpcb.com/activity/free-pcb-prototype-2021.html (since June 2021, 1 coupon/month for every user).

How to order: download [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip), go to https://allpcb.com use dimensions 93 x 154 mm, 5 pcs, click "Quote" it should bring you to the "order now" button (you can choose mask first but it's limited to white or green color only):

![image](https://user-images.githubusercontent.com/852547/126593330-bd4b23c4-ac53-47ad-b347-3e5625c25829.png)

* In the comment form write something like "do not add extra metallization, cut over PTH"
* When you add the order to the basket you can upload gerbers.
* Audit takes about a hour. You pay nothing! They sometimes even put +1..2 extra PCBs.

You can also order classic Corne 2.1 PCBs from crkbd [releases](https://github.com/foostan/crkbd/releases/tag/corne-cherry-v2.1.0) section, (dimensions are 92 x 134 mm).

Issues:

* "Upload failed, please do not split same PCB design into two orders" - try to repack gerber files or rename them.
* "The hole is on the slot. Should we make as PTH or NPTH?", say "do not add extra metallization, cut over PTH".

The reason they ask for extra metallization is this, you can assure them it's okay to cut over the PTH (Plated) hole and leave
slots as is (Non-Plated, NPTH):

![image](https://user-images.githubusercontent.com/852547/126597297-4ef687d4-2548-4725-8cc8-8693a39eff96.png)
