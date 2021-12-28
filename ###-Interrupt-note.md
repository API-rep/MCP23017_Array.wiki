Warning, falling and rizing interrupt differ than arduino interrupts. That mean that interrupt will remain active until return to default state of the pin. If interrupt condition remain true, a clearInterupt will not reset interrupt bus.
So falling will be best suited with LOW keyword and rizing with HIGH keyword (if arduino #defined does not conflict with "change" keyword).

# Note about interrupts:
Interrupts of MCP23017 is quite a bit different from Arduino's ones and need some explanations to be used.

## Interrupt bus:
A single MCP23017 use INTA and INTB ports to notify interrupts triggers. Each of these ports can be configured to differents manners to fit your need (A/B mirrored, opendrain or active high/low outputs ...).
For this library, the best way to "concatenate" all of these ports was to set an active low open drain bus. This principe is widely use in communication protocols where multiple clients share the same bus. 

By this, if one 23017 chip detect an interrupt condition, its INTA AND INTB ports (they are mirrored ) are put to GND (LOW) until interrupt reset. Once done, INTx ports come back to they default pending state and keep HIGH by the bus pullup resistor.

## Interrupts conditions:
MCP23017 offers 3 differents conditions to generate interrupts from a pin state:
* `CHANGE` generate an interrupt when an pin go from LOW to HIGH (rising) or HIGH to LOW (falling).
* `ON_LOW` generate an interrupt when an pin is LOW
* `ON_HIGH` generate an interrupt when an pin is HIGH

`CHANGE` act like Arduino's standard interrupt statement and interrupt bus have to be cleared by the call of clearInterrupt() or
readInterrupt(). `ON_LOW` and `ON_HIGH` are also similar to standand falling and rising statements **except** for interrupt bus reset condition. An `ON_LOW` interrupt will reset **ONLY** if its attached pin **GO BACK** to default HIGH state **AND** after the call of clearInterrupt() or readInterrupt(). The `ON_HIGH` statement will follow the same logic too.

However, some logic in your code could easily help you to to go beyond this. 

## Example
Run code once for `ON_LOW` and `ON_HIGH` statement

```
Example code
```

## See also
[Arduino Wire reference](https://www.arduino.cc/en/reference/wire) for I2C bus setup