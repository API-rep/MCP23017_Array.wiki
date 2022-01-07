## enableInterrupts()
Enable interrupts for all or a set of pins.

## Syntax
`enableInterrupts(MODE)` Setup interrupts for all pins 

`enableInterrupts(pins[], MODE)` Setup interrupts for a set of pins 

## Parameters
`pins[]`: the array use to get which pins to enable. data types: `uint16_t[n]` with `n` = number of MCP23017 chips and a 16bits ["Bitbool"](https://github.com/API-rep/MCP23017_Array/wiki/About-Bitbool-Format) data structure. Pin with `HIGH` bits (=1) have interrupted enabled and pins with`LOW` bit (=0) are left unchanged.

`MODE`: the mode to set the pins. Allowed value: `CHANGE`, `ON_LOW`or `ON_HIGH`.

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
int ledPin = LED_BUILTIN;              // Bultin LED to turn on at interrupt trigger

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
    pinMode(ledPin, INPUT);                       // clear previous LED turned on
    ledPin = readInterrupt() + 1;                 // turn on corresponding LED
    pinMode(ledPin, OUTPUT);
  }
}
```