# RFBRIDGE

RFBRIDGE module ([rfbridge.cpp](https://github.com/xoseperez/espurna/blob/dev/code/espurna/rfbridge.cpp)), originally created for the [Itead Sonoff RF Bridge](Hardware-Itead-Sonoff-RF-Bridge). 

Since version **1.14.0**, [combined with RF module and now allows to use standalone ESP8266 board with an external RF receiver / transmitter](https://github.com/xoseperez/espurna/pull/1693)

Since version **1.15.0**, [underlying RF transmitter / receiver library was changed](https://github.com/xoseperez/espurna/pull/2335) to the version used by [OpenMQTTGateway](https://github.com/1technophile/OpenMQTTGateway) in `GATEWAY_RF` configuration.

## MQTT

`rfin` and `rfout` topics are used to receive and send messages.
`rfraw` topic allows to send raw binary messages to the EFM8 chip <a href="#user-content-note2"><sup>(2)</sup></a>

State topic         | Example payload      | Notes
--------------------| -------------------- | -----------------
`{root topic}/rfin` | `26C0013603CA511451` | received code

Command topic                | Example payload        | Notes
---------------------------- | ---------------------- | -----------------
`{root topic}/rflearn/set`   | `0,1`                  | see <a href="#user-content-note1">note 1</a> below
`{root topic}/rfout/set`     | `26C0013603CA511451`   | send code
`{root topic}/rfout/set`     | `26C0013603CA511451,3` | send code N times
`{root topic}/rfraw/set`     |                        | see <a href="#user-content-note2">note 2</a> below

## Terminal

| Command | description |
| --- | --- |
|**rfb.learn** &lt;id&gt;|Learn RF code for relay ID|
|**rfb.forget** &lt;id&gt;|Forget previously learned RF code|
|**rfb.write** &lt;id&gt;|Write HEX data as-is to the Serial|

## Settings

| Configuration key | Build flag | Description |
| --- | --- | --- |
| | `RFB_PROVIDER` | (default: `RFB_PROVIDER_RCSWITCH`) | `RFB_PROVIDER_RCSWITCH` (external receiver / transmitter) or `RFB_PROVIDER_EFM8BB1` (Sonoff) |
| | `RFB_DEBOUNCE` | (default: `500` ms) |
| | `RFB_LEARN_TIMEOUT` | (default: `15000` ms) |
| `rfbRepeat` | `RFB_SEND_REPEATS` | (default: `1` times) Repeat the code as soon as possible, depends on `RFB_SEND_DELAY`<Br>Note: When using `RFB_PROVIDER_RCSWITCH`, try changing `RFB_TRANSMIT_REPEATS` instead |
| `rfbTransmit` | `RFB_TRANSMIT_REPEATS` | (default: `5` times)<Br>**Only** when using `RFB_PROVIDER_RCSWITCH`, configures how much times code is (immediately) repeated when sending (independent of the `RFB_SEND_REPEATS` queue) |
| | `RFB_SEND_DELAY` | (default: `500` ms)<Br>Interval between sending messages |
| | `RFB_RECEIVE_DELAY` | (default: `500` ms)<Br>Interval between receiving messages |
| `rfbOFF#` | | Code to turn OFF the n-th relay |
| `rfbON#` | | Code to turn ON the n-th relay |
| `rfbRX` | `RFB_RX_PIN` | (Only when `RFB_PROVIDER=RFB_PROVIDER_RCSWITCH`, default: `GPIO_NONE`)<Br> RX GPIO |
| `rfbTX` | `RFB_TX_PIN` | (Only when `RFB_PROVIDER=RFB_PROVIDER_RCSWITCH`, default: `GPIO_NONE`)<Br> TX GPIO |

## RF / RFBRIDGE-DIRECT

The RF codes produced by the firmware for the "direct" modified board are different from the ones produced by the "vanilla" bridge for same remote. This was a design choice, due to the different kind of information passed by the EFM8BB1 hardware and the [software library](https://github.com/1technophile/rc-switch).

For example, running `mosquitto_sub -v -t "+/rfin"`:
```
rfbridge-vanilla/rfin 2F260186046ACE9778
rfbridge-direct/rfin C001018418CE9778
```

Thanks to [**@pelson**](https://github.com/pelson), here is an example of how to port basic Arduino sketch code that uses RCSwitch to send messages using MQTT <a href="#user-content-note3"><sup>3</sup></a>:

```
mySwitch.setProtocol(4);
mySwitch.send(2175276, 24);
```

Equivalent message for the `rfout` would be:
```
mosquitto_pub -t "rfbridge-direct/rfout/set" -m "C00400001821312C"
```

- `C0`: The initial byte (always the same)
- `04`: Protocol 4.
- `0000`: 2 timing bytes (16 bit int?) - I wanted the timing to be defined by the protocol, not overridden.
- `18`: Bit length (24 in decimal)
- `21312C`: The code to send (2175276 in decimal), exactly 3 bytes.

Notice that we omit the leading zeroes. This might not always be the case and depends on the value of 'Bit length'. For example, in case of `Bit lenght` equal to `19`, we would need 4 bytes. Similarly, for `11` we would need only 2.

## Home Assistant

To configure RFBridge as a `sensor.espurna_123456_rfin` sensor entity:

```yaml
- platform: mqtt
  name: "ESPURNA 123456 RFIN"
  state_topic: "ESPURNA-123456/rfin"
  availability_topic: "ESPURNA-123456/status"
  payload_available: "1"
  payload_not_available: "0"
  force_update: true
  expire_after: 1
```

Most of the time we are only interested in the last 3 bytes. It is possible to modify the incoming data right in the sensor configuration by using the `value_template` attribute <a href="#user-content-note4"><sup>4</sup></a> <a href="#user-content-note5"><sup>5</sup></a>

```yaml
  value_template: >
       {% if not value %}
           "No data"
       {% endif %}
       {{ value[-6:] }}
```

Or, with `mqttUseJson => "1"`:
```yaml
  state_topic: "ESPURNA-123456/data"
  value_template: {{ value_json["rfin"] }}
```

## Notes
<sup name="note1">(1)</sup> Triggers a learn action. The index after the "learn" magnitude indicates the relay the code will be linked to. The payload of the message is the relay ID (before the comma) and the action (`0` for off, `1` for on).  

<sup name="note2">(2)</sup> Raw codes requires a special firmware in the EFM8BB1. See [Portisch/RF-Bridge-EFM8BB1](https://github.com/Portisch/RF-Bridge-EFM8BB1/) and issue #386 for more information. Full list of commands: https://github.com/Portisch/RF-Bridge-EFM8BB1/wiki/Commands

<sup name="note3">(3)</sup> https://gitter.im/tinkerman-cat/espurna?at=5d39a15be16c666d8967d6c9

<sup name="note4">(4)</sup> https://www.home-assistant.io/docs/configuration/templating/

<sup name="note5">(5)</sup> https://jinja.palletsprojects.com/en/master/templates/
