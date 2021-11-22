This article is about free FR4/Aluminum PCBs, see [[Home#elecrow]] for cheap acrylic.

## ALLPCB

**Up to 100x150mm, 5 pcs allowed (enough for 5 Сorne v2 PCBs). It's totally free, with free shipping. You pay nothing!**

### Instructions
Go to this address: https://allpcb.com/online_pcb_quote_new.html

* Do not upload gerbers just yet. You upload gerbers in the very end when you add the order to the basket.
* Enter PCB dimensions (up to 100x150), 5 pcs, choose PCB mask color (limited to "Cold white" and "green" only).
* Click "Quote" it should bring you to the "free" order with the "order now" button. Click the button.

![image](https://user-images.githubusercontent.com/852547/126593330-bd4b23c4-ac53-47ad-b347-3e5625c25829.png)

Shipping is free also (use HK shipping). Now you can upload your gerbers, submit the order and wait for the audit.

* Since 2021-11-17 they started rejecting boards >150 mm (fixed the form also, passes only if you set it to 150). Try tiring them out, write in the description that you won't pay because your boards fit the area limitation of 0.075 m^2. They could eventially give up, depending of the reviewer. If you don't feel like arguing - order smaller boards, like Corne.

* You can't order more than 5 pcs, but people almost always get +1 or +2 extra PCBs as a bonus (I got 11 pcs once).

* If you're ordering Corne/Jorne with metallized holes on the slots, they could ask "**The hole is on the slot. Should we make as PTH or NPTH?**". Just write in the order form beforehand: "**I don't need extra metallization on the slots, just cut them through the holes (you may remove metallization from holes on the slots if necessary).**"

* If upload form says "**split different designs into different orders**" or something like that, add an extra file to the zip (e.g. readme.txt) to change the file crc. They don't like manufacturing the same files from the different users.

* Since 2021-10-10 there's that thing pops up in the end "**According to tariff regulations, Free Prototype orders also require the recipient to pay customs clearance fees of about $25. Please confirm that you can accept the order**". Just accept it (you won't be charged, customs never charge for the small batches).

### Details

Size shouldn't exceed 0.075 m^2 for 5 pcs сombined (by area) so max square PCB is actually ~122x122 mm, sqrt(0.075/5).

* https://www.allpcb.com/activity/free-pcb-prototype-2021.html (since June 2021, 1 coupon/month for every user).

You may register with my referral link, though it's NOT required, you allegedly get [$30 welcome coupons](https://www.allpcb.com/faq/135.html) so it's a win-win.

* https://www.allpcb.com/?Mb_InviteId=55853

You may use different emails with the same shipping address (some people got 3 free orders) though I'm not encouraging it.

Coupons look like this, they are listed under https://allpcb.com/newmember/coupon. You get one coupon a month, they recharge in the beginning of each month, e.g. this got recharged at 2-nd of August.

![image](https://user-images.githubusercontent.com/852547/128603410-9b70cdc6-8e22-4f96-957a-5ed3389541c1.png)

### Coupons

* 2021-09-02 I didn't get a free prototyping coupon for September 2021 (but I got it for October). Apparently there's a new rule, at least one payment for the last 6 months. New accounts still get coupons. May be a bug. See [1](https://user-images.githubusercontent.com/852547/131875177-6d40d57f-fb7d-4182-98cf-d3b616e374f2.png),  [2](https://user-images.githubusercontent.com/852547/132004577-a2b2cbcd-7cbb-4ad1-a9df-74fb274180e5.png).

* 2021-10-04 I got October 2021 coupon today. Apparently the spending rule works (I've spent $35 from the account credit in September). We'll see if spending really resets the free limit for 6 months.

### Gerbers

Example Gerbers available for ordering are Jorne 2.1 and Corne 2.1 (V3 PCBs are too large, also no panelization supported).

URL | HxW (mm) | Comment
---|---|---
[corne-classic-gerber.zip](https://github.com/foostan/crkbd/releases/download/corne-classic-v2.0.0/corne-classic-gerber.zip) | 93x134 | Corne-classic 2.0 
[corne-cherry-gerber.zip](https://github.com/foostan/crkbd/releases/download/corne-cherry-v2.1.0/corne-cherry-gerber.zip) | 93x134 | Corne-hotswap 2.1 
[jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) | 93x154 | Jorne-classic 2.1 
[jorne-cherry-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-2.1-gerbers.zip) | 93x154 | Jorne-hotswap 2.1 
[sweep-compact-v3.zip](https://github.com/davidphilipbarr/Sweep/blob/main/Sweep%20Compact/sweep-compact-v3.zip) | 88x108 | [Sweep Compact](https://github.com/davidphilipbarr/Sweep/tree/main/Sweep%20Compact) aka Ferris
[fifi-keeb-gerber.zip](https://github.com/raychengy/fifi_split_keeb/releases/download/fifi-v1.0/fifi-keeb-gerber.zip)|98x115| [fifi split keeb](https://github.com/raychengy/fifi_split_keeb) 
[jorne-si-2.1-wl-gerbers.zip](https://github.com/krikun98/jorne/blob/ea083b2627789526ffc8a03e830dc6fc68c8b58c/gerbers/jorne-si-2.1-wl-gerbers.zip) |93x154| [Jorne wireless space invaders mod](https://github.com/krikun98/jorne/tree/jorne_wl_si)
[jorne-top-plate-breakoff-plated-gerbers.zip](https://github.com/joric/jorne/raw/jorne/gerbers/jorne-top-plate-breakoff-plated-gerbers.zip)| 93x154| jorne top plate with plated cutouts
[Sofle gerber-pcb.zip](https://github.com/josefadamcik/SofleKeyboard/releases/download/v1.1/gerber-pcb.zip)|109x137 | [Sofle 1.1](https://github.com/josefadamcik/SofleKeyboard/) (RGB/v2 are too large, 112х143/114х144)
[Chocorne gerber.zip](https://github.com/davidphilipbarr/36keys/raw/master/42Keys/chocorne/gerber.zip) |93x134|[Chocorne](https://github.com/davidphilipbarr/36keys/tree/master/42Keys/chocorne)|

### My orders

* 2021-08-13 Got 1st order (Jorne Space Invaders), ordered 28 Jul 2021, shipped Aug 2 (16 days), 6 PCBs:

![image](https://user-images.githubusercontent.com/852547/129338045-ec4c1da4-13de-454f-a004-93a6ddad848d.png)

* 2021-09-18 Got 2nd order (Jorne Classic 2.1), ordered 28 Aug 2011, shipped 2 Sep (21 days), 11 PCBs (jackpot!)

![image](https://user-images.githubusercontent.com/852547/133884936-f9e6d154-2845-46ee-b48d-e7ddc1a2f50f.png)

* Sofle 1.1 Order Time: 2021-10-28 / Ship Time: 2021-11-01 / In transit

## Capabilities

I'm using standard JLCPCB capabilities: 0.127/0.127 min trace/spacing (I usually just go 0.2/0.2), 0.6 mm vias, 0.3 mm drill.

It's been confirmed you can even order plates with full metallization for free, see someone's custom plate from ALLPCB:

![metallization](https://user-images.githubusercontent.com/852547/136654172-be80fd60-9c6d-4952-af88-fd77f99e473f.jpg)

**Upd.** I've added plated cutouts version, haven't tried yet. Used [jiran](https://github.com/Ladniy/jiran) plate for example.

* [jorne-top-plate-breakoff-plated-gerbers.zip](https://github.com/joric/jorne/raw/jorne/gerbers/jorne-top-plate-breakoff-plated-gerbers.zip) (93x154mm) jorne top plate with plated cutouts

![image](https://user-images.githubusercontent.com/852547/131261408-cc016d81-e390-4fb2-b115-5e0637a2d28d.png)

* 2021-10-26 Be careful what you wish for! (You better add a note that you need those squares removed).

![photo_2021-10-26_22-13-57](https://user-images.githubusercontent.com/852547/138928656-26248730-05b8-405d-a541-6e17e0abfa07.jpg)

### Issues

* "Upload failed, please do not split same PCB design into two orders" - try to repack gerber files or rename them.
* "The hole is on the slot. Should we make as PTH or NPTH?", say "you may remove metallization from holes on the slots".

The reason they ask for extra metallization is this, they need to cut over the foil of the PTH (Plated) hole and it needs to change the milling cutter and it's expensive so it's cheaper to make those holes NPTH (Non-Plated).

They sometimes allow cutting over PTH but I guess it depends on reviewer. E.g. this custom board was made with no charge:

![image](https://user-images.githubusercontent.com/852547/128079512-f7814022-013b-41a2-b0b9-5c96b6af7640.png)

Also free PCB from another user, didn't even ask for anything. I guess it varies from person to person.

![image](https://user-images.githubusercontent.com/852547/128636675-cc692357-9586-4897-8681-dd14cfa0fd21.png)

### Screenshots

#### FR4

FR4 works up to 100x150 (or 150x100, up to 0.015 m^2) 5 pcs (it's specified that you can't order more than 5 pcs).

Only "Cold White" and "Green" masks are available for ordering for free.

![image](https://user-images.githubusercontent.com/852547/128598234-e77b59f0-ceb6-45ab-b582-61e06577c06d.png)

#### Aluminum

Aluminum is apparently limited to 100x100 mm by size (not by area), see https://allpcb.com/aluminum-pcb.html

![image](https://user-images.githubusercontent.com/852547/128598538-46129618-9996-43d7-b872-cd69901beed5.png)

It's single sided with a dielectric layer, copper and a mask, it doesn't support isolated through-hole pads, so SMD only.

![image](https://user-images.githubusercontent.com/852547/128693415-83888311-707b-49e3-9461-d3f3fa716afb.png)

Upd. I got an answer from ALLPCB support about free Aluminum: `This  is a problem with our system that  it's not free for 100*150.
I am so sorry for inconvenience and we are solving the problem.` So you have a good chance of getting 100x150 aluminum for free if you ask support.

![image](https://user-images.githubusercontent.com/852547/128598150-7b112ea3-a60e-4fa1-bc2b-369e696603de.png)

### NextPCB

Haven't tried, but they have $0 option for the first order (only for 100x100mm PCBs). Shipping kind of kills it, it's $26 (looks like there's a shipping coupon for the first order also, so it may be $0 overall).

https://www.nextpcb.com

![image](https://user-images.githubusercontent.com/852547/129596915-6ad37d59-4d07-4711-b3f5-3793f8dfc817.png)

### References

* Related issue: https://github.com/joric/jorne/issues/12