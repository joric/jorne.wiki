### Displays

### OLED

Regular OLED display, very cheap, about $1-1.5. Energy consumption is about 20mA on average:

* https://www.aliexpress.com/item/32798439084.html
* https://bitbanksoftware.blogspot.com/2019/06/how-much-current-do-oled-displays-use.html

#### E-ink

Corne-ish Zen uses E-ink (Sharp GDEW0102T4). Nice!view uses LCD (Sharp LS011B7DH03), see [discord](https://discord.com/channels/675924128108118016/991852441832259714/1226128264540590110) (_@Nicell: always been the sharp display. I tinkered with the epaper, but was never happy with the performance so never released it as a product_).

* https://github.com/petejohanson/zephyr/tree/display/il0323-initial-driver (e-ink driver)
* https://github.com/Nicell/epaper-102 Nicell open sourced 1.02" display module PCB to use with ZMK ([discord](https://discord.com/channels/719497620560543766/763848253996793856/808190002449612831))
* https://www.waveshare.com/wiki/1.02inch_e-paper_Module 1.02" displays used by Corne-ish Zen
* https://www.aliexpress.com/item/4000504958641.html Cheapest 1.02" e-ink display on Aliexpress (GDEW0102T4)

#### LCD

* https://nicekeyboards.com/docs/nice-view/pinout-schematic (note Niceview PCB is 1 mm tall)
* https://github.com/karnadii/sharp_memory_display_breakout LS011B7DH03 LCD display breakout (nice!view compatible)
* https://aliexpress.ru/item/1005001809102193.html Karnadii-compatible Sharp LS011B7DH03 screens (for connector)
* https://aliexpress.ru/item/1005005985359334.html Karnadii screen connectors (the thinniest, about 1mm tall)
* https://github.com/MickiusMousius/Rolio46Keyboard/issues/13 Vista272 screens

Careful with the screens, there are screens for direct soldering, they have different pitch/spacing. Mind that open source board is slightly thicker, because of another connector. Board dimensions are slightly different too. Main branch also has an incompatible pinout. Nice!view compatible branch here: https://github.com/karnadii/sharp_memory_display_breakout/releases

Nice!view | Karnadii
---|---
![niceview](https://github.com/joric/nrfmicro/assets/852547/11f38237-1468-464a-9758-922dcbdda76a)|![karnadii](https://github.com/joric/nrfmicro/assets/852547/f6188229-1314-4264-b58b-f176cf257b9f)

**Upd.** 2024-10-03: you can buy them on Aliexpress now ("Nice View Low Power Screen 1.08-inch Display Screen 160 X68 for ZMK Mechanical Keyboard Nrf52840 Nice!nano V2 Zmk Master Control"): https://aliexpress.com/item/1005007797630509.html