# writeArray()
Write a `HIGH` or a `LOW` value to a set of pin(s).

## Syntax
`writeArray(pins[], VALUE)`

## Parameters
`pins[]`: the array use to get which pins to write. data types: `uint16_t[n]` with `n` = number of MCP23017 chips and a 16bits ["Bitbool"](https://github.com/API-rep/MCP23017_Array/wiki/About-Bitbool-Format) data structure. Pin with `HIGH` bits (=1) are write to `VALUE` and pins with`LOW` bit (=0) are left unchanged.

`VALUE`: the value to set the pin. Allowed value: `HIGH` or `LOW`

## Returns
Nothing

## Notes and Warnings
The pins[] array use the same "byteBol" structure than [pinsMode(pin[], MODE)](https://github.com/API-rep/MCP23017_Array/wiki/pinsMode#notes-and-warnings). A TRUE bit will modify it's corresponding pin to `VALUE` and a FALSE bit will left pin unchanged.

## Example
Blink LEDs with writeArray() and data[] bitset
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
  My_Array.digitalWrite(LOW);          // (pre)set pins LOW
  My_Array.pinsMode(OUTPUT);           // set all pin of the array as input

}

void loop() {
    // blink LEDs 4 by 4
  for (uint8_t count = 0; count< 4; count++)
  {
    My_Array.digitalWrite(LOW);                // clear all output pins
    My_Array.writeArray(pinSet[count], HIGH);  // set pins HIGH from data array[]
    delay(500);
  }
}
```