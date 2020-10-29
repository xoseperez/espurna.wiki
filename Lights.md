This page describes various light settings supported by ESPurna. 

> **Notice:** When setting channels, be careful not to override any of the GPIO used for flash - this would normally render your board unresponsive and you would need to re-flash it using USB programmer, which is not always convenient.

# Lights

## Channels

ESPurna supports up to 5 individual "channels" by defining `LIGHT_CHANNELS={0..5}`. With 1 or 2 channels, first one is considered Warm White. Second one is Cold White. If 3 or more channels are configured, first 3 will be configured as RGB and the last 2 will be Warm White and Cold White respectively.

Usual configurations are:

| **Number of channels**| **Color configuration** |
|--- | --- |
| **1** | W |
| **2** | WW |
| **3** | RGB |
| **4** | RGBW |
| **5** | RGBWW |

## MQTT

State topic               | Example payload | Notes
------------------------- | --------------- | -------------------------------------
`{root topic}/rgb`        | `#FF0000`       | if "Use CSS style" / `useCSS` setting is enabled
`{root topic}/rgb`        | `255,0,0`       | if "Use CSS style" / `useCSS` setting is disabled
`{root topic}/hsv`        | `300,100,100`   | see note below
`{root topic}/brightness` | `35`            | from 0 to 255
`{root topic}/channel/{number}`  | `128`           | from 0 to 255, see note 1 below

Command topic                 | Example payload | Notes
----------------------------- | --------------- | -------------------------------------
`{root topic}/rgb/set`        | `#FF0000`       | in CSS format (3)
`{root topic}/rgb/set`        | `255,0,0`       | or CSV (comma-separated-values) (4)
`{root topic}/hsv/set`        | `300,100,100`   | see note 2 below
`{root topic}/brightness/set` | `35`            | from 0 to 255
`{root topic}/channel/{number}/set`  | `128`           | for each channel, from 0 to 255
`{root topic}/mired/set`      | `320`           | color temperature in Mired
`{root topic}/kelvin/set`     | `6000`          | color temperature in Kelvin

(1) Channel topic will end with a 0-based index of the channel. In particular, for an RGB bulb, red channel is index 0, green is index 1 and blue is index 2.  
(2) Hue value ranges from 0 to 360. Saturation and Value from 0 to 100.
(3) #RRGGBBAA values are interpreted like RGB + brightness
(4) if more than 3 channel: `ch0,ch1,ch2,ch3,...`. ch0->R, ch1->G, ch2->B, ch3->(white or WW, or ...)

### openHAB

Dimmer should be configured as:

```
Type dimmer : dimmer "Dimmer" [stateTopic = "{root topic}/brightness", commandTopic = "{root topic}/brightness/set", min=0, max=255 ]
```

The min/max will cause the binding to scale the value of 0-100 to match that of the ESPurna's min-max.

(ref. **[#1460](https://github.com/xoseperez/espurna/issues/1460)**, thanks to **[@CrispinP](https://github.com/CrispinP)** for clarification)

## Build-time configuration

| **Option** | **Note** | 
| --- | --- | 
| `LIGHT_MIN_VALUE={0..255}` | |
| `LIGHT_MAX_VALUE={0..255}` | |
| `LIGHT_MIN_BRIGHTNESS={0..255}` | |
| `LIGHT_MAX_BRIGHTNESS={0..255}` | |
| `LIGHT_COLDWHITE_MIRED=153` | Default value should be changed if the light has different limits! |
| `LIGHT_WARMWHITE_MIRED=500` | Default value should be changed if the light has different limits! |
| `LIGHT_USE_WHITE={0,1}` | Use 4th channel independently (`0`) or include it in brightness calculation (`1`) |
| `LIGHT_USE_CCT={0,1}` | Use both white channels. Depends on `USE_WHITE` |
| `LIGHT_USE_GAMMA={0,1}` | Use gamma table instead of using RGB channel values directly |
| `LIGHT_USE_TRANSITIONS={0,1}` | Gradually scale channel value instead of changing it right away |
| `LIGHT_TRANSITION_STEP=10` | (ms) |
| `LIGHT_TRANSITION_TIME=500` | (ms) |
| `LIGHT_STEP=...` | How much to scale channel value with each "step" of the transition |

## Terminal

| Command | description |
| --- | --- |
|**LIGHT**||
|**brightness** &lt;value&gt;|Sets RGB brightness (only for lights)|
|**channel** &lt;id&gt; &lt;value&gt;|Sets value for channel #id (only for lights)|
|**color** &lt;value&gt;|Sets RGB color (only for lights)|
|**kelvin**|Sets the temperature color in Kelvin (only for lights)|
|**mired**|Sets the temperature color in Mired (only for lights)|

## Settings

|Key|Description|Possible values|Default value|
| --- | --- | --- | --- |
|brightness|Brightness value|0 to 255|255|
|ch#|Value for the n-th channel|0 to 255|0|
|useColor|Use first 3 channels for RGB|0 (no) or 1 (yes)|1 (yes)|
|useGamma|Use gamma correction for color channels|0 (no) or 1 (yes)|0 (no)|
|useWhite|Use white channel if all 3 RGB have the same value|0 (no) or 1 (yes)|0 (no)|
|useCSS|Use CSS (#FF0000) or comma separated values (255,0,0) for color reporting|0 (CSV) or 1 (CSS)|1 (CSS)|
|useRGB|Use first three channels as color channels (only if light has at least 3 ch)|0 (no) or 1 (yes)|1 (yes)|
|useTransitions|Use color transitions|0 (no) or 1 (yes)|1 (yes)|

---

## Providers

To change the current provider, set the `LIGHT_PROVIDER` flag.

| | |
|--- | --- |
| **Light provider** | Build flag | 
| [Basic dimmer](#dimmer) | `LIGHT_PROVIDER_DIMMER` (default) | 
| [my92xx](#my92xx) | `LIGHT_PROVIDER_MY92XX` | 

## Dimmer

This will enable support for basic dimmer, where each channel is controlled via PWM on specified GPIO pins. Current channel value (ranging from `0` to `255`) will be scaled to the appropriate PWM frequency (`MIN_PWM` and `MAX_PWM`).

| **Option** | **Note** | 
| --- | --- | 
| `LIGHT_MIN_PWM={0..10000}` | |
| `LIGHT_MAX_PWM={0..10000}` | |
| `LIGHT_LIMIT_PWM=LIGHT_MAX_PWM` | |

|**Key**|Description|Possible values|Default value|
| --- | --- | --- | --- |
|ltDimmerGPIO#|GPIO pin for channel #|0-5,12-15|`LIGHT_CH1_PIN` for channel 0, `LIGHT_CH2_PIN` for channel 1 etc.|
|ltDimmerInv#|Invert values when setting PWM|0 (no) or 1 (yes)|0 (no)|

---

## my92xx

Enable support of MY9291 and MY9231. Options are taken from the [my92xx library](https://github.com/xoseperez/my92xx), please reference it's documentation.

| **Option** | **Note** | 
| --- | --- | 
| `MY92XX_MODEL` | `MY92XX_MODEL_MY9231` or `MY92XX_MODEL_MY9291` |
| `MY92XX_CHIPS=` | |
| `MY92XX_DI_PIN=` | |
| `MY92XX_DCKI_PIN=` | |
| `MY92XX_COMMAND=MY92XX_COMMAND_DEFAULT` | |
| `MY92XX_MAPPING=` | Map hardware channels to software ones |

--- 

