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
const int intBusPin= 2;                // pin of the controller connected to the I/O array interrupt bud
int ledPin =1;                         // pin of the LED to turn on at interrupt trigger

                                                                             CHIP1               CHIP2
                                                             // PINS   [15-14  <-- 2-1-0]  [31-30  <-- 17-16]
uint16_t [chipInArray] = {0xAAAA, 0xAAAA, 0xAAAA, 0xAAAA};   // BIN = 0b1010101010101010, 0b1010101010101010, ...

MCP23017_Array My_Array(chipInArray);  // create the Array

void setup() {
  Wire.begin();                                   // start I2C bus

  My_Array.begin();                               // initialize the array
  My_Array.pinsMode(INPUT_PULLUP);                // set all pin of the array as input
  My_Array.digitalWrite(HIGH);                    // preset output pins HIGH
  My_Array.enableInterrupts(chipInArray, FALLING) // enable interrupt for array pins

  pinMode(intBusPin, INPUT_PULLUP);               // interrupts bus input
}

void loop() {
  if (digitalRead(intBusPin) == LOW) {
    pinMode(ledPin , INPUT);                      // clear previous LED turned on
    ledPin = readInterrupt() + 1;                 // turn on corresponding LED
    pinMode(ledPin , OUTPUT);
  }
}
```
## See also
[Arduino 2D Array[]](https://www.delftstack.com/howto/arduino/arduino-2d-array/) - Multidimentional array explanation