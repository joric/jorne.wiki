Welcome to the Jorne keyboard wiki! Also see my [nRFMicro](http://github.com/joric/nrfmicro/wiki), [Jorian](https://github.com/joric/jorian/wiki) and [QMK](https://github.com/joric/qmk/wiki) wikis.

* Read the [[Soldering]] article about BOM and soldering instructions.
* Also read: [[Firmware]], [[Cases]], [[Legs]], [[Pads]], [[Keycaps]], [[Displays]], [[Tracking]], [[Topre]], [[Free PCBs]], and [[Memes]].

Also see [Dark Matter](https://youtu.be/ZPc1X_WpiRA), [Nijuni](https://github.com/krikun98/nijuni), [Chokofi](https://github.com/krikun98/chocofi), [Khonsu](https://github.com/snark013/khonsu), [Corne-UL](https://github.com/petejohanson/crkbd/tree/board/corne-ultralight/corne-ultralight), [Corne v4 PME](https://github.com/klouderone/cornev4promicroedition), [Ergonaut One](https://github.com/ergonautkb/one) ([XIAO](https://github.com/joric/nrfmicro/wiki/alternatives#xiao)), [PNCATEHO](https://github.com/aroum/PNCATEHO), [Lapka](https://github.com/braindefender/lapka), and [Mriya](https://github.com/themaxbang/MRIYA).

## TL;DR

Consider a prebuilt Corne from [Aliexpress](https://aliexpress.com) first (search for Corne Keyboard). As of mid-2024 there are plenty (even wireless). Or, download PCB gerbers here: [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) Upload to [JLCPCB](https://jlcpcb.com) (default settings, 1.6mm 2-layer PCB, 5 or 10 pcs), pay something. Read [nRFMicro](https://github.com/joric/nrfmicro/wiki) wiki. Order parts on Aliexpress. Get the mail. You can snap off pinky keys and use Corne case, if needed. You can order PCBs in the sanctioned countries: [NextPCB](https://www.nextpcb.com/) (redirects to [Aliexpress](https://aliexpress.ru/item/1005007581555445.html)), [PCBWave](https://www.pcbwave.com)  (supports MIR), [Telegram](https://t.me/devAlphaSierra/359).

Jorne is essentially [Corne keyboard](https://github.com/foostan/crkbd) with an extra key for brackets and international layouts.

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

## References

* https://imgur.com/a/T2GXaLw Jorne Imgur album (lots of pictures!)
* http://xahlee.info/kbd/corne_jorne_keyboard.html
* https://github.com/BenRoe/awesome-mechanical-keyboard
* https://habr.com/ru/post/526338/