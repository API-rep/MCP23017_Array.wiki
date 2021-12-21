# MCP23017 Arduino Library Reference

This Arduino library build an massive digital input/output array from Microchip MCP23017 I/O expander. So, up to 8 chips put on the same I2C bus can be managed as an unique device of maximum 128 I/O. Due to I2C communication, any device compatible whith Arduino Wire library should work whith this code. Lirary files are aivailable on the project repository. Please refere to [this guide](https://www.arduino.cc/en/guide/libraries) for installation instruction.

## Array Setup
Like others Arduino external liraries, the first thing to do is to include library header file in top of your Arduino code.

`#include <MCP23017_Array.h>`

After that, an instance of the MCP23017_Array class should be done to initialize the array with its harware configuation. At least the number of chips presents on the array must be specified at this step. Base address is optional. 

`MCP23017_Array My_Array(chipInArray);`

On the setup() section of your code, place the [begin()](https://github.com/API-rep/MCP23017_Array/wiki/begin) fuction to start the array. Special optional I2C parameters can be parsed here.

`My_Array.begin();`

## Ports Manipulation
Each port of the array is independent and can be configured like a classic Arduino pin via `pinMode(pin, MODE)` function. For convenience, `pinsMode(MODE)` and `pinsMode(bitset[], MODE)` funtions are also available to setup all or a set of pins at the same time. 

Reading and writing a pin can be do with `digitalRead(pin)` and `digitalWrite(pin, VALUE)` funtions. In the same way, all pins can be write with `digitalWrite(VALUE)` or `writeArray(value[])` for a set of pins. A read of the whole array is done with the function `readArray(value[])`.

## Interrupts Management
Interrupts features of the MCP23017 are also accesible through the library. For that, INTA and/or INTB outputs of each chips had to be connected on an active low open-drain bus. This one is usually connect to an input (pullup) pin of the contoller or other logic port device. Once triggered, interrupt bus remain LOW until a clearInterrupt() (TBD or readInterrupt()) is call.

Like fort ports manipulation, interrupts management include a set of functions to enable or disable interrupt for one, few or all pins of the array. Once triggered, interrupt can be cleared or readed to get the pin who occure the event.

 [+++ TBD: Note about interrupt structure (hold until cleared, only first one readed -> unsage regarding that) +++]

## Hardware Setup
MCP23017 is available in a commom DIP format or on breakout boards for SMD IC. Ensure that your own/future device have A0-A1-A2 ports exposed to properly configure I2C address of each chips.

## Credits
A special thanks to:

* Douglas Gilliland and its LandBoards_Digio128V2 library who provide the base of my code.
* Limor Fried and Ladyada Adafruit_MCP23017 library for the interrupt management and much more.
