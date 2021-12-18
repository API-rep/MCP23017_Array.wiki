# digitalRead()
Read the specified pin to get its value.

## Syntax
`digitalRead(pin)`

## Parameters
`pin`: the pin number to read. Allowed data types: `int`

## Returns
`HIGH` or `LOW`

## Example
Blink LEDs tied to port with pinMode()
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array
MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Serial.begin(9600);                  // start serial bus 
  Wire.begin();                        // start I2C bus
  My_Array.begin();                    // initialize the array

  My_Array.pinsMode(INPUT);            // set all pin of the array as input
}

void loop() {
    // read each pins sequencialy and print out their value on serial monitor
  for (uint8_t pin = 0; pin < (chipInArray*16); pin++)
  {
    int value = My_Array.digitalRead(pin);

    Serial.println("Pin "); Serial.println(pin); Serial.println(" is ");

     if(value == 1) {
       Serial.print(HIGH);
     }
     else {
       Serial.print(LOW);
     }
    Serial.println(LOW);
    delay(500);
  }
}
```