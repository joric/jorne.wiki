Welcome to the Jorne keyboard wiki! Also see my [nRFMicro](http://github.com/joric/nrfmicro/wiki), [Jorian](https://github.com/joric/jorian/wiki) and [QMK](https://github.com/joric/qmk/wiki) wikis.

Jorne is an extended [Corne](https://github.com/foostan/crkbd) with extra keys for brackets and international layouts (100% original Corne if keys snapped off).

* Read the [[Soldering]] article about BOM and soldering instructions.
* Also see [[Firmware]], [[Cases]], [[Legs]], [[Pads]], [[Keycaps]], [[Displays]], [[Tracking]], [[Topre]], [[Free PCBs]], and [[Memes]].

## TL;DR

Consider a prebuilt Corne from [Aliexpress](https://aliexpress.com) first (search for Corne Keyboard). As of mid-2024 there are plenty (even wireless). Or, download PCB gerbers here: [jorne-classic-2.1-gerbers.zip](https://github.com/joric/crkbd/raw/jorne/gerbers/jorne-classic-2.1-gerbers.zip) Upload to [JLCPCB](https://jlcpcb.com) (default settings, 1.6mm 2-layer PCB, 5 or 10 pcs), pay something. Read [nRFMicro](https://github.com/joric/nrfmicro/wiki) wiki. Order parts on Aliexpress. Get the mail. You can snap off pinky keys and use Corne case, if needed. You can order PCBs in the sanctioned countries: [NextPCB](https://www.nextpcb.com/) (redirects to [Aliexpress](https://aliexpress.ru/item/1005007581555445.html)), [PCBWave](https://www.pcbwave.com)  (supports MIR), [Telegram](https://t.me/devAlphaSierra/359).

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

Also see [Dark Matter](https://youtu.be/ZPc1X_WpiRA), [Nijuni](https://github.com/krikun98/nijuni), [Chokofi](https://github.com/krikun98/chocofi), [Khonsu](https://github.com/snark013/khonsu), [Corne-UL](https://github.com/petejohanson/crkbd/tree/board/corne-ultralight/corne-ultralight), [Corne v4 PME](https://github.com/klouderone/cornev4promicroedition), [Ergonaut One](https://github.com/ergonautkb/one) ([XIAO](https://github.com/joric/nrfmicro/wiki/alternatives#xiao)), [PNCATEHO](https://github.com/aroum/PNCATEHO), [Lapka](https://github.com/braindefender/lapka), and [Mriya](https://github.com/themaxbang/MRIYA).

### 2.1 vs 3.0

3.0 was added as a courtesy to Foostan just to have an option. I strongly recommend 2.1.

* 3.0 is more expensive, 3.0 PCB is not reversible so you need two different designs, it's about 2x the price.
* 3.0 needs two LED types which is also more expensive. SK6812MINI-E are easier to solder, but not by much.
* 3.0 south-facing switches are questionnable. Most RGB caps have legends on top so they don't work with south facing switches. Using opaque caps with RGB is dumb (they block 90% of the light). Front-printed RGB caps are pretty rare.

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

### Split Keyboards

* https://golem.hu/boards/ Split keyboard database
* https://github.com/diimdeep/awesome-split-keyboards/ Awesome Split Keyboards