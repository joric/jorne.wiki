This article is about free FR4/Aluminum PCBs. If you need cheep acrylic cutting services, see [[Home#elecrow]].

* **New!** Use `ERGOGEN` code on [PCBWay](https://pcbway.com) for 5% off (500 uses, granted by Absolem, [discord](https://discord.com/channels/714176584269168732/847753414229491733/1074627800201433148)).
* **No more free PCBs on ALLPCB**. ALLPCB stopped free PCBs in Jan 2022 (see [#15](https://github.com/joric/jorne/issues/15), https://redd.it/rmsh8b).

Free PCBs (completely free, shipping too) are very common in China as a limited time promo, especially if you order 100x100 boards, normally they costed about $2 ($0.20 per board) + shipping, $7-10 overall but you still can find completely free ones.

## ALLPCB

**Up to 100x150mm, 5 pcs allowed (enough for 5 Сorne v2 PCBs). It's totally free, with FREE SHIPPING. You pay nothing!**

* https://www.allpcb.com/activity/free-pcb-prototype-2021.html (since June 2021, 1 coupon/month for each user).

[![image](https://user-images.githubusercontent.com/852547/147260486-e2171290-1b44-459c-93cf-b4bc5dffc7e7.png)](https://www.allpcb.com/activity/free-pcb-prototype-2021.html)

Size shouldn't exceed 0.015 m^2 (0.075 for 5 pcs), sqrt(0.015) ~122x122 mm, quote form is limited to 100x150mm.

* You can't select more than 5 pcs per order, but you almost always get +1 extra PCB as a bonus (I got 11 pcs once).

You may register with my referral link, though it's NOT required, you allegedly get [$30 welcome coupons](https://www.allpcb.com/faq/135.html) so it's a win-win:

* https://www.allpcb.com/?Mb_InviteId=55853

You may use different emails with the same shipping address to get more free orders, though I'm not encouraging it.

### Instructions
Go to this address: https://allpcb.com/online_pcb_quote_new.html

* Do not upload gerbers just yet. You upload gerbers in the very end when you add the order to the basket.
* Enter PCB dimensions (up to 100x150), 5 pcs, choose PCB mask color (limited to "Cold white" and "green" only).
* Click "Quote" it should bring you to the "free" order with the "order now" button. Click the button.

![order-button](https://user-images.githubusercontent.com/852547/145681019-b3b556f5-342c-4b47-9e33-d56b4b6e3e77.png)

Shipping is free also (use HK shipping). Now you can upload your gerbers, submit the order and wait for the approval.

* Since 2021-11-17 they started rejecting boards >150 mm (fixed the form also). Try submitting as 100x150 and start arguing, write in the description that you won't pay because your boards fit the area limitation of 0.015 m^2. They could eventially give up, depending of the reviewer. If you don't feel like arguing, order smaller boards like Corne.
* If upload form says "**Upload failed. Please do not split same PCB design into two orders**", add an extra file to the zip (e.g. readme.txt) to change the file crc. They require a few days for the same file to be submitted by the different users.
* Since 2021-10-10 there's a popup in the end "**According to tariff regulations, Free Prototype orders also require the recipient to pay customs clearance fees of about $25. Please confirm that you can accept the order**". Just accept it (you won't be charged, customs never charge for the small batches).
* If you're ordering Corne/Jorne with plated holes on the slots, they could ask "**The hole is on the slot. Should we make as PTH or NPTH?**". Just add a note that you don't need plated slots: "_I don't need extra metallization on the slots, just cut them through the holes (you may remove metallization from holes on the slots if necessary)._"

FR4 works up to 100x150 (or 150x100, up to 0.015 m^2) 5 pcs (it's specified that you can't order more than 5 pcs).

Only "Cold White" and "Green" masks are available for ordering for free.

![image](https://user-images.githubusercontent.com/852547/128598234-e77b59f0-ceb6-45ab-b582-61e06577c06d.png)

### Gerbers

Example Gerbers available for ordering, I recommend Corne 2.1 (V3 PCBs are too large, also no panelization supported).

Front | Back | HxW (mm) | Comment
|:-:|:-:|:-:|--
![corne-classic-Front](https://user-images.githubusercontent.com/852547/142930220-24bef3de-0678-4603-acfa-f79ecb9074a8.jpg)|![corne-classic-Back](https://user-images.githubusercontent.com/852547/142930219-953150e1-9b6a-4033-b841-06fd9d48b515.jpg) | 93x134 | [corne-classic-gerber.zip](https://github.com/foostan/crkbd/releases/download/corne-classic-v2.0.0/corne-classic-gerber.zip) Corne-classic 2.0. 42 keys. **Needs a note about plated slots.**
![corne-cherry-Front](https://user-images.githubusercontent.com/852547/142932380-e750f16f-d7ed-425d-8c60-b1e35b674255.jpg)|![corne-cherry-Back](https://user-images.githubusercontent.com/852547/142932374-b51c5004-6d8b-4111-a033-443b6aa9a522.jpg) | 93x134 | [corne-cherry-gerber.zip](https://github.com/foostan/crkbd/releases/download/corne-cherry-v2.1.0/corne-cherry-gerber.zip) Corne-hotswap 2.1. 42 keys. **Needs a note about plated slots.**
![jorne-classic-Front](https://user-images.githubusercontent.com/852547/142930237-d975c9bd-2c23-46a7-a116-3b48bd307474.jpg)|![jorne-classic-Back](https://user-images.githubusercontent.com/852547/142930234-2f69cbc3-5fd2-4c70-8823-663bf16dc097.jpg)| 93x154 | [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) Jorne-classic 2.1. 44 keys. **>150mm**
![jorne-cherry-Front](https://user-images.githubusercontent.com/852547/142930232-1b4e36a1-66a0-4531-a983-f3d3971e964d.jpg)|![jorne-cherry-Back](https://user-images.githubusercontent.com/852547/142930230-45345695-c2bd-44c6-8fb6-b00dd5361b06.jpg)| 93x154 | [jorne-cherry-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-cherry-2.1-gerbers.zip) Jorne-hotswap 2.1. 44 keys. **>150mm**
![ferris-sweep-compact-Front](https://user-images.githubusercontent.com/852547/142930224-a07a4943-381b-486b-96c0-f0dee5516870.jpg)|![ferris-sweep-compact-Back](https://user-images.githubusercontent.com/852547/142930222-cdc76c36-8d93-4d76-884a-8aba8d8186bc.jpg) | 88x108 | [ferris-sweep-compact-gerbers.zip](https://github.com/joric/jorne/releases/download/v2.1/ferris-sweep-compact-gerbers.zip) Sweep aka Ferris. 34 keys. Non-reversible but supports solderless headers (0.8128 mm). [Sweep GitHub](https://github.com/davidphilipbarr/Sweep) Unchecked.
![half-swept-Front](https://user-images.githubusercontent.com/852547/143668354-bbdf6638-d4bc-4abf-8e46-8eea7c560700.jpg)|![half-swept-Back](https://user-images.githubusercontent.com/852547/143668353-fe4588d1-a359-40e1-a51e-c05ca6fffdb7.jpg) | 86x108 | [sweep-half-swept-gerbers.zip](https://github.com/joric/jorne/releases/download/v2.1/sweep-half-swept-gerbers.zip) Sweep Half Swept (same as Compact but with On/Off switch). 34 keys. [Sweep GitHub](https://github.com/davidphilipbarr/Sweep). Passed.
![fifi_split_keeb-Front](https://user-images.githubusercontent.com/852547/142930228-2dbc26a8-dcc1-4867-94c9-8bbfb157dd15.jpg)|![fifi_split_keeb-Back](https://user-images.githubusercontent.com/852547/142930226-767fd882-b0eb-42f8-9057-f8b18f8dbf80.jpg)|98x115|[fifi-keeb-gerber.zip](https://github.com/raychengy/fifi_split_keeb/releases/download/fifi-v1.0/fifi-keeb-gerber.zip). 36 keys. [Fifi GitHub](https://github.com/raychengy/fifi_split_keeb). Passed.
![jorne-wl-Front](https://user-images.githubusercontent.com/852547/142931448-d339f12a-25b9-4d88-8b07-564f0563cef0.jpg)|![jorne-wl-Back](https://user-images.githubusercontent.com/852547/142931446-60f6f2ec-04c6-490b-b88f-83ddba3130a2.jpg) |93x154| [jorne-si-2.1-wl-gerbers.zip](https://github.com/krikun98/jorne/raw/ea083b2627789526ffc8a03e830dc6fc68c8b58c/gerbers/jorne-si-2.1-wl-gerbers.zip) **>150mm** [Jorne wireless space invaders mod](https://github.com/krikun98/jorne/tree/jorne_wl_si)
![jorne-top-plate-plated-Front](https://user-images.githubusercontent.com/852547/142931797-b8211f24-146c-4eee-a239-9303df2491b8.jpg)|![jorne-top-plate-plated-Back](https://user-images.githubusercontent.com/852547/142931794-c680e6ae-0e27-4aa7-a627-dc0211c2b37d.jpg)| 93x154 | [jorne-top-plate-plated-gerbers.zip](https://github.com/joric/jorne/raw/jorne/gerbers/jorne-top-plate-plated-gerbers.zip) jorne top plate with plated cutouts **>150mm** **Tell to remove squares.**
![SofleKeyboard-Back](https://user-images.githubusercontent.com/852547/142930239-ff910c34-f262-4165-922e-74000cd7f381.jpg)|![SofleKeyboard-Front](https://user-images.githubusercontent.com/852547/142930248-0d90370c-2797-49b5-9f7b-e23f8a4901ab.jpg) | 109x137 | [Sofle gerber-pcb.zip](https://github.com/josefadamcik/SofleKeyboard/releases/download/v1.1/gerber-pcb.zip). 58 keys. [Sofle GitHub](https://github.com/josefadamcik/SofleKeyboard). Version 1.1 passed (RGB/v2 versions are too big, 112х143/114х144). Just set height to 100 mm, it processed as 109.25 x 137.2 mm without complains.
![chococorne-Front](https://user-images.githubusercontent.com/852547/142930217-4408f373-9fa1-427e-86f3-d87cef86418c.jpg)|![chococorne-Back](https://user-images.githubusercontent.com/852547/142930213-9630ba0f-3614-4e50-8d8f-7a0ca4c1b08d.jpg) |93x134|[Chocorne gerber.zip](https://github.com/davidphilipbarr/36keys/raw/master/42Keys/chocorne/gerber.zip). 42 keys. [Chocorne GitHub](https://github.com/davidphilipbarr/36keys/tree/master/42Keys/chocorne). **Needs a note about plated slots.**
![Lily58-Back](https://user-images.githubusercontent.com/852547/143257644-940dc364-e528-42ca-a815-9e8c7bb752fc.jpg)|![Lily58-Front](https://user-images.githubusercontent.com/852547/143257652-9d790003-0446-49d7-b188-38fe5572910c.jpg)|106x142|[Lily58-gerbers.zip](https://github.com/joric/jorne/releases/download/v2.1/Lily58-gerbers.zip). May need cutting/arguing. [Lily58 Github](https://github.com/kata0510/Lily58). 58 keys. Barely fits by area (0.106*0.142=0.015052). **Upd. ALLPCB wanted $27, order cancelled.**
![Lily58_Pro-Back](https://user-images.githubusercontent.com/852547/143298236-9b93a434-6141-4be8-9c48-629cff478132.jpg)|![Lily58_Pro-Front](https://user-images.githubusercontent.com/852547/143298239-9492220e-679e-4437-b080-da542de9ba0a.jpg)|106x142|[Lily58_Pro-gerbers.zip](https://github.com/joric/jorne/releases/download/v2.1/Lily58_Pro-gerbers.zip). 58 keys. Same issues as non-pro Lily58.
![architeuthis_dux-Front](https://user-images.githubusercontent.com/852547/145454962-98d067aa-91ed-46ef-b5bc-bb4e9e668416.jpg)|![architeuthis_dux-Back](https://user-images.githubusercontent.com/852547/145454959-e516cc98-a8ff-4ee1-8245-40b63ef539bc.jpg)|130x95|[a-dux-jp-mod-gerbers.zip](https://github.com/joric/jorne/releases/download/v2.1/a-dux-jp-mod-gerbers.zip) Architeuthis Dux (A.Dux) 34 keys. [A.Dux GitHub](https://github.com/tapioki/cephalopoda/tree/main/Architeuthis%20dux). Doesn't need diodes, it's a direct key matrix. My gerbers use 0.8128 holes for JP headers. Passed.

(Rendered with https://github.com/gregdavill/kicadScripts)

Other 40% keyboards worth looking at:

* Samoklava https://redd.it/rea8g7 https://github.com/soundmonster/samoklava
* Dao Choc BLE https://github.com/yumagulovrn/dao-choc-ble/ (unfortunately non-symmetric)

### Coupons

Coupons look like this, they are listed under https://allpcb.com/newmember/coupon. You get one coupon a month, they recharge in the beginning of each month, e.g. this got recharged at 2-nd of August.

![image](https://user-images.githubusercontent.com/852547/128603410-9b70cdc6-8e22-4f96-957a-5ed3389541c1.png)

* 2021-09-02 I didn't get a free prototyping coupon for September 2021 (but I got it for October). Apparently there's a new rule, at least one payment for the last 6 months. New accounts still get coupons. May be a bug. See [1](https://user-images.githubusercontent.com/852547/131875177-6d40d57f-fb7d-4182-98cf-d3b616e374f2.png),  [2](https://user-images.githubusercontent.com/852547/132004577-a2b2cbcd-7cbb-4ad1-a9df-74fb274180e5.png).

* 2021-10-04 I got October 2021 coupon today. Apparently the spending rule works (I've spent $35 from the account credit in September). We'll see if spending really resets the free limit for 6 months.


### My orders

Image | Comments&nbsp;and&nbsp;ordering&nbsp;details | Ordered&nbsp;date | Shipped&nbsp;date | Received&nbsp;date | Pcs
:-:|:--|:-:|:-:|:-:|:-:
![jorne-wl](https://user-images.githubusercontent.com/852547/145658232-af8a2f47-6f9a-46d4-a752-82f01f983df2.jpg)|Jorne Space Invaders|2021-07-28|2021-08-02|2021-08-13|6
![jorne-2-1](https://user-images.githubusercontent.com/852547/145658229-2100796c-0da3-48ad-9848-1ba87fa5fa68.jpg)|Jorne Classic 2.1|2021-08-28|2021-09-02|2021-09-18|11
![sofle-1 1](https://user-images.githubusercontent.com/852547/145668338-524cc114-e9b9-450b-8991-311a57451bb9.jpg)| Sofle 1.1| 2021-10-28 | 2021-11-01 | 2021-12-11 |5
![corne-cherry](https://user-images.githubusercontent.com/852547/148903736-344fcce3-38a0-48b8-a49e-9163bfbf72b3.jpg)| Corne Cherry | 2021-11-22 | 2021-11-23 | 2022-01-04 |6
![sweep](https://user-images.githubusercontent.com/852547/148903743-f3c7e2db-0bdd-4732-b4ef-73e8cf0a3fc9.jpg)| Sweep Half Swept | 2021-11-27 | 2021-12-01 | 2022-01-04 |5
![a-dux.jpg](https://user-images.githubusercontent.com/852547/151794499-a3c363eb-57e2-42cc-bbed-7d7d33a0b322.jpg) | A.Dux (0.81mm holes mod) | 2021-12-23 | 2021-12-26 | 2022-01-22 | 5

#### Assembled keyboards

Started assembling some boards. ALLPCB tolerances seem prety good, choc switches hold pretty reliably.

![photo_2022-02-12_03-39-07](https://user-images.githubusercontent.com/852547/158349598-89de2ceb-9ad9-406a-aa1d-288672196bfd.jpg)

Choc caps look yellow-ish, probably better buy black ones, see https://github.com/joric/jorne/wiki#bill-of-materials

![photo_2022-02-12_03-50-59](https://user-images.githubusercontent.com/852547/158350139-b57d6003-34cd-4807-ad7f-625d550d32af.jpg)

Jorne Classic with FR4 Plate and Backlit ABS Keycaps

![photo_2021-08-15_16-41-15](https://user-images.githubusercontent.com/852547/161268415-2aa80ac6-5aa4-4df5-a487-4820646231f2.jpg)

### Capabilities

I'm using standard JLCPCB capabilities: 0.127/0.127 min trace/spacing (I usually just go 0.2/0.2), 0.6 mm vias, 0.3 mm drill.

It's been confirmed you can even order plates with full metallization for free, see someone's custom plate from ALLPCB:

**Upd.** I've added plated cutouts version, haven't tried yet. Used [jiran](https://github.com/Ladniy/jiran) plate for example.

* [jorne-top-plate-breakoff-plated-gerbers.zip](https://github.com/joric/jorne/raw/jorne/gerbers/jorne-top-plate-breakoff-plated-gerbers.zip) (93x154mm) jorne top plate with plated cutouts
* 2021-10-26 Be careful what you wish for! (You better add a note that you need those squares removed).

Plated Cutouts | Success | Fail
--|--|--
![plated](https://user-images.githubusercontent.com/852547/145657880-f5296ef6-9426-4dbe-96e5-140c0b1dbf18.jpg)|![metallization](https://user-images.githubusercontent.com/852547/136654172-be80fd60-9c6d-4952-af88-fd77f99e473f.jpg)|![cutouts fail](https://user-images.githubusercontent.com/852547/138928656-26248730-05b8-405d-a541-6e17e0abfa07.jpg)

### Issues

* "Upload failed, please do not split same PCB design into two orders" - try to repack gerber files or rename them.
* "The hole is on the slot. Should we make as PTH or NPTH?", say "you may remove metallization from holes on the slots".

![photo_2021-12-14_01-32-59](https://user-images.githubusercontent.com/852547/145885609-9c43b91b-ef13-4706-a097-cbeee0a42b0c.jpg)

![photo_2021-12-14_01-33-22](https://user-images.githubusercontent.com/852547/145885612-dd55c723-8bbb-4493-932d-1c7a227b4b3a.jpg)

The reason they ask for extra metallization is this, they need to cut over the foil of the PTH (Plated) hole and it needs to change the milling cutter and it's expensive so it's cheaper to make those holes NPTH (Non-Plated).

Just tell them "I don't need extra metallization on the slots, just cut them through the holes (you may remove metallization from holes on the slots if necessary)."

* They sometimes allow cutting over PTH but I guess it depends on reviewer. Boards below made with no charge.
* Also free PCB from another user, didn't even ask for anything. I guess it varies from person to person.

Example 1|Example 2
--|--
![cutouts1](https://user-images.githubusercontent.com/852547/145657878-82f992eb-e5ea-4a08-8a42-1d6ceb401421.jpg)|![cutouts2](https://user-images.githubusercontent.com/852547/145657879-4d414914-6949-4516-ac32-1502fb86b9cc.jpg)

### Aluminum PCBs

Aluminum is apparently limited to 100x100 mm by size (not by area), see https://allpcb.com/aluminum-pcb.html

![aluminum-banner](https://user-images.githubusercontent.com/852547/128598538-46129618-9996-43d7-b872-cd69901beed5.png)

It's single sided with a dielectric layer, copper and a mask, it doesn't support isolated through-hole pads, so SMD only.

![aluminum](https://user-images.githubusercontent.com/852547/145657874-e5640646-b447-4158-b02c-ebf068a0c33d.jpg)


Upd. I got an answer from ALLPCB support about free Aluminum: `This  is a problem with our system that  it's not free for 100*150.
I am so sorry for inconvenience and we are solving the problem.` So you have a good chance of getting 100x150 aluminum for free if you ask support.

![image](https://user-images.githubusercontent.com/852547/128598150-7b112ea3-a60e-4fa1-bc2b-369e696603de.png)

## NextPCB

Haven't tried, but they have $0 option for the first order (only for 100x100mm PCBs). Shipping kind of kills it, it's $26 (looks like there's a shipping coupon for the first order also, so it may be $0 overall). Only green mask allowed.

https://www.nextpcb.com

![image](https://user-images.githubusercontent.com/852547/129596915-6ad37d59-4d07-4711-b3f5-3793f8dfc817.png)

Sub-100x100 gerbers allowed (only green mask allowed for the free order):

Picture | HxW (mm) | Comment
---|---|---
![](https://github.com/e3w2q/su120-keyboard-doc/raw/master/mainimage.jpg?raw=true)  | 100x100 | SU120 https://github.com/e3w2q/su120-keyboard Looks like NextPCB asks for additional $89 after checking/approving/charging $1 ("too many gongs and grooves") so be warned. **Upd.** reportedly NextPCB now makes su120 for $1 (at least it's [shipped](https://user-images.githubusercontent.com/852547/145962464-ca8390df-7754-4c17-8027-b5b9bfef9bc9.png) now) so you may try that too, just don't agree to pay $89. **Upd.** ok it was confirmed by 3 people that they received that for $1.
![](https://github.com/sadekbaroudi/bgkeeb/blob/master/images/pcbs.jpg?raw=true) | 100x100 | https://github.com/sadekbaroudi/bgkeeb Baby Groot Keyboard, reversible 100x100. Passed.

* https://github.com/reversebias/mitosis
* Also check out https://www.40percent.club

## PCBgogo

Free PCBs considering PCBgogo branding. Shipping is NOT free, about $7 for 100x100 5 pcs.

* https://www.pcbgogo.com/free-pcb-prptotype.html

Rules:

1. Free PCB is only applicable for FR-4 within 100*100mm, 1..2 layers, and 5..10pcs.
2. Kindly note that PCBGOGO logo will be printed on the silkscreen layer of the free PCB.
3. Each user can order free PCB only once.
4. The final interpretation of this promotion belongs to PCBGOGO. If there is cheating or bucketing,
PCBGOGO has the right to disqualify the user from the discounts. Any questions please feel free to drop a message to  service@pcbgogo.com.

![PCBgogo](https://user-images.githubusercontent.com/852547/153384627-3a376786-16ee-4454-97aa-adbefa6f73d6.jpg)

## References

* Related issue: https://github.com/joric/jorne/issues/12