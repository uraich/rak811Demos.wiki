# The U-blox Max Q7 GPS receiver 
GPS coordinates are supplied by the [Max Q7 GNSS](https://www.u-blox.com/sites/default/files/products/documents/MAX-7_DataSheet_%28UBX-13004068%29.pdf) (Global Navigation Satellite System) receiver from U-blox. The device is interfaced through a serial line connected to UART3 on the Rak811 STM32L151CB-A chip. The serial specs are:
* 9600 baud
* 8 bits
* 1 stop bit
* no parity 

Power to the GPS receiver can be given through the PA15 GPIO line as can be seen from the Rak811 circuit diagram.

![rak811GPS_Power](images/rak811GPS_Power.png)

![rak811GPS](images/rak811GPS.png)


PA0 is used to send the GPS time pulse to the Rak811 chip.

With this information we can setup the pins, the gpio lines and the timing needed to read out GPS information, print it and interpret it.

Here are screen shots of the STM32CubeMX setup. Please note that the timing pulse PA0 is defined as an interrupt input (GPIO_EXTIO) to the STM32L151CB-A and enabled in NVIC.

![Rak811GPS_Setup](images/Rak811GPS_Setup.png)

![Rak811GPS_GPIO](images/Rak811GPS_GPIO.png)

![Rak811_GPS_UART_Setup](images/Rak811_GPS_UART_Setup.png)

![Rak811_GPS_Timing](images/Rak811_GPS_Timing.png)

### Programming the readout
 Once UART3 is correctly set up through STM32CubeMX it is rather easy to read out the GPS receiver. The MAX Q7 will periodically (once per second) send a number of [NMEA](http://www.gpsinformation.org/dale/nmea.htm) (National Marine Electronics association) sentences that must be captured and interpreted.

First we set up the variable definitions with a buffer to store the NMEA sentences in: 

![Rak811GPSVarDefs](images/Rak811GPSVarDefs.png)

Then print some welcome text and we power the GPS chip before we allocate space for the buffer into which we read the NMEA sentences: 

![Rak811GPS_Alloc](Rak811GPS_Alloc.png)

And finally we read out the information coming from UART3 and save it into the NMEA message buffer before calling nmeaParse to interpret the sentences. 

![Rak811_GPS_Readout](images/Rak811_GPS_Readout.png)

### A nasty error 
 When doing this I found that I could not allocate the space needed. malloc always return ENOMEM saying that no more memory space was available. This is when I inserted a call printing the current stack pointer: register int sp asm("sp) (see the screen dump of the declaration section above).

The result was that for the STM32L151CB-A the stack pointer when entering main was wrongly set up such that only a small part of the RAM memory was usable as either stack or heap space. On the STM32F103C8T6, which has less RAM memory, the code would work, while on the Rak811 it did not. Testing with a minimal C program from [https://github.com/Wransohoff/STM32F0_minimal](https://github.com/Wransohoff/STM32F0_minimal) I finally found a fix by setting up the stack at the entry point of the program in the startup code stm32l151xb.s: 

![stackSetup](images/stackSetup.png)

This corrected the stack pointer problem and the program runs fine:

First the header text (note the correct stack pointer with 32 KB of RAM (0x2000000 - 0x20008000) 

![Rak811GPS_Header](images/Rak811GPS_Header.png)

Then the NMEA sentences and some debugging information from the NMEA parser, interpreting the messages. 

![Rak811GPS_Result](images/Rak811GPS_Result.png)