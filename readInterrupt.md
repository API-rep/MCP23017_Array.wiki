## readInterrupt()

 [+++ TBD: Note about interrupt structure (hold until cleared, only first one readed -> unsage regarding that) +++]
 
Get the pin who occure the interrupt event on interrupt bus.

## Syntax
`readInterrupt()`

## Returns
`int` : The pin number who occure interrupt

## Notes and Warnings
If most than one pin occure the interrupt, only the first one number will be returned by `readInterrupt()`. The other will be simply discared.
Also, after the read, interrupt event will be automaticly cleared and the bus released.

## Example
Setup and watch I/O array interrupts bus
```
#include <MCP23017_Array.h>

const int chipInArray = 4;                       // number of MCP23017 chips in the array
const int intBusPin = 2;                         // pin of the controller connected to the I/O array interrupt bud
int intPin = -1;                                 // the pin who occure the interrupt

MCP23017_Array My_Array(chipInArray);            // create the Array

void setup() {
  Wire.begin();                                  // start I2C bus

  My_Array.begin();                              // initialize the array
  My_Array.pinsMode(INPUT_PULLUP);               // set all pin of the array as input
  My_Array.enableInterrupts(FALLING);            // enable interrupst for all pins

  pinMode(intBusPin, INPUT_PULLUP);              // interrupts bus input
}

void loop() {
  if (digitalRead(intBusPin) == LOW) {
    intPin = readInterrupt();

    // do something with intPin value
  }
}
```
## See also
Wikipedia [interrupt](https://en.wikipedia.org/wiki/Interrupt) explanation page