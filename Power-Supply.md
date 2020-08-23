## Table of contents
* [Introduction](#introduction)
* [How many watts?](#how-many-watts)

## Introduction
The power supply is probably one of the most important elements in an LED setup - no power, no light. Therefore you should carefully plan which power supply you need.  
This guide will only give you a short overview about how to find the right power supply for your LED strip. There is much more to consider and if you want to know more details, I can recommend [this guide on the Adafruit page](https://learn.adafruit.com/adafruit-neopixel-uberguide/powering-neopixels).

## How many watts?
The size of the power supply unit depends on the number of LEDs. A single LED consumes a maximum of 60mA at full brightness white. This results in the following formula:  

__0.06 (A) * number of LEDs = maximum current (A)__  

To get the Watt number, the **maximum current (A)** must be multiplied by the **voltage (V)**.  

For 5V LED strips: __5 (V) * maximum current (A) = required Watt (W)__  
For 12V LED strips: __12 (V) * maximum current (A) = required Watt (W)__

However, these values only apply if all LEDs are showing white at full brightness. If you only want to play animations where not all LEDs are on all the time or different colors are displayed, you can use a slightly smaller power supply.