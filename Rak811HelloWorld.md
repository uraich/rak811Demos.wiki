The _HelloWorld_ program uses UART1 on the Rak811 chip to send the _HelloWorld_ text to a serial terminal emulator like minicom on the PC. UART1 is hooked up to the Rak811 USB connector and can me connected to the PC through a standard microUSB cable. The Rak811 is then seen as a /dev/ttyUSBx device (x usually = 0).

By default STM32CubeMX configures the UART as 
* 115200 baud
* 8 bits
* 1 stop bit
* no parity.

Set up minicom accordingly and you should see a periodic "Hello World!" appear in its window.
Since the UART is used in virtually all of the demo programs you may have a look on how it is set up at the end of [this page](https://afnog.iotworkshop.africa/do/view/LoraProject/STM32DevelopmentEnvironment).