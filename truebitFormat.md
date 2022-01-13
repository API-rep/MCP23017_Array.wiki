# truebitFormat()
Format a non standard "human readable" biset data structure into a truebit one and vice versa.

## Syntax
`truebitFormat(bitset[], pin)`

## Parameters
`bitset[]`: the bitset array to work on.

With standard bitset:
```
        <------------- MCP23017 CHIP 1 --------------->   ║   <------------- MCP23017 CHIP 2 ---------------> ║   <--- CHIP 3
PINS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   31|30|29|28|27|26|25|24|23|22|21|20|19|18|17|16 ║   48|47|46 ...
BITS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00 ║   15|14|13 ...
```
 And human readable bitset:
```
        <------------- MCP23017 CHIP 1 --------------->   ║   <------------- MCP23017 CHIP 2 ---------------> ║   <--- CHIP 3
PINS -> 00|01|02|03|04|05|06|07|08|09|10|11|12|13|14|15   ║   16|17|18|19|20|21|22|23|24|25|26|27|28|29|30|31 ║   32|33|34 ...
BITS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00 ║   15|14|13 ...
```

## Returns
nothing, but write `bitset[]` with it's new format.

## Notes and Warnings
This function was specialy designed to format 
