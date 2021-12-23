readInterrupt()

 [+++ TBD: Note about interrupt structure (hold until cleared, only first one readed -> unsage regarding that) +++]

clearInterrupt()
 
Clear interrupt event occure on interrupt bus.

## Syntax
`clearInterrupt()` 

## Returns
Nothing

## Notes and Warnings
`clearInterrupt()` only reset interrupt bus without any value return. Use readInterrupt() if you had to get the pin who occure the interrupt.

## Example
Setup and watch I/O array interrupts bus
```
#include <MCP23017_Array.h>

const int chipInArray = 4;                       // number of MCP23017 chips in the array
const int intBusPin= 2;                          // pin of the controller connected to the I/O array interrupt bud

MCP23017_Array My_Array(chipInArray);            // create the Array

void setup() {
  Wire.begin();                                  // start I2C bus

  My_Array.begin();                              // initialize the array
  My_Array.pinsMode(INPUT_PULLUP);               // set all pin of the array as input
  My_Array.enableInterrupts(FALLING)             // enable interrupst for all pins

  pinMode(intBusPin, INPUT_PULLUP);              // interrupts bus input
}

void loop() {
  if (digitalRead(intBusPin) == LOW) {
    // do something

   My_Array.clearInterrupt();                    // reset interrupt bus
  }
}
```
## See also
Wikipedia [interrupt](https://en.wikipedia.org/wiki/Interrupt) explanation page