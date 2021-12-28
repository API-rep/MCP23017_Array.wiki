# Note about interrupts:
Interrupts of MCP23017 is quite a bit different from Arduino's ones and need some explanations to be used.

## Interrupt bus:
A single MCP23017 use INTA and INTB ports to notify interrupts triggers. Each of these ports can be configured to differents manners to fit your need (A/B mirrored, opendrain or active high/low outputs ...).
For this library, the best way to "concatenate" all of these ports was to set an active low open drain bus. This principe is widely use in communication protocols where multiple clients share the same bus. 

By this, if one 23017 chip detect an interrupt condition, its INTA AND INTB ports (they are mirrored ) are put to GND (LOW) until interrupt reset. Once done, INTx ports come back to they default pending state and keep HIGH by the bus pullup resistor.

## Interrupts conditions:
MCP23017 offers 3 differents conditions to generate interrupts from a pin state:
* `CHANGE` generate an interrupt when an pin go from LOW to HIGH (rising) or HIGH to LOW (falling).
* `ON_LOW` generate an hold interrupt whenever an pin is LOW
* `ON_HIGH` generate an hold interrupt whenever an pin is HIGH

`CHANGE` act like Arduino's standard interrupt statement and interrupt bus have to be cleared by the call of clearInterrupt() or
readInterrupt(). `ON_LOW` and `ON_HIGH` are also similar to standard arduino `LOW` and **HIGH** interrupts statements and follow the same reset condition. So, an `ON_LOW` interrupt will reset **ONLY** if its attached pin **GO BACK** to default HIGH state **AND** after the call of clearInterrupt() or readInterrupt(). The `ON_HIGH` statement will follow the same logic too.

However, some logic in your code could easily help you to to go beyond this. 

## Example
Run code once for `ON_LOW` or `ON_HIGH` statement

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