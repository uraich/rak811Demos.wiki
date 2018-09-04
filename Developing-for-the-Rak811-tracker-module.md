 Software development for the Rak811 tracker module works the same way as for the STM3F103C8T6 minimum development system. In case of the Rak811 we must choose the STM32L151CB chip and the on-board user LED is connected to PB4 instead of PC13 on the STM3F103C8T6.

In order to start debugging the boot jumper must be connected to VCC3.3 (see the pin-out diagram in The Rak 811 Lora Node). Connect VCC3.3 and GND close to the USB connector to 3.3V and GND of the STLink probe and SWD_CLK and SWD_TMS to SWCLK and SWDIO respectively. You may try if the probe works correctly with QStLink.

Running qstlink2 and connecting to the probe should give this: 