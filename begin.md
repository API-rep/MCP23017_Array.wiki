# begin()
Initialize the array and configure all chips of the array with defaults settings

## Syntax
`begin()`

`begin(*theWire)`

## Parameters
`*theWire`: custom Wire instance to use for I2C communication

## Returns
Nothing

## Example
Example with a custom I2C bus setting
```
#include <MCP23017_Array.h>

const int chipInArray = 4;              // number of MCP23017 chips in the array
MCP23017_Array My_Array(chipInArray);   // create the Array

void setup() {
  Wire1.begin();                        // start second I2C bus (Arduino DUE i.e.)
  My_Array.begin(Wire1);                // initialize the array with a custom Wire bus
}

void loop() {
    // do some stuff
}
```
## See also
[Arduino Wire reference](https://www.arduino.cc/en/reference/wire) for I2C bus setup