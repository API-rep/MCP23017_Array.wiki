# About Bitbool Format:
For memory optimisation, this library use a "BitBool" (or truebit) data structure to read or write pins values and modes. This is due to the fact that 

If you look at the [bool data type](https://www.arduino.cc/reference/en/language/variables/data-types/bool/), you'll notice that a boolean value use a byte (8 bits) of memory to be stored when only one bit is necessary. Bythis, each boolean value "loses" 7 bits of memory when it's used and it can be the cause of a lack of memory when you deal with a big amound of this data.

To solve this problem, programmers works with binary notation to store 8 boolean values into a byte. Refeer to Arduino playground for a nice explanation of [bit vs bool format](https://playground.arduino.cc/Code/BitMath/#bit_vs_bool).

In this case, pin's Bitbool format use the following scheme:




## Interrupt bus:
A single MCP23017 use INTA and INTB ports to notify interrupts triggers. Each of these ports can be configured to different manners to fit your need (A/B mirrored, open-drain or active high/low outputs ...). For this library, the best way to "concatenate" all of these ports was to set an active low open drain bus. This principle is widely used in communication protocols where multiple clients share the same bus.
About Bitibool Format ...

//                                                     CHIP1               CHIP2
uint16_t pinSet[4] [chipInArray] = {   // PINS   [15-14  <-- 2-1-0]  [31-30  <-- 17-16] 
  {0x1111, 0x1111, 0x1111, 0x1111},    // BIN = 0b0001000100010001, 0b0001000100010001, ...
  {0x2222, 0x2222, 0x2222, 0x2222},    //     = 0b0010001000100010, 0b0010001000100010, ...
  {0x4444, 0x4444, 0x4444, 0x4444},    //     = 0b0100010001000100, 0b0100010001000100, ...
  {0x8888, 0x8888, 0x8888, 0x8888}     //     = 0b1000100010001000, 0b1000100010001000, ...
};