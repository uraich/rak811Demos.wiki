 Software development for the Rak811 tracker module works the same way as for the STM3F103C8T6 minimum development system. In case of the Rak811 we must choose the STM32L151CB chip and the on-board user LED is connected to PB4 instead of PC13 on the STM3F103C8T6.

In order to start debugging the boot jumper must be connected to VCC3.3 (see the pin-out diagram in The Rak 811 Lora Node). 

![stm32prog](images/stm32prog.jpg)

Connect VCC3.3 and GND close to the USB connector to 3.3V and GND of the STLink probe and SWD_CLK and SWD_TMS to SWCLK and SWDIO respectively. You may try if the probe works correctly with QStLink.

Running qstlink2 and connecting to the probe should give this: 

![qstlink2](images/qstlink2.png)

From here on development, flashing and debugging is identical to this page: STM32 development environment. At least, after modifying the LED GPIO pin, the blinking program worked first go. 

### Differences between the STM32F103C8T& and the Rak811 

There are quite some substantial differences between the STM32F103C8T6 minimum development board and the Rak811 break board. This concerns
* the way USB is handled
* the UART
* the clock circuit
* the LEDs
* the peripherals installed on the board. 

In order to be able to debug programs easily the ability to print text with the printf routine is of great help. Looking at the pin-out of the Rak811 tracker board we easily see that the UART signals are not brought out to the connector pins. Only the USB port can be used for the purpose of printing.

The Rak811 does not have an external HSE clock as does the STM32F103C8T6 BluePill board: 

![rak811schema](images/rak811schema.png)

This means that I have to use the HSI clock as input to the PLL otherwise SystemClock_Config will fail.

![rak811ClockConfig](images/rak811ClockConfig.png)

Another major difference of the two boards is in the way USB is handled. While on the BluePill board the D+ and D- from USB go to the processor chip pins PA11 and PA12 directly.

![bluepilUSB](images/bluepilUSB.png)

while the Rak811 tracker uses a CP2102 USB to UART bridge. This means that we have to configure an USB CDC device in case of the BluePill while we have to configure UART1 in case of the Rak811 tracker. 

![rak811USB](images/rak811USB.png)

This is also reflected in the device seen of the PC. The BluePill USB is seen as a /dev/ttyACM0 device and lsusb shows it as STMicroelectronics STM32F407.

![bluepill_lsusb](images/bluepill_lsusb.png)

while the Rak811 is seen as a /dev/ttyUSB0 device and lsusb shows it as a CP210x UART Bridge. 

![rak811_lsusb.png](images/rak811_lsusb.png)

