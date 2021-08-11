[**Branch:** S2](https://github.com/martinberlin/epdiy-rotation/tree/S2)

## Goals

1. To make existing code work with ESP32-S2 one core, still with an 8 bit data-bus (Actually uses the 2 Cores)
2. Extend the [I2S_GPIO_BUS](https://github.com/martinberlin/epdiy-rotation/wiki/How-the-data-buffer-is-sent-with-EPDiy) 8 gpios more up to 16 bit data-bus
3. Check and resolve the ordering using a Logic analyzer
4. Research if it’s possible to extend PSRAM to at least 8Gb in S2

### Checks

* Look at the tasks in [render.c](https://github.com/vroland/epdiy/blob/master/src/epd_driver/render.c#L119). They where designed to run in parallel on both esp32 cores, not sure how they interact on the single-core s2.