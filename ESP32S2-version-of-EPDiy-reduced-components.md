This idea came collectively in the boards channel of EPDiy.slack.com
The main goal is to use one core [S2-WROVER](https://www.espressif.com/sites/default/files/documentation/esp32-s2-wrover_esp32-s2-wrover-i_datasheet_en.pdf), further called S2 in this document, board to make a simplified PCB described by mcer in [Issue 144](https://github.com/vroland/epdiy/issues/144):

1. Get rid of port expander
2. Get rid of CH340 and use native USB
3. Still have some GPIOs left for buttons / inputs
4. As last important at this point, lower consumption since there will be less chips connected and S2 has only 1 core

Now let’s compare some facts about current EPDiy V6 design and the S2 proposal:
Current V6 board offers 4 native GPIOs (one of them half usable, IO 14) and 8 additional configurable IOS through I/O expander PCA9555.
ESP32 has **34 IOs** but we need to consider that from them: 

* GPIO6-11 and GPIO16-17 are usually connected to the SPI flash and PSRAM integrated on the module and therefore should not be used for other purposes.
* GPIO34-39 can only be set as input mode and do not have software-enabled pullup or pulldown functions (the case of 36 & 39 of current V6 design)

Checking the exposed pins in the module we can count up to 20 usable GPIOs [esp32-wrover PDF](https://www.espressif.com/sites/default/files/documentation/esp32-wrover_datasheet_en.pdf)

ESP32-S2 chip features **43 physical GPIO pads** (9 more than ESP32, [PDF](https://www.espressif.com/sites/default/files/documentation/esp32-s2_technical_reference_manual_en.pdf#iomuxgpio)) considering that:

* Strapping pins: GPIO0, GPIO45 and GPIO46
* SPI0/1: GPIO26-32 are usually used for SPI flash and PSRAM and not recommended for other uses
* GPIO46 is fixed to pull-down and is input only.

![S2-Wrover pinup](https://user-images.githubusercontent.com/2692928/151690276-1434a80b-d5b8-4a8c-a208-3d2c835d9021.jpeg)

Discounting 26-32 (6 pins), plus 2 that are not exposed externally, that gives us 35 pins that we could use.

Pending to make the list about how many gpios we need in order to control the TPS65185RSLR “Power Management Specialized - PMIC” and receive input information from it (PWR_GOOD, TPS interrupt) without the advantage of having a GPIO expander like PCA955.


### Other related links:

[TI support about Eink PMIC](https://e2e.ti.com/support/power-management-group/power-management/f/power-management-forum/1069458/tps65185-various-different-types-of-errors)