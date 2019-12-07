# Arilux AL-LC06

![Arilux AL-LC06](images/devices/arilux-al-lc06.jpg)

|Property|Value|
|---|---|
|Manufacturer|Arilux|
|Product page||
|Wiki page||
|Build flag|`ARILUX_AL_LC06`|

## Introduction

Working Voltage: DC12-24V<br>
Output Channel: 5 Channel RGB color, WW(Warm white), CW(Cool white)<br>
Output Current: RGB/WW/CW,4Ax5<br>
Max. Power: 4AX5X24V=480W<br>
Connection: Common anode<br>
Dimension: L105.5 x W45 x H23(mm)<br>
Working Temperature: -10 .. 55℃

## Flashing

connect FTDI ----> device:

*GND ----> GND
*GND ----> I0 (GPIO0)
*RX ------> TX
*TX ------> RX
*3v ----> 3v

*connect FTDI to USB
*Flash BIN with NodeMCU PYflasher
*Disconnect FTDI from USB – keep only 3V/ground, reconnect FTDI
*connect Wifi to new "Tasmota" AP
*192.168.4.1

GPIO05 ... CW, 
GPIO15 ... WW, 
GPIO13 ... B, 
GPIO12 ... G, 
GPIO14 ... R, 
GPIO02 ... onboard green status LED


## Issues

*TODO*