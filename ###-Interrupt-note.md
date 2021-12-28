Warning, falling and rizing interrupt differ than arduino interrupts. That mean that interrupt will remain active until return to default state of the pin. If interrupt condition remain true, a clearInterupt will not reset interrupt bus.
So falling will be best suited with LOW keyword and rizing with HIGH keyword (if arduino #defined does not conflict with "change" keyword).

# Note about interrupts:
Interrupts of MCP23017 is quite a bit different from Arduino's ones and need some explanations to be used.

## Interrupt bus:
A single MCP23017 use INTA and INTB ports to notify interrupts trigger. Each of these ports can be configured to different manner to fit your need (A/B mirrored, opendrain outputs or active high/low ...).
For this library, the best way to "concatenate" all of these ports was to use an active low open drain bus. This principe is widely (This bus have been designed to act 

`begin(*theWire)`

## Parameters
`*theWire`: custom Wire instance to use for I2C communication

## Returns
Nothing

## Example
Use second I2C bus of arduino DUE
```
Example code
```

## See also
[Arduino Wire reference](https://www.arduino.cc/en/reference/wire) for I2C bus setup