# Programming the LEDs on the  Rak811 tracker board 
The Rak811 tracker board has 2 user programmable LEDs connected to PA12 and PB4. 

![rak811LedsConnections](images/rak811LedsConnections.png)

The program will be very similar to the blinking program on the STM32F103C8T6 minimum development system but here we will implement a 2 bit counter to driver the LEDs.

In STM32CubeMX we enable Serial Wire Debug under "SYS", USART1 in asynchronous mode and we enable the 2 LEDs on PA12 and PB4. 

![rak811LEDSetup](images/rak811LEDSetup.png)

Since on the Rak811 the external high speed clock is not connected the clock configuration also differs from what we have seen on the stM32F103C8T6:

![rak811LEDClockConfig](images/rak811LEDClockConfig.png)

 As you can see, we use the internal 16 MHz HSI clock multiplying it by to two in the PLL (multiply by for and then divide by 2) to generate the clocks for the peripherals.

Under "Configuration" we give the GPIO lines to the LEDs the names LED1 and LED2 and set their default level to high (LED off).

Now we are ready to generate the initialization code and make the necessary additions to the code in eclipse. First we add syscalls.c and uart_io.c to redirect printf calls to the UART. Then we add the code needed to make the LEDs blink. 

![rak811LEDCode](images/rak811LEDCode.png)

The function prototypes for the HAL library you can find in Drivers->STM32L1xx_HAL_Driver/Inc and the code in Drivers->STM32L1xx_HAL_Driver/Src.

Compile and flash the program and you should see the 2 LEDs blink! 