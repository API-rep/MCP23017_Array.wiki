# MCP23017 Arduino Library Reference

This Arduino library build an massive digital input/output array from Microchip MCP23017 I/O expander. So, up to 8 chips put on the same I2C bus can be managed as an unique device of maximum 128 I/O. Due to I2C communication, any device compatible whith Arduino Wire library should work whith this code. Lirary files are aivailable on the project repository. Please refere to this guide for installation instruction.

## Array Setup
Like others Arduino external liraries, the first thing to do is to include library header file in top of your Arduino code.

`#include <MCP23017_Array.h>`

After that, an instance of the MCP23017_Array class should be done to initialize the array whith its harware configuation. At least the number of chips presents on the array must be specified at this step. Base address is optional. 

`MCP23017_Array My_Array(chipInArray);`

On the setup() section of your code, place the begin() fuction to start the array. Special optional I2C parameters can be parsed her.

`My_Array.begin();`

## Ports Manipulation
Each port of the array is independent and can be configured like a classic Arduino pin via pinMode(pin, MODE) function. For convenience, pinsMode(MODE) and pinsMode(bitset[], MODE) funtions are also available to setup all or a set of pins at the same time. 

// On the same way, an output pin can be write and read with digitalWrite(pin, VALUE) and digitalRead(pin) funtion. To write 


//  Interrupts features of the MCP23017 are also accesible through this library.