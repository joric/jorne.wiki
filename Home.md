Welcome to the Jorne keyboard wiki! Also see my [nRFMicro](http://github.com/joric/nrfmicro/wiki), [Jorian](https://github.com/joric/jorian/wiki) and [QMK](https://github.com/joric/qmk/wiki) wikis (Jorne also officially supports [ZMK](https://zmk.dev/docs/hardware)).

* Read the [[Hardware]] article about Jorne PCBs, BOM and soldering instructions, [[Firmware]] article about firmware.
* Other notable articles: [[Switches]], [[Keycaps]], [[Cases]], [[Displays]], [[Topre]], [[Free PCBs]], [[Tracking]] (trackpoints/trackpads), [[Memes]].

Also see [Dark Matter](https://youtu.be/ZPc1X_WpiRA), [Nijuni](https://github.com/krikun98/nijuni), [Chokofi](https://github.com/krikun98/chocofi), [Khonsu](https://github.com/snark013/khonsu), [Corne-UL](https://github.com/petejohanson/crkbd/tree/board/corne-ultralight/corne-ultralight), [Corne v4 PME](https://github.com/klouderone/cornev4promicroedition), [Ergonaut One](https://github.com/ergonautkb/one) ([XIAO](https://github.com/joric/nrfmicro/wiki/alternatives#xiao)), [PNCATEHO](https://github.com/aroum/PNCATEHO), [Lapka](https://github.com/braindefender/lapka), and [Mriya](https://github.com/themaxbang/MRIYA).

Jorne is essentially [Corne keyboard](https://github.com/foostan/crkbd) with an extra key for brackets and international layouts.

## Disclaimer

_Like I said, you can go to the moon without a computer, so, you know, the thing we are talking about is 40% keyboard, which means only 40 keys. It's very hard to type Chinese, Japanse, Russian with 40% keyboard. It's like doubling your work. Yeah, you can. But if you need to type that two hours a day you gonna see a doctor within a month._ ([Xah Lee](https://youtu.be/7ix1l3GHVdY?t=2116))

[![jorne_keyboard_2019-11-21_9skmn](https://user-images.githubusercontent.com/852547/178308360-b524a0ab-d786-4eb5-a4a7-77a7b2f412fe.jpg)](http://xahlee.info/kbd/corne_jorne_keyboard.html)

The keyboard layout is derived from [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f) (just visually, there was no actual copying involved). You could've bought [Jian](https://github.com/KGOH/Jian-Info) from its author, [/u/KgOfHedgehogs](http://reddit.com/u/KgOfHedgehogs), he ran a high quality commercial batch.

You can snap pinky keys off Jorne to get the 100% original Corne (same schematic and size).

* Corne (Helidox) is a remix of [Minidox](https://github.com/That-Canadian/MiniDox_PCB) (by [u/That-Canadian](https://www.reddit.com/r/MechanicalKeyboards/comments/6e7yya/gb_minidox_pcb_group_buy_now_open/)) and [Helix](https://github.com/MakotoKurauchi/helix) by ([u/pluis9](https://www.reddit.com/r/MechanicalKeyboards/comments/6jzolm/photos_i_made_the_original_split_keyboard_40/)).
* Jorne is a remix of Corne (by [u/foostan](https://www.reddit.com/u/foostan)) and [Jian layout](http://www.keyboard-layout-editor.com/#/gists/4b6c2af67148f58ddd6c6b2976c4370f) (by [u/KgOfHedgehogs](https://reddit.com/u/KgOfHedgehogs)).

Kudos to [foostan](https://github.com/foostan/) for Corne, read more about it here:

* https://fstn.hateblo.jp/entry/2018/12/20/070000 The story of Corne Keyboard (50 sets sold in 30 minutes, Japanese)
* https://booth.pm/ja/items/1315935 Introduction to Custom Keyboard Design 2 (Japanese)


## TL;DR

Consider a prebuilt Corne from [Aliexpress](https://aliexpress.com/wholesale?SearchText=corne+keyboard) first (search for Corne Keyboard), there are plenty. Or, download PCB gerbers from the [[Hardware]] article, upload to [PCB factory](https://github.com/joric/jorne/wiki/Hardware#pcb-manufacturers) (default settings, 1.6mm 2-layer PCB, 5 or 10 pcs), pay something to get them made. Read [nRFMicro](https://github.com/joric/nrfmicro/wiki) wiki, buy [SuperMini](https://github.com/joric/nrfmicro/wiki/Alternatives#supermini-nrf52840) controllers. Order other [[parts|Hardware#bill-of-materials]] on Aliexpress. Read this wiki for 2 weeks, get the mail.

## FAQ

* Q: **If I snap the pinky columns off a Jorne, does it become a Corne?**
* A: Yes. A 100% stock Corne (same dimensions/schematic/firmware).
* Q: **There are a lot of versions, what version should I use?**
* A: I recommend Cherry 2.1 (no hotswap), it's the cheapest. I dislike 3.0+ (asymmetric) split PCBs, they cost about 2x.
* Q: **Why aren't there capacitors in the keyboard RGB circuit? All RGB strips have decoupling capacitors.**
* A: A keyboard power rail is a grid, not a strip, so there is no inrush current. It's proven to work since Helix (2020).
* Q: **Do I need a 4-pin (TRRS) cable for the wired keyboard to connect the halves?**
* A: No. All splits use duplex serial now so 3-pin (TRS) audio cable is enough, unless firmware uses i2c (which is never).
* Q: **Is it optimized for Pro Micro drop-in wireless substitutes, such as nRFMicro?**
* A: Absolutely, Jorne is a Pro Micro split, hence TRRS. Wireless parts belong to the controller, not to the keyboard.
* Q: **I love those acrylic cases, should I order an acrylic plate for the hotswap version?**
* A: No, you need 1.5 mm to snap switches on and thin acrylic is more fragile than a newborn baby with osteoporosis.
* Q: **I am a 3D printing enthusiast. Wouldn't Jorne look just great in an FDM case?**
* A: No. FDM is for doghouses and lawn chairs. I prefer FR4/CNC/whatever, not FDM.

## Videos

[![](http://img.youtube.com/vi/5Eni0qIMtD0/hqdefault.jpg)](https://youtu.be/5Eni0qIMtD0)

## References

* https://imgur.com/a/T2GXaLw Jorne Imgur album (lots of pictures!)
* http://xahlee.info/kbd/corne_jorne_keyboard.html Jorne Keyboard (Xah Lee)
* https://habr.com/ru/post/526338/ Как жить без стрелок (Russian)
* https://habr.com/ru/companies/selectel/articles/948408/ Как я докатился до ортосплита (Russian)
