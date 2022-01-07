# About Bitbool Format:
For memory optimisation, this library use a "BitBool" (or truebit) data structure to read or write pins values and modes. This is due to the fact that 

If you look at the [bool data type](https://www.arduino.cc/reference/en/language/variables/data-types/bool/), you'll notice that a boolean value use a byte (8 bits) of memory to be stored when only one bit is necessary. Bythis, each boolean value "loses" 7 bits of memory when it's used and it can be the cause of a lack of memory when you deal with a big amound of this data.

To solve this problem, programmers works with binary notation to store 8 boolean values into a byte. Refeer to Arduino playground for a nice explanation of [bit vs bool format](https://playground.arduino.cc/Code/BitMath/#bit_vs_bool).

In this case, pin's bitbool are stored on 2 bytes per MCP27017 chips (=16 bits fot it's 16 ports) and use the following scheme:
```
        <------------- MCP23017 CHIP 1 --------------->   ║   <------------- MCP23017 CHIP 2 ---------------> ║   <--- CHIP 3
PINS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   31|30|29|28|27|26|25|24|23|22|21|20|19|18|17|16 ║   32|33|34 ...
BITS -> 15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00   ║   15|14|13|12|11|10|09|08|07|06|05|04|03|02|01|00 ║   15|14|13 ...
BIN = 0b x  x  x  x  x  x  x  x  x  x  x  x  x  x  x  x   ║ 0b x  x  x  x  x  x  x  x  x  x  x  x  x  x  x  x ║ 0b x  x  x ...
    = 0bxxxxxxxxxxxxxxxx                                  ║ 0bxxxxxxxxxxxxxxxx
```
As result, the following data array structure with `n` = number of 23017 chips in the array and `x` = the boolean value for the matching pin.

```
uint16_t [n] = {0bxxxxxxxxxxxxxxxx, 0bxxxxxxxxxxxxxxxx, ... , 0bxxxxxxxxxxxxxxxx}
```
Unfortunately, due to binary notation, pin boolean value are ordered from right to left for each chips 16 bits values. This is not realy intuitive.