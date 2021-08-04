It is sent line-by-line from two DMA buffers, where one is filled again while the other is sent. The I2S peripheral operates in LCD mode that allows this parallel sending.

In the current version is sent over a 8 data-lines bus, like we can see in [i2s_data_bus.c](https://github.com/vroland/epdiy/blob/master/src/epd_driver/i2s_data_bus.c)

```c
void i2s_bus_init(i2s_bus_config *cfg) {
  gpio_num_t I2S_GPIO_BUS[] = {cfg->data_6, cfg->data_7, cfg->data_4,
                               cfg->data_5, cfg->data_2, cfg->data_3,
                               cfg->data_0, cfg->data_1};
  // ... rest of initialization
}
```

This page will be dedicated to analyze if it's possible to initialize there a bus with 16 GPIOS and most important in what order that should be. Notice that the order in the I2S_GPIO_BUS array is not linear.

To be continued...

### Research questions

[Possible to use I2S to have a 16 bit data bus](https://www.esp32.com/viewtopic.php?f=13&t=22469) - Question in esp32 Forum

Answer: Yes is possible. But no hints about the ordering logic of the BUS Array.