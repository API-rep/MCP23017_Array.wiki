# readArray()
Read all pins and store their value into an array[].

## Syntax
`readArray(value[])`

## Parameters
`value[]`: the array use to store pins values. data types: `uint16_t[n]` with `n` = number of MCP23017 chips

## Returns
nothing, but write `value[]` array

## Notes and Warnings
... (WIP) Same as other array write/mode, format is "bitBool" (and bit for a same chip inverted)

## Example
Read pins of 2 MCP23017 chips and write their value on 2 others.