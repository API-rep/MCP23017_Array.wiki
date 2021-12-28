# MCP23017 Arduino Library Reference
This Arduino library builds a massive digital input/output array from Microchip MCP23017 I/O expander. So, up to 8 chips put on the same I2C bus can be managed as a unique device of maximum 128 I/O. Due to I2C communication, any device compatible with the Arduino Wire library should work with this code. Library files are available on the project repository. Please refer to this guide for installation instruction.

## Array Setup
Like others Arduino external libraries, the first thing to do is to include library header file on top of your Arduino code.

`#include <MCP23017_Array.h>`

After that, an instance of the MCP23017_Array class should be done to initialize the array with its hardware configuration. At least the number of chips presents on the array must be specified at this step. The base address is optional. 

`MCP23017_Array My_Array(chipInArray);`

In the setup () section of your code, place the [begin()](https://github.com/API-rep/MCP23017_Array/wiki/begin) function to start the array. Special optional I2C parameters can be parsed here.

`My_Array.begin();`

## Ports Manipulation
Each port of the array is independent and can be configured like a classic Arduino pin via `pinMode(pin, MODE)` function. For convenience, `pinsMode(MODE)` and `pinsMode(bitset[], MODE)` functions are also available to set up all or a set of pins at the same time. 

Reading and writing a pin can do with `digitalRead(pin)` and `digitalWrite(pin, VALUE)` functions. In the same way, all pins can be written with `digitalWrite(VALUE)` or `writeArray(value[])` for a set of pins. A read of the whole array is done with the function `readArray(value[])`.

## Interrupts Management
Interrupts features of the MCP23017 are also accessible through the library. Like ports manipulation, interrupt management include a set of functions to enable or disable interrupts for one, few or all pins of the array.

To be used, all INTA and/or INTB outputs of each chip have to be connected on an active low open-drain bus. This one is usually connected to an input (pullup) pin of the controller or other gate of logic device. Once triggered, interrupt bus remain LOW until a `clearInterrupt()` or `readInterrupt()` is called and reset conditions meets. See ["About Interrupt"](https://github.com/API-rep/MCP23017_Array/wiki/About-Interrupt) page for more informations about this.

## Hardware Setup
MCP23017 is available in a common DIP format or on breakout boards for SMD IC. Ensure that your own/future device have A0-A1-A2 ports exposed to properly configure I2C address of each chip.

## Credits
A special thanks to:

* Douglas Gilliland and its LandBoards_Digio128V2 library who provides the base of my code.
* Limor Fried and Ladyada Adafruit_MCP23017 library for the interrupt management and much more.
