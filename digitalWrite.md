# digitalWrite()
Write a `HIGH` or a `LOW` value to a single or all digital pin(s).

## Syntax
`digitalWrite(pin, VALUE)`: Write a single pin `HIGH` or `LOW`

`digitalWrite(VALUE)`: Write all pins `HIGH` or `LOW`

## Parameters
`pin`: the pin number to set of. Allowed data types: `int`

`VALUE`: the value to set the pin. Allowed value: `HIGH` or `LOW`.

## Returns
Nothing

## Example
Blink all LEDs tied to port together with digitalWrite()
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array
MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Wire.begin();                        // start I2C bus
  My_Array.begin();                    // initialize the array

  My_Array.pinsMode(OUTPUT);           // set all pin of the array as input
}

void loop() {
    // blink all LEDs together
  My_Array.digitalWrite(HIGH);
  delay(1000);
  My_Array.digitalWrite(LOW);
  delay(1000);
}
```

Blink LEDs tied to port Sequentially with digitalWrite()
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array
MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Wire.begin();                        // start I2C bus
  My_Array.begin();                    // initialize the array

  My_Array.digitalWrite(LOW);          // (pre)set all pins LOW
  My_Array.pinsMode(OUTPUT);           // set all pin of the array as output

}

void loop() {
    // blink each LEDs Sequentially
  for (uint8_t pin = 0; pin < (chipInArray*16); pin++)
  {
    My_Array.digitalWrite(pin, HIGH);
    delay(50);
    My_Array.digitalWrite(LOW);
    delay(50);
  }
}
```