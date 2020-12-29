# Tonbux PowerStrip02

![Tonbux PowerStrip 02](images/devices/tonbux-powerstrip02.jpg)

|Property|Value|
|---|---|
|Manufacturer|Tonbux|
|Product page|[Amazon Link](https://www.amazon.com/gp/product/B0779R4879/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1)|
|Wiki page||
|Build flag|`TONBUX_POWERSTRIP02`|

## Introduction

Size: 7.8”x 3.9” x 1.1”<br>
Power Cord Length: 5ft<br>
Outlet Voltage: AC110-240V 10A<br>
Rated Power: 1250W<br>
USB Max Output: 2.1A<br>
Material: ABS Flame-Retardant Polycarbonate<br>
<br>
4 AC Outlets + 4 USB Charging Ports<br>
(4 Outlets can be controlled individual, 4 USB ports are controlled as one)<br>
<br>
It seems it has support for HLW8012, but it's unpopulated.

## Flashing

![Tonbux PowerStrip02 board](images/flashing/tonbux-powerstrip02-flash.jpg)

### Notes
Flashing the board by hand cannot be performed easily with a RPi (50mA) or Bus Pirate's (150mA) onboard power supply. If you have a spare AdaFruit Huzzah or similar laying around, the AP2112 outputs a constant 600mA, which allows sufficient power to enable flashing of the chip. This will then require you to connect the GND of your programmer to the common GND provided by your power supply. Also connect the CS / GPIO0 to the GND to enable programming.

## Issues

*TODO*