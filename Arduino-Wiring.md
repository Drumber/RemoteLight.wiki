## Introduction
This guide covers the wiring of PWM (3-pin like WS2812) and SPI (4-pin like WS2801) LED strips to an Arduino based board.  
The guide is demonstrated using an Arduino UNO, WS2812B strip and Apa102 strip. But any other Arduino board (Arduino Mega, Micro etc.) and any other addressable RGB LED strip can be used.

## PWM strips - single data pin
LED strips that are controlled by PWM usually have only one data pin. But there are also viriants with a backup data line, like the WS2813 and WS2815 ([comparison](https://www.seeedstudio.com/blog/2019/02/14/ws2812b-vs-ws2813-addressable-rgb-led-strips-how-are-they-different/)).  
It is also important to note the supply voltage of the LEDs. There are quite a few LED strips that work with 5V, but also some that work with 12V ([WS2815](http://www.witop-tech.com/wp-content/uploads/2017/06/WS2815-12v-addressable-led-chip-specification-.pdf)). So be sure to check the voltage the strip needs.
