## Table of contents
* [Introduction](#introduction)
* [PWM strips](#pwm-strips---single-data-pin)
  * [Wiring](#wiring)
* [SPI strips](#spi-strips---2-data-pins)
  * [Wiring](#wiring-1)

## Introduction
This guide covers the wiring of [PWM (3-pin like WS2812)](#pwm-strips---single-data-pin) and [SPI (4-pin like WS2801)](#spi-strips---2-data-pins) LED strips to an Raspberry Pi or similar single board computer.  
The guide is demonstrated using an Raspberry Pi 3B+, WS2812B strip and Apa102 strip. But any other Raspberry Pi or single board computer and any other addressable RGB LED strip can be used.

## PWM strips - single data pin
LED strips that are controlled by PWM usually have only one data pin. But there are also viriants with a backup data line, like the WS2813 and WS2815 ([comparison](https://www.seeedstudio.com/blog/2019/02/14/ws2812b-vs-ws2813-addressable-rgb-led-strips-how-are-they-different/)).  
It is also important to note the supply voltage of the LEDs. There are quite a few LED strips that work with 5V, but also some that work with 12V ([WS2815](http://www.witop-tech.com/wp-content/uploads/2017/06/WS2815-12v-addressable-led-chip-specification-.pdf)). So be sure to check the voltage the strip needs.

### Wiring
> A GPIO pinout diagram can be found [here](https://docs.microsoft.com/de-de/windows/iot-core/media/pinmappingsrpi/rp2_pinout.png) or on [raspberrypi.org](https://www.raspberrypi.org/documentation/usage/gpio/)

The data pin connects to pin 12 (GPIO 18) on the Raspberry Pi. The +5V (or +12V) pin connects to the (+) of your power supply and the Grnd connects to the (-) of your power supply. Additionally, the Grnd should also be connected to a ground pin on the Raspberry Pi.  

[[/images/raspberry-ws2812_wiring-overview.jpg|Raspberry Pi hookup WS2812|width=400px]]

| Raspberry Pi     | strip   | power supply |
| ---------------- | ------- | ------------ |
| GND (Pin 6)      | Grnd    | (-)          |
| Pin 12 (GPIO 18) | Data    |              |
|                  | +5V/12V | (+)          |


## SPI strips - 2 data pins
LED strips which are controlled by SPI have a data and clock pin. The separate clock pin allows a higher data frequency and therefore smoother animations - even with over 300 LEDs. As mentioned above you also have to pay attention to the correct operating voltage (5V or 12V).

### Wiring
> A GPIO pinout diagram can be found [here](https://docs.microsoft.com/de-de/windows/iot-core/media/pinmappingsrpi/rp2_pinout.png) or on [raspberrypi.org](https://www.raspberrypi.org/documentation/usage/gpio/)

The data pin (Si / DI) connects to pin 19 (GPIO 10) on the Raspberry Pi, and the clock pin (CK / CLK) to pin 23 (GPIO 11). The +5V (or +12V) pin connects to the (+) of your power supply and the Grnd connects to the (-) of your power supply. Additionally, the Grnd should also be connected to a ground pin on the Raspberry Pi.


[[/images/raspberry-apa102_wiring-overview.jpg|Arduino hookup Apa102|width=400px]]

| Raspberry Pi     | strip          | power supply |
| ---------------- | -------------- | ------------ |
| GND (Pin 6)      | Grnd           | (-)          |
| Pin 19 (GPIO 10) | Data (SI/DI)   |              |
| Pin 23 (GPIO 11) | Clock (CK/CLK) |              |
|                  | +5V/12V        | (+)          |

#### &#x27A5; Next guide: [Power Supply](https://github.com/Drumber/RemoteLight/wiki/Power-Supply)