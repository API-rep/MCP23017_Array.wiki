# pinMode()
Configures the specified pin to behave either as an input or an output.

## Syntax
`pinMode(pin, MODE)`

## Parameters
`pin`: the array pin number to set the mode of. Allowed data types: `int`

`MODE`: the mode to set the pin. Allowed value: `INPUT`, `OUTPUT`, or `INPUT_PULLUP`.

## Returns
Nothing

## Example
Blink LEDs tied to port with pinMode()
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array
MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Wire.begin();                        // start I2C bus
  My_Array.begin();                    // initialize the array

  My_Array.pinsMode(INPUT);            // set all pin of the array as input
  My_Array.digitalWrite(HIGH);         // (pre)set all pins HIGH
}

void loop() {
    // blink each LEDs sequencialy
  for (uint8_t pin = 0; pin < (chipInArray*16); pin++)
  {
    My_Array.pinMode(pin, OUTPUT);
    delay(500);
    My_Array.pinMode(pin, INPUT);
    delay(500);
  }
}
```
## See also
[pinsMode()](https://www.arduino.cc/en/reference/wire) - Set the mode of mutiple pin at the same time