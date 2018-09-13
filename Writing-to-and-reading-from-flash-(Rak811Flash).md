# Reading, erasing and writing a page in flash memory 
### Introduction 
The new version of the [reference program](https://github.com/RAKWireless/RAK811_BreakBoard) for the Rak811 tracker uses at-commands to allow the user to specify LoRa parameters. These parameters are stored in a page of flash memory. The Rak811Flash program demonstrates how to write information the the flash and how to read it back. 

The STM32L151CB-A has 128 kBytes of flash organized in pages of 256 bytes. This can be seen when we erase the flash with the st-flash program:
![flashErase](images/flashErase.png)
For details about the processor in general and about programming the its flash in particular you will have to read the huge [reference manual](https://www.st.com/content/ccc/resource/technical/document/reference_manual/cc/f9/93/b2/f0/82/42/57/CD00240193.pdf/files/CD00240193.pdf/jcr:content/translations/en.CD00240193.pdf).
### Adapting the Linker Script 
t is the linker who is responsible for the memory layout and it is therefore logical to change the linker script, adding a section in flash that will contain the information we want to write and read back.

First we diminish the size of the flash available for programs by 1 page (256 words) and then we add a memory area named "HELLO" starting as the last page in flash with a length of 256 bytes. 
![ldScriptMemoryAreas](images/ldScriptMemoryAreas)
Then we add a section to contain the information to we written and we define a global variable (_hello) pointing to the beginning of this section. The global variable can be accessed in the C program. 
![ldScriptSection](images/ldScriptSection)
### The C code to read and write the flash page 
Reading the flash memory is rather easy: We simply copy the page into a local buffer: 
![readFlashData](images/readFlashData.png]
The function is called as follows:
 
![readFlashCall](images/readFlashCall.png)
_hello is the global variable defined in the linker script. When running the program and checking for the address we see that we get what we expect: 

![readFlash](images/readFlash.png)
### An error in the flash status register 
Erasing the flash failed because I got the OPTVERR bit set in the flash status register. This happens when the option bytes are wrongly set up: 
![optionBytes](images/optionBytes.png)

As you can see from this snippet from the STM32L151CB-A reference manual there are 2 option bytes and their complement in an 32 bit word. When the option byte complement does not fit the option byte, this error is generated. Overwriting the option bytes is a rather complex procedure but resetting the error bit is very easy: You must simply set the corresponding bit to one.

This is done in this piece of code:

![flashResetError](flashResetError.png)
Again the print-out from the program confirms that the error bit has been reset. 

![optionByteReg](images/optionByteReg.png)

Now we can erase the sector. Normally the flash is write protected and we must first unlock it with the HAL_FLASH_Unlock function. Once the erase has ended we write-lock the flash again. When writing the flash we have to go through the same procedure. 

![erasePage](images/erasePage.png)

Re-reading and printing the page contents shows that all bytes are zero after erase.

![afterFlashErase](images/afterFlashErase.png)

Then we can write the data and read back to verify. 

![writeFlashData](images/writeFlashData.png)