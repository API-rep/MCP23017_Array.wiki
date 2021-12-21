# readArray()
Read all pins and store their value into an array[].

## Syntax
`readArray(value[])`

## Parameters
`value[]`: the array use to store pins values. data types: `uint16_t[n]` with `n` = number of MCP23017 chips

## Returns
nothing, but write `value[]` array declared in main code.

## Notes and Warnings
... (WIP) Same as other array write/mode, format is "bitBool" (and bit for a same chip inverted)

## Example
Read pins of 2 MCP23017 chips and write their value on an other chip array.
```
#include <MCP23017_Array.h>

const int chipInArray = 2;                  // number of MCP23017 chips in each MCP23017 arrays
uint16_t mirrorArray[] = {0x0000,0x0000};   // data array[] use to mirror IO

MCP23017_Array inputArray(chipInArray);          // create an instance of MCP23017_Array class for input
MCP23017_Array outputArray(chipInArray,0x22);    // create an instance of MCP23017_Array class for output

void setup() {
  Wire.begin();                         // start I2C bus

  inputArray.begin();                   // initialize the MCP23017 output array
  inputArray.pinsMode(INPUT_PULLUP);    // and its pin as input 
  
  outputArray.begin();                  // initialize the MCP23017 input array
  outputArray.pinsMode(OUTPUT);         // and its pin as output
}

void loop() {
    // read inputArray pins state and store it into mirroArray[]
  inputArray.readArray(mirrorArray);
    // write mirroArray[] to outputArray pins
  outputArray.writeArray(mirrorArray);
}
```