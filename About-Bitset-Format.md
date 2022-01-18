# About Bitset Format:
For memory optimisation, this library use a "truebit" data structure to store pins values and modes.

If you look at the [bool data type](https://www.arduino.cc/reference/en/language/variables/data-types/bool/), you'll notice that a boolean value use a byte (8 bits) of memory to be stored when only one bit is necessary. Bythis, each boolean value spends 7 bits of unused memory and it can be the cause of a lack of memory when you deal with a big amound of this data.

To solve this problem, programmers works with binary notation to store 8 boolean values into a byte. Refeer to Arduino playground for a nice explanation of [bit vs bool format](https://playground.arduino.cc/Code/BitMath/#bit_vs_bool).

In this library, pin's bitset are stored on 2 bytes per MCP27017 chips (16 bits fot it's 16 ports) and use the following scheme:
```
        <------------- MCP23017 CHIP 1 --------------->   ║   <------------- MCP23017 CHIP 2 ---------------> ║   <--- CHIP 3
BITS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00 ║   15|14|13 ...
PINS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   31|30|29|28|27|26|25|24|23|22|21|20|19|18|17|16 ║   48|47|46 ...
BIN = 0b15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║ 0b31|30|29|28|27|26|25|24|23|22|21|20|19|18|17|16 ║ 0b48|47|46 ...
    =  0bxxxxxxxxxxxxxxx                                    0bxxxxxxxxxxxxxxxx                                  0bxxx ...
```
As result, the following bitset structure with `n` = number of 23017 chips in the array and `x` = the boolean value for the matching pin.

```
uint16_t [n] = {0bxxxxxxxxxxxxxxxx, 0bxxxxxxxxxxxxxxxx, ... , 0bxxxxxxxxxxxxxxxx}
```
Unfortunately, due to binary notation, pin boolean value are ordered from right to left for each 16 bits values of chips. This is not realy intuitive and some tools to manipulate a bitset were created to [set](https://github.com/API-rep/MCP23017_Array/wiki/truebitSet), [clear](https://github.com/API-rep/MCP23017_Array/wiki/truebitClear) or [read](https://github.com/API-rep/MCP23017_Array/wiki/truebitRead) a bit attached to a pin.