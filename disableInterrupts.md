## disableInterrupts()
Disable interrupts for all or a set of pins.

## Syntax
`disableInterrupts()` Disable interrupts for all pins 

`disableInterrupts(pins[])` Disable interrupts for a set of pins 

## Parameters
`pins[]`: `pins[]`: the array use to get which pins to disable. data types: `uint16_t[n]` with `n` = number of MCP23017 chips and a 16bits ["Bitbool"](https://github.com/API-rep/MCP23017_Array/wiki/About-Bitbool-Format) data structure. Pin with `HIGH` bits (=1) have interrupted diabled and pins with`LOW` bit (=0) are left unchanged.

## Returns
Nothing

## Notes and Warnings
An interrupt pinset disabled by `disableInterrupts()` can be restore with a `restoreInterrupts()`.

## Example
Setup interrupt for all pins and disable them once triggered.
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array
const int intBusPin= 2;                // pin of the controller connected to the I/O array interrupt bus

void setup() {
  Wire.begin();                                   // start I2C bus

  My_Array.begin();                               // initialize the array
  My_Array.pinsMode(INPUT_PULLUP);                // set all pin of the array as input
  My_Array.enableInterrupts(FALLING)              // enable interrupt for array pins

  pinMode(intBusPin, INPUT_PULLUP);               // interrupts bus input
}

void loop() {
  if (digitalRead(intBusPin) == LOW) {            // disable interrupts once triggered
    disableInterrupts();
  }
}
```