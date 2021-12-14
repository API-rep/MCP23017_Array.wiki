# pinMode()
Configures all or a set of pins to behave either as an input or an output.

## Syntax
`pinsMode(MODE)` Setup all pins of the array into `MODE` 

`pinsMode(pins[], MODE)` Setup a set of pin into `MODE`

## Parameters
`pins[]`: the data array[] use to store wich pins to set the mode of. Allowed data types: `uint16_t`

`MODE`: the mode to set the pins. Allowed value: `INPUT`, `OUTPUT`, or `INPUT_PULLUP`.

## Returns
Nothing

## Notes and Warnings
The pin[] array store a set of 16bits variable (one for each MCP23017 chip) use to store the list of pins to be set of. . The first


The pins[] array is use to store list of pins to be modified in "byteBol" mode. This mean that each bit of the 16 bits variable is use to store a boolean value. So, a bit set to TRUE (=1) will modify it's corresponding pin to MODE and a bit set to FALSE (=0) will left pin unchanged. Also, due to bit logic, the rightmost bit of the variable is the lower pin number, the lefmost is the bigger. To avoid hazardious isues, the number of uint16_t variable in pins[] MUST be aqual to number of chip present in the MCP23017 array.

## Example
Blink LEDs with pinsMode() and data[] bitset
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array
MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Wire.begin();                        // start I2C bus
  My_Array.begin(Wire);                // initialize the array

  ...  // set all pin of the array as input
}

void loop() {
  ...  // blink
}
```
## See also
[pinsMode()](https://www.arduino.cc/en/reference/wire) - Set the mode of mutiple pin at the same time