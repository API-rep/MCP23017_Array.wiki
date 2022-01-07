# pinMode()
Configures all or a set of pins to behave either as an input or an output.

## Syntax
`pinsMode(MODE)` Setup all pins of the array into `MODE` 

`pinsMode(pins[], MODE)` Setup a set of pin into `MODE`

## Parameters
`pins[]`: the array use to get which pins to set. data types: `uint16_t[n]` with `n` = number of MCP23017 chips and a 16bits ["bitbool"](https://github.com/API-rep/MCP23017_Array/wiki/About-Bitbool-Format) data structure.

`MODE`: the mode to set the pins. Allowed value: `INPUT`, `OUTPUT`, or `INPUT_PULLUP`.

## Returns
Nothing

## Notes and Warnings
The pins[] array store in 16 bits variables (one for each MCP23017 chip) the list of pins to be set of or not. Firsts 16 bits are use for the pins of the first chip, nexts 16 bits for the second chip, etc ... Each bit store a boolean value in a "byteBol" mode. This mean that it can be set to TRUE with a value of 1 or FALSE with a value of 0. A TRUE bit will modify it's corresponding pin to MODE and a FALSE bit will left pin unchanged. Also, due to bit logic, the rightmost bit of a 16 bits block is the lower pin number, the lefmost bit is the bigger.

## Example
Blink all LEDs tied to port together with pinsMode()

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

Blink LEDs with pinsMode() and data[] bitset
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array

//                                                     CHIP1               CHIP2
uint16_t pinSet[4] [chipInArray] = {   // PINS   [15-14  <-- 2-1-0]  [31-30  <-- 17-16] 
  {0x1111, 0x1111, 0x1111, 0x1111},    // BIN = 0b0001000100010001, 0b0001000100010001, ...
  {0x2222, 0x2222, 0x2222, 0x2222},    //     = 0b0010001000100010, 0b0010001000100010, ...
  {0x4444, 0x4444, 0x4444, 0x4444},    //     = 0b0100010001000100, 0b0100010001000100, ...
  {0x8888, 0x8888, 0x8888, 0x8888}     //     = 0b1000100010001000, 0b1000100010001000, ...
};

MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Wire.begin();                        // start I2C bus

  My_Array.begin();                    // initialize the array
  My_Array.pinsMode(INPUT);            // set all pin of the array as input
  My_Array.digitalWrite(HIGH);         // (pre)set pins HIGH
}

void loop() {
    // blink LEDs 4 by 4
  for (uint8_t count = 0; count< 4; count++)
  {
    My_Array.pinsMode(INPUT);                  // clear all output pins
    My_Array.pinsMode(pinSet[count], OUTPUT);  // set pins OUTPUT from data array[]
    delay(500);
  }
}
```
## See also
[Arduino 2D Array[]](https://www.delftstack.com/howto/arduino/arduino-2d-array/) - Multidimentional array explanation