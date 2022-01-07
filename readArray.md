# readArray()
Read all pins and store their value into an array[].

## Syntax
`readArray(value[])`

## Parameters
`value[]`: the array use to store pins values. data types: `uint16_t[n]` with `n` = number of MCP23017 chips and a 16bits ["bitbool"](https://github.com/API-rep/MCP23017_Array/wiki/About-Bitbool-Format) data structure.

## Returns
nothing, but write `value[]` array declared in main code.

## Notes and Warnings
... (WIP) Same as other array write/mode, format is "bitBool" (and bit for a same chip inverted)

## Example
Read pins of a chip array and write their value into another one.
```
#include <MCP23017_Array.h>

const int chipInArray = 2;                      // number of MCP23017 chips in each MCP23017 arrays
uint16_t mirrorArray[] = {0x0000,0x0000};       // data array[] use to mirror IO

MCP23017_Array inputArray(chipInArray);         // create an instance of MCP23017_Array class for input array
MCP23017_Array outputArray(chipInArray,0x22);   // create an instance of MCP23017_Array class for output array

void setup() {
  Wire.begin();                                 // start I2C bus

  inputArray.begin();                           // initialize the MCP23017 output array
  inputArray.pinsMode(INPUT_PULLUP);            // and its pin as input 
  
  outputArray.begin();                          // initialize the MCP23017 input array
  inputArray.digitalWrite(LOW);                 // preset inputArray pins LOW
  outputArray.pinsMode(OUTPUT);                 // and its pin as output
}

void loop() {
  inputArray.readArray(mirrorArray);            // read inputArray pins state and store it into mirroArray[]
  
  outputArray.digitalWrite(LOW);                // read inputArray pins state and store it into mirroArray[]
  outputArray.writeArray(mirrorArray, HIGH);    // write mirrorArray[] to outputArray pins
}
```