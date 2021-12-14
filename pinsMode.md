# pinMode()
Configures all or a set of pins to behave either as an input or an output.

## Syntax
`pinsMode(MODE)` Setup all pins of the array into `MODE` 

`pinsMode(pin[], MODE)` Setup a set of pin into `MODE`

## Parameters
`pin[]`: the data array[] use to store pins numbers to set the mode of. Allowed data types: `uint16_t`

`MODE`: the mode to set the pins. Allowed value: `INPUT`, `OUTPUT`, or `INPUT_PULLUP`.

## Returns
Nothing

## Notes and Warnings
The data array[] use to store pin bitset is in "byteBol" mode. 

## Example
Example with a custom I2C bus setting
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array
MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Wire.begin();                        // start second I2C bus (Arduino DUE i.e.)
  My_Array.begin(Wire);                // initialize the array with a custom Wire bus

    // set all pin of the array as input
  for (uint8_t pin = 0; pin < (chipInArray*16); pin++)
  {
    My_Array.pinMode(pin, INPUT);
  }
}

void loop() {
    // do some stuff
}
```
## See also
[pinsMode()](https://www.arduino.cc/en/reference/wire) - Set the mode of mutiple pin at the same time