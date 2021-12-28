# About Interrupts:
Interrupts of MCP23017 are quite a bit different from Arduino's ones and need some explanations to be used.

## Interrupt bus:
A single MCP23017 use INTA and INTB ports to notify interrupts triggers. Each of these ports can be configured to different manners to fit your need (A/B mirrored, open-drain or active high/low outputs ...). For this library, the best way to "concatenate" all of these ports was to set an active low open drain bus. This principle is widely used in communication protocols where multiple clients share the same bus. 

By this, if one 23017 chip detects an interrupt condition, its INTA AND INTB ports (they are mirrored) are put to GND (LOW) until the reset of the interrupts. Once done, INTx ports come back to their default pending state and the bus keeps HIGH by its pullup resistor.

## Interrupts conditions:
MCP23017 offers 3 different conditions to generate interrupts from a pin state:
* `CHANGE` generate an interrupt when a pin goes from LOW to HIGH (rising) or HIGH to LOW (falling).
* `ON_LOW` generate and hold interrupt whenever a pin is LOW
* `ON_HIGH` generate and hold interrupt whenever a pin is HIGH

`CHANGE` act like Arduino's standard interrupt statement and interrupt bus have to be cleared by the call of clearInterrupt() or
readInterrupt(). `ON_LOW` and `ON_HIGH` are also similar to standard arduino `LOW` and **HIGH** interrupts statements and follow the same reset condition. So, an `ON_LOW` interrupt will reset **ONLY** if its attached pin **GO BACK** to default HIGH state **AND** after the call of clearInterrupt() or readInterrupt(). The `ON_HIGH` statement will follow the same logic too.

However, some logic in your code could easily help you to to go beyond this. 

## Example
Run code once for `ON_LOW` or `ON_HIGH` statement (full example [here](https://github.com/API-rep/MCP23017_Array/wiki/enableInterrupt#example)).

```
bool runOnce = false;                            // interrupt run once flag
...
void loop() {
  if (digitalRead(INTBUS_PIN) == LOW) {          // watch interrupt bus state
    if (runOnce == false) {
        // run your interrupt code here
      runOnce = true;                            // set runOnce flag "true"
    }
    My_Array.clearInterrupt();                   // reset interrupt bus
  }

  else {
    runOnce = false;                             // reset runOnce flag   
  }
}
```
Simulate falling statement  

```
code here
```
## See also
[Arduino interrupts reference](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/)