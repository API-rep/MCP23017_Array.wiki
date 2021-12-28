# enableInterrupt()
Enable interrupt for a pin of the array.

## Syntax
`enableInterrupt(pin, MODE)` 

## Parameters
`pin`: the pin to configure. Allowed data types: `int`

`MODE`: the mode to set the pin. Allowed value: `CHANGE`, `FALLING `or `RISING`.

## Returns
Nothing

## Example
Set interrupt for `intPin` and print over serial when it occure
```
#include <MCP23017_Array.h>

const int chipInArray = 4;                       // number of MCP23017 chips in the array
const int intBusPin = 11;                        // pin of the controller connected to the I/O array interrupt bus
const int intPin = 5;                            // Pin of the I/O array to enable interrupt
bool runOnce = false;                            // interrupt run once flag

MCP23017_Array My_Array(chipInArray);            // create the Array

void setup() {
  Serial.begin(9600);                            // start serial bus 
  Wire.begin();                                  // start I2C bus

  My_Array.begin();                              // initialize the array
  My_Array.pinsMode(INPUT_PULLUP);               // set all pin of the array as input
  My_Array.enableInterrupt(intPin, ON_LOW);      // enable interrupt for low state

  pinMode(intBusPin, INPUT_PULLUP);              // interrupts bus input
}

void loop() {
  if (digitalRead(intBusPin) == LOW) {          // watch interrupt bus state
    if (runOnce == false) {
      Serial.print("Interrupt occure for pin ");
      Serial.println(intPin);

      runOnce = true;                            // set runOnce flag "true"
    }
    My_Array.clearInterrupt();                 // reset interrupt bus
  }

  else {
    runOnce = false;                             // reset runOnce flag   
  }
}
```
## See also
Wikipedia [interrupt](https://en.wikipedia.org/wiki/Interrupt) explanation page