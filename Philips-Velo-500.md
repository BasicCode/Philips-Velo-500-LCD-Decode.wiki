## Display
The display is 640 x 240 pixels monochrome using PWM / temporal dithering to display 16 grayscales. Data is transmitted across a 4-bit data bus with each bit corresponding to adjacent pixels (that is bit 0 = pixel 0, bit 1 = pixel 1 ... bit 0 = pixel 4, bit 1 = pixel 5, ...). Frames are then modified over what appears to be a 4-frame cycle to adjust the pixel intensity. Otherwise the display uses familiar HSYNC, VSYNC, and Dot Clock signals.
  
The bezel dimensions are 150mm x 60mm.

## Pinout
The display module contains a 640 x 240 LCD, touch panel, and RJ11 modem jack. The whole module connects to the main board with a 40-pin 0.5mm pitch, single sided FPC. The table below is arranged as the pins are on the board (both sides of the connector), even though the connector itself is only single sided. I'm not sure about this bit order, I've tried to note it down twice and got different results. More trial and error required.


| Pin | Function | Function | Pin |
|:---------:|:------------:|:---------:|:------------:|
| 1 | GND | LCD Data 0 | 2 |
| 3 | LCD Data 3 | GND | 4 |
| 5 | LCD Data 2 | LCD Data 1 | 6 |
| 7 | 3V3 | 3V3 | 8 |
| 9 | LCD Pixel Clock (~4.6MHz) |  | 10 |
| 11 | LCD HSYNC (~17KHz) | LCD VSYNC (70Hz) | 12 |
| 13 |  |  | 14 |
| 15 |  |  | 16 |
| 17 |  |  | 18 |
| 19 |  | Touch Interrupt | 20 |
| 21 | GND | 17KHz Pulses | 22 |
| 23 |  |  | 24 |
| 25 | SIBDIN (UCB1200) |  | 26 |
| 27 | SIBCLK (9.15MHz) |  | 28 |
| 29 | SIBDOUT (UCB1200) | SIBSYNC(UCB1200) | 30 |
| 31 | 3V3 | 3V3 | 32 |
| 33 |  |  | 34 |

## Touch Panel
Work in Progress
  
The touch panel is a 4-wire resistive touch panel which is sampled and decoded on a chip inside the display module. The UCB1200 is an integrated Modem, Audio Codec, and touch decoder IC by Philips which handles the touch panel, audio coded (microphone and speaker), and modem. It communicates using Serial Interface Bus (SIB) with the rest of the system over the 40-pin FFC to the motherboard (See SIBx pins above). Some more information on the SIB protocol can be found in the UCB1200 datasheet.