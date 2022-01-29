This idea came collectively in the boards channel of EPDiy.slack.com
The main goal is to use one core [S2-WROVER](https://www.espressif.com/sites/default/files/documentation/esp32-s2-wrover_esp32-s2-wrover-i_datasheet_en.pdf), further called S2 in this document, board to make a simplified PCB described by mcer in [Issue 144](https://github.com/vroland/epdiy/issues/144):

1. Get rid of port expander
2. Get rid of CH340 and use native USB
3. Still have some GPIOs left for buttons / inputs

Now let’s compare some facts about current EPDiy V6 design and the S2 proposal:
Current V6 board offers 4 native GPIOs (one of them half usable, IO 14) and 8 additional configurable IOS through I/O expander PCA9555.
ESP32 has 34 IOs but we need to consider that from them: 

* GPIO6-11 and GPIO16-17 are usually connected to the SPI flash and PSRAM integrated on the module and therefore should not be used for other purposes.
* GPIO34-39 can only be set as input mode and do not have software-enabled pullup or pulldown functions (the case of 36 & 39 of current V6 design)


