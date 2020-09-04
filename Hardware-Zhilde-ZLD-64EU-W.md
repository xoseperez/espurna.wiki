![Zhilde ZLD-64EU-W](images/devices/zhilde-zld-64eu-w.png)

|Property|Value|
|---|---|
|Build flag|`ZHILDE_ZLD_64EU_W`|
|Build env|`zhilde-zld-64eu-w`|

## Introduction

* Operating Voltage: AC 100~240V 50/60Hz
* Rated Current: 10A (2400W)
* USB Output 5V/6A (2.4A max per port)

## Flashing

The hardware is based on [Tuya's](https://docs.tuya.com/en/) [TYW-E2S](https://developer.tuya.com/en/docs/iot/device-development/module/wifi-module/wifie2smodule) ESP8285 WI-FI module<br>

Unfortunately the TYM-E2S does not expose GPIO0 on the edge connector. This pin is required to be strapped to ground to put the ESP8266/85 in bootstrap mode. 

![GPIO0](images/flashing/tywe2s-pins.jpg)

There is a test pad on the back of the device which needs to be temporary shorted to ground during programming. The other required pins are all available on the edge connector on the side with VCC and GND.

Note that once the espurna firmware is onboard, updates and changes can be done with the OTA feature of the firmware without physically accessing the device again.

## Usage

The switches are mapped as follows:
* Switch 1 - 3 left sockets
* Switch 2 - 3 right sockets
* Switch 3 - all 4 USB sockets

The button does nothing.
