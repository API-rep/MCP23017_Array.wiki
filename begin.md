# begin()
Initialize the array and configure all chips with default settings

## Syntax
`begin()`

`begin(*theWire)`

## Parameters
`*theWire`: custom Wire instance to use for I2C communication

## Returns
Nothing

## Example
Use second I2C bus of arduino DUE
```
#include <MCP23017_Array.h>

const int chipInArray = 4;              // number of MCP23017 chips in arrays
MCP23017_Array My_Array(chipInArray);   // create the Array

void setup() {
  Wire1.begin();                        // start second I2C bus (Arduino DUE i.e.)
  My_Array.begin(&Wire1);                // initialize the array with a custom Wire bus
}

void loop() {
    // do some stuff
}
```

Use two I2C bus with custom pin/speed settings on ESP32 to blink LED sequencially
```
#include <MCP23017_Array.h>
#include <Wire.h>

const int chipInArray = 4;                  // number of MCP23017 chips in the array

MCP23017_Array I2C_One_Array(chipInArray);  // create instance of array tied to I2C_One
MCP23017_Array I2C_Two_Array(chipInArray);  // create instance of array tied to I2C_Two

TwoWire I2C_One = TwoWire(0);               // create instance of I2C_One bus
TwoWire I2C_Two = TwoWire(1);               // create instance of I2C_Two bus

void setup() {
  I2C_One.begin(5, 18, 400000);             // start first I2C bus with custom pin and clock settings
  I2C_Two.begin(19, 21, 400000);            // start second I2C bus with custom pin and clock settings
  
  I2C_One_Array.begin(&I2C_One);            // initialize the first array with I2C_One bus
  I2C_Two_Array.begin(&I2C_Two);            // initialize the second array
  
  I2C_One_Array.pinsMode(INPUT);            // set all pin of the fist array as input
  I2C_One_Array.digitalWrite(HIGH);         // (pre)set all pins HIGH

  I2C_Two_Array.pinsMode(INPUT);            // set all pin of the secondarray as input
  I2C_Two_Array.digitalWrite(HIGH);         // (pre)set all pins HIGH
}

void loop() {
    // blink each LEDs of the two array sequencially
  for (uint8_t pin = 0; pin < (chipInArray*16); pin++)
  {
    I2C_One_Array.pinMode(pin, OUTPUT);
    I2C_Two_Array.pinMode(pin, OUTPUT);
    
    delay(500);
    
    I2C_One_Array.pinMode(pin, INPUT);
    I2C_Two_Array.pinMode(pin, INPUT);

    delay(500);
  }
}
```

## See also
[Arduino Wire reference](https://www.arduino.cc/en/reference/wire) for I2C bus setup