# OBI / Euromate Wifi Plug v2

![OBI / Euromate Wifi Plug v2](images/devices/schuko-wifi-plug-v2.jpg)

|Property|Value|
|---|---|
|Manufacturer|OBI / Euromate|
|Product page|[Wifi Stecker Schuko Weiß @ obi.de](https://www.obi.de/hausfunksteuerung/wifi-stecker-schuko-weiss/p/4077806)|
|Wiki page||
|Build flag|`EUROMATE_WIFI_STECKER_SCHUKO_V2`|

## Introduction

This is the second version of power plugs from obi.de (cf. [v1](Hardware-Schuko-Wifi-Plug)) containing a ESP-WROOM-02. To open the device you need a Y-screw driver bit (~ size 1, screw head is 5 mm in diameter).

![Y-screw](https://user-images.githubusercontent.com/3410079/66275186-77855800-e886-11e9-8a8e-a9df91767225.jpg)

## Flashing

You need to solder some wires to the following pins:

![Used Pins](https://user-images.githubusercontent.com/3410079/66275235-e19dfd00-e886-11e9-801d-7dc5d98eff51.jpg)

Like this (soldering GPIO0 is optional but recommended):

![Cables attached](https://user-images.githubusercontent.com/3410079/66275255-0befba80-e887-11e9-9b92-5cd0c5c76e03.jpg)

Now connect your USB-to-UART converter (RX to TX, TX to RX, GND to GND, 3V3 to 3V3 (mind issues below)). For flashing you can use the prebuild image `espurna-x.x.x-euromate-wifi-stecker-shuko-v2.bin`. After issuing a `esptool.py` command you will need to connect GPIO0 to GND, press button S2 and release GPIO0 again. After flashing you will have to press S2 again to restart the device.

## Issues

The power from my USB-to-UART converter was not enough for the device to boot up. So I applied external 3.3 V (in this case connect only RX, TX and GND to you USB-to-UART converter (no 3V3!)).