# Reading, erasing and writing a page in flash memory 
### Introduction 
The new version of the [reference program](https://github.com/RAKWireless/RAK811_BreakBoard) for the Rak811 tracker uses at-commands to allow the user to specify LoRa parameters. These parameters are stored in a page of flash memory. The Rak811Flash program demonstrates how to write information the the flash and how to read it back. 

The STM32L151CB-A has 128 kBytes of flash organized in pages of 256 bytes. This can be seen when we erase the flash with the st-flash program: