# TUYA in-line dimmer

![TUYA Dimmer](https://user-images.githubusercontent.com/3661426/58552124-8ccbe500-8209-11e9-9b8d-5025fac7731b.jpg)


|Property|Value|
|---|---|
|Manufacturer|TUYA|
|Product page||
|Additional info|https://tasmota.github.io/docs/TuyaMCU-Devices/#dm_wf_mdv4-leading-edge-dimmer|
|Build flag|`TUYA_GENERIC_DIMMER`|

## Introduction

110-240VAC in-line leading edge dimmer with maximum load of 300W. Board is marked up as: DM_WF_MDV4 Leading edge dimmer. Original testing is detailed in post [#1729](https://github.com/xoseperez/espurna/issues/1729#). The WiFi control side is done using a TYWE3S but the dimmer control is via a STM8S003F3 MCU under the board rather than PWM from a GPIO.
### Top of the board
![Top of the board](https://user-images.githubusercontent.com/3661426/58552135-948b8980-8209-11e9-9908-a208b2abb4aa.jpg)
### Bottom of the board
![Bottom of the board](https://user-images.githubusercontent.com/3661426/58552139-981f1080-8209-11e9-833c-82211855bc30.jpg)

|GPIO|Usage|
|---|---|
|0||
|1||
|2||
|3||
|12||
|13||
|14|Green LED|

## Flashing
To flash, the fourth pin 'Flash' needs to be held at GND before power applied and kept at GND during flashing. I think it disables Tx/Rx communication to the MCU. You then need to boot with the GPIO 0 pin held to GND, then released a few seconds after boot. The Tx/Rx wires need to be connected directly to the TYWE3S pins.
### Data Pins
![Data pins](https://user-images.githubusercontent.com/3661426/69183265-9d02b400-0b0a-11ea-8d4a-f00c26a046bb.jpg)

## Issues

