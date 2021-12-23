# enableInterrupt()
Enable interrupt for a pin of the array.

## Syntax
`enableInterrupt(pin, MODE)` 

## Parameters
`pin`: the pin to configure. Allowed data types: `uint16_t`

`MODE`: the mode to set the pin. Allowed value: `CHANGE`, `FALLING `or `RISING`.

## Returns
Nothing

## Example
Setup and watch I/O array interrupts bus
```
#include <MCP23017_Array.h>

const int chipInArray = 4;                       // number of MCP23017 chips in the array
const int intBusPin= 2;                          // pin of the controller connected to the I/O array interrupt bud
const int intArrayPin= 5;                        // Pin of the I/O array to enable interrupt

MCP23017_Array My_Array(chipInArray);            // create the Array

void setup() {
  Wire.begin();                                  // start I2C bus

  My_Array.begin();                              // initialize the array
  My_Array.pinsMode(INPUT_PULLUP);               // set all pin of the array as input
  My_Array.enableInterrupt(intArrayPin, FALLING) // enable interrupt for array pin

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