# truebitFormat()
Format a "human readable" biset data structure into a truebit one and vice versa.

## Syntax
`truebitFormat(bitset[], pin)`

## Parameters
`bitset[]`: the bitset array to work on.

With standard bitset:
```
        <------------- MCP23017 CHIP 1 --------------->   ║   <------------- MCP23017 CHIP 2 ---------------> ║   <--- CHIP 3
BITS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00 ║   15|14|13 ...
PINS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   31|30|29|28|27|26|25|24|23|22|21|20|19|18|17|16 ║   48|47|46 ...
BIN = 0b15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║ 0b31|30|29|28|27|26|25|24|23|22|21|20|19|18|17|16 ║ 0b48|47|46 ...
    =  0bxxxxxxxxxxxxxxx                                    0bxxxxxxxxxxxxxxxx                                  0bxxx ...
```
 And human readable bitset:
```
        <------------- MCP23017 CHIP 1 --------------->   ║   <------------- MCP23017 CHIP 2 ---------------> ║   <--- CHIP 3
BITS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00 ║   15|14|13 ...
PINS -> 00|01|02|03|04|05|06|07|08|09|10|11|12|13|14|15   ║   16|17|18|19|20|21|22|23|24|25|26|27|28|29|30|31 ║   32|33|34 ...
BIN = 0b00|01|02|03|04|05|06|07|08|09|10|11|12|13|14|15   ║ 0b16|17|18|19|20|21|22|23|24|25|26|27|28|29|30|31 ║ 0b32|33|34 ...
    = 0bxxxxxxxxxxxxxxxx                                    0bxxxxxxxxxxxxxxxx                                  0bxxx ...
```

## Returns
nothing, but write `bitset[]` with it's new format.

## Notes and Warnings
[TO REWORK] The "human readable" format have been implemented to aid binary notatation (0bxxx..) readability. By this, bitset can be write from left to right in main code and format (translate) once to be used by the library. Note that set, clear etc MUST be invoqued fo a translate bister, not on human readable.
