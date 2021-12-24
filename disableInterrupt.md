# disableInterrupt()
Disable interrupt for a pin of the array.

## Syntax
`disableInterrupt(pin)` 

## Parameters
`pin`: the pin to clear. Allowed data types: `int`

## Returns
Nothing

## Example
Setup interrupts for all pin except one
```
#include <MCP23017_Array.h>

const int chipInArray = 4;                       // number of MCP23017 chips in the array
const int noIntPin = 5;                          // Pin of the I/O array to not set interrupt

MCP23017_Array My_Array(chipInArray);            // create the Array

void setup() {
  Wire.begin();                                  // start I2C bus

  My_Array.begin();                              // initialize the array
  My_Array.pinsMode(INPUT_PULLUP);               // set all pin of the array as input
  My_Array.enableInterrupts(FALLING);            // enable interrupt for all pin ...
  My_Array.disableInterrupt(noIntPin);           // ... except for noIntPin

  pinMode(intBusPin, INPUT_PULLUP);              // interrupts bus input
}

void loop() {
  // do something
}
```
## See also
Wikipedia [interrupt](https://en.wikipedia.org/wiki/Interrupt) explanation page