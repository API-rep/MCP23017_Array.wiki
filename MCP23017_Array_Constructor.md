# MCP23017_Array
It is the constructor of the MCP23017_Array class and must be invoked for each I/O array that you need

## Syntax
`MCP23017_Array(chipInArray)`

`MCP23017_Array(chipInArray, arrayAddress)`

## Parameters
`chipInArray`: The number of MCP23017 present in the array. Allowed data types: `int`

`arrayAddress`: I2C Address of the first MCP23017 of the array. Default is 0x20 if not set. Allowed data types: `int`

## Returns
Nothing

## Notes and Warnings
All I2C address of the chips must be consecutive. These can be set by tying A1-A2-A3 ports to ground or VCC to set an address in the range of 0x20 to 0x27 (see MCP23017 datasheet for more information). If another base address (arrayAddress) is specified, ensure that `chipInArray + arrayAddress` **do not exceed 0x28** to keep I2C query in the right range.