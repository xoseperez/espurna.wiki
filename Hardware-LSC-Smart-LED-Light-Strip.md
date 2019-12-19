# LSC Smart LED Light Strip

|Property|Value|
|---|---|
|Manufacturer|Electro Cirkel Retail BV (?)|
|Product page|https://www.action.com/de-de/p/lsc-smart-connect-intelligenter-multicolor-led-strip-/|
|Wiki page|-|
|Build flag|[`LSC_SMART_LED_LIGHT_STRIP`](https://github.com/xoseperez/espurna/blob/0f02256860e7261a897fae1b36b26ba95b21b119/code/espurna/config/hardware.h#L4214-L4246)|

## Description

* Quoting from **[#2065](https://github.com/xoseperez/espurna/pull/2065)** by **[@sehraf](https://github.com/sehraf)**

This LED strip is sold by ACTION in Germany and comes with a Tuya (TYWE3L) chip. It can be "freed" by using [tuya-convert](OTA-TUYA). It has (yet another) IR remote control that uses another set of codes. Which is added, too. The color codes are copies from SET 1 and 2.
I kind of think that they don't match my remote control but since i'm using my smart home system for controlling, i don't care enough to figure out the correct color codes.

## Flashing

The circuit board supports also a CW channel on PIN 5 (which is not used on by version), nevertheless I've added a comment in case anybody has a similar device with CW.

![](https://user-images.githubusercontent.com/2230104/70893570-a12bcf80-1feb-11ea-9fb0-fc99f5a56c75.png)