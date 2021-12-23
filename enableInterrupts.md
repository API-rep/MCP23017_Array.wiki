## enableInterrupts()
Configures interrupts for all or a set of pins.

## Syntax
`enableInterrupts(MODE)` Setup interrupts for all pins 

`enableInterrupts(pins[], MODE)` Setup interrupts for a set of pins 

## Parameters
`pins[]`: the data array[] use to store wich pins to set the mode of. Allowed data types: `uint16_t`

`MODE`: the mode to set the pins. Allowed value: `CHANGE`, `FALLING `or `RISING`.

## Returns
Nothing

## Notes and Warnings
The pins[] array is in bitbool mode. See explanation page ... (TDB)

## Example
Setup interrupt for pair pins and turn on the LED tied to the next pin when an interrupt occure.
```
#include <MCP23017_Array.h>

const int chipInArray = 4;             // number of MCP23017 chips in the array

                                                                                        CHIP1               CHIP2
                                                                       // PINS   [15-14  <-- 2-1-0]  [31-30  <-- 17-16]
uint16_t pinSet[4] [chipInArray] = {0xAAAA, 0xAAAA, 0xAAAA, 0xAAAA};   // BIN = 0b1010101010101010, 0b1010101010101010, ...

MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Wire.begin();                        // start I2C bus

  My_Array.begin();                    // initialize the array
  My_Array.pinsMode(INPUT_PULLUP);     // set all pin of the array as input
 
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