# HP 620LX
The HP 620LX was a handheld PC from 1998. It has a 256-colour 640x240 display. The display bezel dimensions are 170mm x 65mm.
  
**This is still a work in progress.**

## Pinout
The Display connects to the motherboard with a single-sided 40-pin 0.5mm pitch FFC. The pinout has been partially deciphered here. This assumes that pin 40 is closest to the edge of the PCB. It appears to be a typical 8-bit RGB interface for the display.
  
**CAUTION: Some pins carry +12V and +22V** - be careful when probing around not to bridge them to other pins.

| Pin | Function |
|:---------:|:------------:|
| 1 |  |
| 2 |  |
| 3 |  |
| 4 |  |
| 5 |  |
| 6 |  |
| 7 |  |
| 8 | **+12V** |
| 9 |  |
| 10 |  |
| 11 |  |
| 12 |  |
| 13 |  |
| 14 | Touch ? |
| 15 | Touch ? |
| 16 |  |
| 17 | Touch ? |
| 18 | Touch ? |
| 19 |  |
| 20 | **+22V** |
| 21 | **+22V** |
| 22 |  |
| 23 |  |
| 24 |  |
| 25 | Data n |
| 26 | Data n |
| 27 | Data n |
| 28 | Data n |
| 29 |  |
| 30 | Data n |
| 31 | Data n |
| 32 | Data n |
| 33 | Data n |
| 34 |  |
| 35 | 3V3 |
| 36 | Dot Clock (~7MHz) |
| 37 |  |
| 38 | HSYNC (19.570KHz) |
| 39 |  |
| 40 | VSYNC (81.543Hz) |