# truebitSet()
Set to 1 a bit attached to a pin into a [bitset](https://github.com/API-rep/MCP23017_Array/wiki/About-Bitset-Format).

## Syntax
`truebitSet(bitset[], pin)`

## Parameters
`bitset[]`: the bitset array to work on.

`pin`: the pin attached to the bit to set.

## Returns
Nothing


## Example
Set to 1 all 4 multiple bit of a bitset[]

```
#include <MCP23017_Array.h>

const int chipInArray = 4;                                         // number of MCP23017 chips in the array
uint16_t bitset [chipInArray] = {0x0000, 0x0000, 0x0000, 0x0000};  // bitset set to full 0

MCP23017_Array My_Array(chipInArray);                              // create the chips Array

for (int pin = 0; pin < (chipInArray * 16); pin += 4)
{
  My_Array.truebitSet(bitset, pin);
}

//                            CHIP1               CHIP2
//               PINS   [15-14  <-- 2-1-0]  [31-30  <-- 17-16] 
// bitset[] is now == {0b0001000100010001, 0b0001000100010001, ...
```