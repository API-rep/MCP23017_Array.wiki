https://github.com/API-rep/MCP23017_Array/wiki/MCP23017_Array_Constructor# MCP23017_Array
It is the constructor of the MCP23017_Array class and must be declared for each chips array that you need.

## Syntax
`MCP23017_Array(chipInArray)`

`MCP23017_Array(chipInArray, arrayAddress)`

## Parameters
`chipInArray`: The number of MCP23017 present in the array. Allowed data types: `int`

`arrayAddress`: I2C Address of the first MCP23017 of the array. Default is 0x20 if not set. Allowed data types: `int`

## Returns
Nothing

## Example

## Notes and Warnings
All the I2C address of the chips must be consecutive. These can be set by tying A1-A2-A3 ports to ground or VCC to get an address in the range of 0x20 to 0x27. If another base address is specified, ensure that `chipInArray + arrayAddress` do not exceed 0x27 to keep adressing in range.

## See also
EXAMPLE An link to basic example with class instanciztion

