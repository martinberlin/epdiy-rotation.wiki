[**Branch:** S2-v1](https://github.com/martinberlin/epdiy-rotation/tree/S2-v1)

## Goals

1. To make existing code work with ESP32-S2 one core, still with an 8 bit data-bus (Actually uses the 2 Cores)
2. Extend the [I2S_GPIO_BUS](https://github.com/martinberlin/epdiy-rotation/wiki/How-the-data-buffer-is-sent-with-EPDiy) 8 gpios more up to 16 bit data-bus
3. Check and resolve the ordering using a Logic analyzer
4. Research if it’s possible to extend PSRAM to at least 8MB in S2

#### 1st attempt

![Pixelated dragon](https://pbs.twimg.com/media/E8klm01WQAAiC2g?format=jpg&name=small) 

I still didn't had the chance to examine the data output with the logic analyzer. But this is already using I2S0 first I2S port to transmit the buffer data using LCD Mode.
REF: https://github.com/martinberlin/epdiy-rotation/compare/develop...martinberlin:S2?expand=1

In ESP32-S2 is still hanging in a loop with this output

```
I (43) boot.esp32s2: SPI Flash Size : 4MB
W (48) boot.esp32s2: PRO CPU has been reset by WDT.
W (53) boot.esp32s2: WDT reset info: PRO CPU PC=0x4004c421
```

Probably because I've been fool enough to test with an S2-WROOM that has no PSRAM and external RAM is a requirement to run this ;)

### Further research

* Look at the tasks in [render.c](https://github.com/vroland/epdiy/blob/master/src/epd_driver/render.c#L119). They where designed to run in parallel on both esp32 cores, not sure how they interact on the single-core s2.

* Check the amazing work done on [https://github.com/willz1200/i2s_parallel_queued project](https://github.com/willz1200/i2s_parallel_queued/blob/master/main/queued_i2s_parallel.c) to use I2S paralell with a 16-bit bus.