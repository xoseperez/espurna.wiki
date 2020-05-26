The ESPurna firmware outputs debug information to the terminal interface. You only have to connect your USB2UART board to the TX, RX and GND pins in your board and open a terminal at **115200 baud** (8,N,1).
Not all devices have serial debug output enabled. It is controlled by build-time flag `DEBUG_SERIAL_SUPPORT` and, for example, Sonoff Dual and Sonoff RF Bridge have it disabled.

As an alternative you can remotely connect to the device using Telnet. If you activated Telnet on the administration page of the web interface, use `telnet <ip>` (no password needed) / `nc <ip> 23` to connect to it. Similarly, *Debug* panel in the web interface allows you to view device log and enter commands.

We also have a limited support of terminal commands by using MQTT and HTTP API (see build options below).

Terminal does not only shows information about what the device is doing, but it also accepts several commands thanks to the built-in command line library (see code/espurna/terminal.cpp). You can get a list of these commands typing `help` / `commands` and enter. It's recommended to enable echo to see what you are typing. 

**Warning!** There is a known issue that backspace or delete won't work in the terminal.

## Configuration

| Configuration key | Build flag | Description |
| --- | --- | --- |
| | `TERMINAL_SUPPORT` | (default: `1`) |
| | `TERMINAL_SHARED_BUFFER_SIZE` | Maximum size for command line ring-buffer, shared by the WebUI, Telnet and Serial (default: `128`) |
| | `TERMINAL_MQTT_SUPPORT` | Add support for MQTT topic that handles terminal commands. Depends on `MQTT_SUPPORT` (default: `0`) |
| | `TERMINAL_WEB_API_SUPPORT` | Add support for HTTP endpoint that handles terminal commands. Depends on `WEB_SUPPORT` (default: `0`) |
| `termWebApiPath` | `TERMINAL_WEB_API_PATH` | HTTP Path for `TERMINAL_WEB_API_SUPPORT` command line endpoint (default: `/api/cmd`) |
| `ntpTZ` | `NTP_TIMEZONE` | (default: `TZ_Etc_UTC`, definition value from [`TZ.h`](https://github.com/esp8266/Arduino/blob/master/cores/esp8266/TZ.h) that translates to `PSTR("UTC0")`) |
| `ntpStartDelay` | `NTP_START_DELAY` (seconds) | (default: `3` seconds) NTP initial update delay after network connection |
| `ntpUpdateIntvl` | `NTP_UPDATE_INTERVAL` |(default: `1800` seconds, `30` minutes) NTP update interval after an initial sync|
| | `NTP_WAIT_FOR_SYNC` | (default: `1`, enabled)<Br> Normally, ESPurna will wait for NTP to sync over wifi before enabling the scheduler. This is so it ensures that the schedules will never run outside their specified times, even if that means they don't run at all. If, instead, you want them to always run, even if the time is not correct, you can set this build flag to `0`, which will cause ESPurna to act as if the time is correct when it boots up. That way, schedules will run even if NTP has not synced (but obviously at potentially the wrong times). If the network becomes available at some point, NTP will sync and resume running at the correct times. |

## Commands

Available commands as of 1.15.0-dev (the actual list of available commands will depend on the built-in functionalities of your specific image):

| command | description |
| --- | --- |
|**commands**|Lists available commands|
|**crash**|Shows stack dump from last crash|
|**del** &lt;key&gt;|Deletes setting from EEPROM. Built-in|
|**eeprom**|Dumps some useful information about EEPROM|
|**eeprom.commit**|Trigger EEPROM.commit() (in case firmware is configured without auto-save functionality)|
|**eeprom.dump [&lt;ascii&gt;]**|Dumps EEPROM contents to console (pass a 1 to print ASCII characters)|
|**erase.config**|Tries to reset SDK config and restarts the board|
|**factory.reset**|Deletes all settings from EEPROM and resets the device|
|**get** &lt;key&gt;|Shows the value a the given setting|
|**gpio** &lt;id&gt; [&lt;value&gt;]|Gets or sets the GPIO #id state|
|**heap**|Shows free heap|
|**help**|Lists available commands (alias for "commands")|
|**info**|Shows info about the device, the firmware and the WiFi connection|
|**keys**|Lists the setting keys stored in EEPROM.|
|**relay** &lt;id&gt; [&lt;value&gt;]|Gets or sets the relay #id state|
|**reload**|Applies committed changes|
|**reset**|Resets board|
|**reset.safe**|Resets board into safe mode (only WiFi AP, serial and OTA will be enabled)|
|**set** &lt;key&gt; &lt;value&gt;|Changes the value of the given setting|
|**uptime**|Shows the current uptime in seconds|
|**flash.dump [&lt;sector&gt;]**|Dumps flash sector contents to console|

You can read about some of the built-in commands at [Embedis wiki](https://github.com/thingSoC/embedis/wiki/Using-Embedis).

Some modules implement their own terminal commands:

| Command | description |
| --- | --- |
|**OTA**||
|**ota** &lt;url&gt;|Downloads a firmware image from the give URL and updates the board|
|**SENSOR**||
|**magnitudes**|Lists sensor magnitudes available|
|**LIGHT**||
|**brightness** &lt;value&gt;|Sets RGB brightness (only for lights)|
|**channel** &lt;id&gt; &lt;value&gt;|Sets value for channel #id (only for lights)|
|**color** &lt;value&gt;|Sets RGB color (only for lights)|
|**kelvin**|Sets the temperature color in Kelvin (only for lights)|
|**mired**|Sets the temperature color in Mired (only for lights)|
|**WiFi**||
|**wifi.ap**|Disconnect and create an access point|
|**wifi.sta**|Disconnect and try to connect to configured networks|
|**wifi.reset**|Reconnects to the WiFi using current settings|
|**wifi.scan**|Scans for WiFi networks around and shows info|
|**MQTT**||
|**mqtt.reset**|Reconnects to the MQTT broker using current settings|
|**RFBRIDGE**||
|**rfb.write** &lt;id&gt;|Send HEX-encoded message as-is to the device|
|**learn** &lt;id&gt;|Learn RF code for relay ID|
|**forget** &lt;id&gt;|Forget previously learned RF code|
|**NOFUSS**||
|**nofuss**|Forces a check against NoFUSS server|
|**I2C**||
|**i2c.scan**|Lists available i2c devices|
|**i2c.clear**|Recovers i2c bus from failure|
|**HOME ASSISTANT**||
|**ha.clear**|Clear retained message for MQTT Discovery in Home Assistant|
|**ha.config**|Output Home Assistant configuration code|
|**ha.send**|Send message for MQTT Discovery in Home Assistant|
|**PZEM004T**||
|**pz.address** &lt;address&gt;|Set address string (use `pzemAddress` setting to permanently set it)|
|**pz.reset** &lt;index&gt;|Reset energy total for device|
|**pz.value** &lt;index&gt;|Show sensor values|
|**LIGHTFOX**||
|**lightfox.learn**|Start learning RF code|
|**lightfox.clear**|Forget previously learned RF code|

## Settings ##

The **get**, **set** and **del** commands let you query, modify or delete configuration settings. Most of those settings can be changed from the web interface.

Settings are stored in EEPROM. They persist across reboots and they survive firmware or filesystem updates (both wired or OTA) unless you change the flash layout.

This is a list of current settings with description and default values. '#' means a number starting from 0.

|Key|Description|Possible values|Default value|
| --- | --- | --- | --- |
|**ALEXA**||||
|alexaEnabled|Is Alexa integration enabled?|0 (no) or 1 (yes)|1 (yes)|
|**API**||||
|apiEnabled|Should REST API be enabled?|0 (no) or 1 (yes)|0 (no)|
|apiKey|API Key required for all REST API requests|HEX string|(auto-generated when saving from WebUI for the first time)|
|apiRealTime|Should the API should respond with real time values or filtered ones?|0 (no) or 1 (yes)|0 (no)|
|**BUTTONS**||||
|btnDelay|Double click delay in milliseconds|an integer|500|
|**DOMOTICZ**||||
|dczEnabled|Should Domoticz be enabled?|0 (no) or 1 (yes)|1 (yes)|
|dczTopicIn|Topic to send values to Domoticz||domoticz/in|
|dczTopicOut|Topic where Domoticz sends commands to||domoticz/out|
|dczRelayIdx#|IDX in Domoticz for the n-th relay (both to get and set value)|An integer, 0 or empty to disable report|0|
|dczMagnitude#|IDX in Domoticz for the n-th magnitude (type "magnitudes" for a list of available magnitudes)|An integer, 0 or empty to disable report|0|
|**GENERAL**||||
|adminPass|Password to access web interface, connect to the device in AP mode or perform OTA updates|String of at least eight characters (letters, numbers or the underscore) with at least one number, one lowercase and one uppercase letter|fibonacci|
|hostname|Hostname for the device, device would be accessible at http://hostname.lan|A string|ESPURNA_XXXXXX (where XXXXXX are hex encoded bytes of Chip ID)|
|board|Board id (this setting is meant for future identification)|||
|boardName|Board id (this setting is used to identify the board on OTA updates)|||
|cfg|Configuration version (this setting is meant for future identification)|||
|loopDelay|Delay in milliseconds at the end of the main loop (reduces power consumption but also responsiveness)|A number equal or greater than 0|10|
|**HOME ASSISTANT**||||
|haEnabled|Home Assistant MQTT discovery feature enabled|0 (no) or 1 (yes)|1 (yes)|
|haPrefix|Home Assistant MQTT prefix|A string|homeassistant|
|**I2C**||||
|i2cCST|I2C Clock Stretch Time in milliseconds (only for I2C_Brzo library)|A positive number|200|
|i2cFreq|I2C SCL frequency (only for I2C_Brzo library)|A positive number|1000|
|i2cSCL|SCL GPIO|A valid digital GPIO|5|
|i2cSDA|SDA GPIO|A valid digital GPIO|4|
|**INFLUXDB**||||
|idbDatabase|InfluxDB database name|A string||
|idbEnabled|Enable sending data to InfluxDB|0 (no) or 1 (yes)|0 (no)|
|idbHost|InfluxDB database host|A string||
|idbPassword|InfluxDB database password|A string||
|idbPort|InfluxDB database port|An integer|8086|
|idbUsername|InfluxDB database username|A string||
|**LED**||||
|ledMode#|Behavior for the n-th LED (currently only supported for the first LED)|One of the LED modes defined in general.h|1 (LED_MODE_WIFI)|
|**MQTT**||||
|mqttClientID|MQTT client ID|A string|Same as default hostname|
|mqttEnabled|Enable sending MQTT messages|0 (no) or 1(yes)|1 (yes)|
|mqttFP|Fingerprint for SSL server|A 20 hex values separated by ':'||
|mqttGetter|MQTT getter suffix|A string with a leading slash||
|mqttGroup#|Synchronization group for the n-th relay|An MQTT topic||
|mqttGroupColor|Synchronization group for the color|An MQTT topic||
|mqttGroupInv#|Logic for the synchronization group for the n-th relay|0 (same) or 1(inverted)|0 (same)|
|mqttKeep|Keep alive time in seconds|A number greater than 10|30|
|mqttPassword|Password to connect to the MQTT broker|A string||
|mqttPort|Port the MQTT broker is listening to|A number|1883|
|mqttQoS|QoS level for MQTT messages and subscriptions|0 (at most one), 1 (at least one) o 2 (one and only one)|0 (at most one)|
|mqttRetain|Retain flag for messages|0 (don't retain) or 1 (retain)|1 (retain)|
|mqttServer|Address of the MQTT broker|An IP, hostname or empty to disable MQTT connection||
|mqttSetter|MQTT setter suffix|A string with a leading slash|/set|
|mqttTopic|Root topic for all MQTT topics of this device|A string, {hostname} will be replaced by the current hostname|{hostname}|
|mqttUseJson|Whether to group messages in a JSON format|0 (no) or 1(yes)|0 (no)|
|mqttUser|User to connect to the MQTT broker|A string||
|mqttUseSSL|Whether to connect using TLS/SSL|0 (no) or 1(yes)|0 (no)|
|**LIGHT**||||
|brightness|Brightness value|0 to 255|255|
|ch#|Value for the n-th channel|0 to 255|0|
|useColor|Use first 3 channels for RGB|0 (no) or 1 (yes)|1 (yes)|
|useGamma|Use gamma correction for color channels|0 (no) or 1 (yes)|0 (no)|
|useWhite|Use white channel if all 3 RGB have the same value|0 (no) or 1 (yes)|0 (no)|
|useCSS|Use CSS (#FF0000) or comma separated values (255,0,0) for color reporting|0 (CSV) or 1 (CSS)|1 (CSS)|
|useRGB|Use first three channels as color channels (only if light has at least 3 ch)|0 (no) or 1 (yes)|1 (yes)|
|useTransitions|Use color transitions|0 (no) or 1 (yes)|1 (yes)|
|**NOFUSS**||||
|nofussEnabled|Enable checking updates against a NoFUSS server|0 (no) or 1(yes)|0 (yes)|
|nofussInterval|Milliseconds between NoFUSS update checks|Number|3600000|
|nofussServer|NoFUSS service URL|URL, empty to disable NoFUSS||
|**NTP**||||
|ntpDST|Enable daylight saving time|0 (no) or 1 (yes)|1 (yes)|
|ntpOffset|Time offset from UTC in minutes|Number|60|
|ntpRegion|NTP region to use for DST calculation|0 (Europe) or 1 (USA)|0 (Europe)|
|ntpServer#|NTP server to use (up to 3 different servers)|A string||
|ntpTimeout|NTP response timeout in milliseconds|Number|1000 (`NTP_TIMEOUT`)|
|**RELAY**||||
|relayBoot#|Relay boot mode, what state the relay should have upon boot|0 (off), 1 (on), 2 (same as before), 3 (opposite from before)|0 (off)|
|relayPulse#|Relay pulse mode|0 (no pulse), 1 (normally OFF), 2 (normally ON)|0 (no pulse)|
|relayTime#|Relay pulse time in seconds|Number|1|
|relaySync|Relay synchronization mode|0 (no sync), 1 (at most one relay ON), 2 (one and only relay ON), 3 (all the same)|0 (no sync)|
|relayDelayOn#|Relay ON delay time in milliseconds|Number|`0`|
|relayDelayOff#|Relay OFF delay time in milliseconds|Number|`0`|
|**RFBRIDGE**||||
|rfbOFF#|Code to turn OFF the n-th device|A string||
|rfbON#|Code to turn ON the n-th device|A string||
|**SCHEDULER**||||
|schAction#|Action to perform for n-th schedule|0 (turn off), 1 (turn on) or 2 (toggle)|0 (turn off)|
|schHour#|Time (hour) at which the n-th schedule action should take place|0 to 23|0|
|schMinute#|Time (minute) at which the n-th schedule action should take place|0 to 59|0|
|schSwitch#|Switch to perform the action of the n-th schedule|0 to number of relays (0-based)|0|
|schWDs#|Weekdays at which the n-th schedule action should take place. Encoded as string of numbers where Monday is 1|A string|1234567 (Every day)|
|**SENSORS**||||
|energyUnit|Energy unit to use|0 (Joules) or 1 (KWh)|0 (Joules)|
|pwrRatioC|Ratio for current value|(will depend on the actual sensor)|(will depend on the actual sensor)|
|pwrRatioP|Ratio for power value|(will depend on the actual sensor)|(will depend on the actual sensor)|
|pwrRatioV|Ratio for voltage value|(will depend on the actual sensor)|(will depend on the actual sensor)|
|pwrUnits|Power unit to use|0 (Watt) or 1 (Kilowatt)|0 (Watt)|
|pwrVoltage|Nominal RMS mains voltage|125, 220, 230... depends on country|230|
|snsRead|Sensor read interval in seconds|A positive number greater than 2|6|
|snsReport|Sensor report every N reads|A positive number greater than 0|10|
|tmpUnits|Temperature unit to use|0 (Celsius) or 1 (Fahrenheit)|0 (Celsius)|
|tmpCorrection|Temperature correction in C or F degrees|Any number|0|
|**TELNET**||||
|telnetSTA|Enable telnet when connected to a router (STAtion mode)|0 (no) or 1 (yes)|0 (no)|
|telnetAuth|Ask for admin password|0 (no) or 1 (yes)|1 (yes)|
|**THINGSPEAK**||||
|tspkEnabled|Enable reporting values to Thingspeak platform|0 (no) or 1 (yes)|0 (no)|
|tspkKey|API Key for the channel to send data to|A string provided by Thingspeak||
|tspkMagnitude#|Field number for n-th magnitude|The field number to report to (1 to 8) or 0 to disable reporting|0|
|tspkRelay#|Field number for n-th relay|The field number to report to (1 to 8) or 0 to disable reporting|0|
|**WEB**||||
|webPort|Port to listen to HTTP requests|An integer|80|
|wsAuth|Use WebSocket authentication|0 (no) or 1 (yes)|1 (yes)|
|**WIFI**||||
|dns#|DNS for the n-th WiFi network when using static IP|IP||
|gw#|Gateway for the n-th WiFi network when using static IP|IP||
|ip#|Static IP for the n-th WiFi network|IP||
|mask#|Netmask for the n-th WiFi network when using static IP|||
|pass#|Password of the n-th WiFi network|String||
|ssid#|SSID or name of the n-th WiFi network|String||
|wifiScan|Perform a scan to find best WiFi network|0 (no) or 1 (yes)|1 (yes)|
|wifiSleep|Set WiFi sleep mode ([see Core source](https://github.com/esp8266/Arduino/blob/eea9999dc5eaf464a432f77d5b65269f9baf198d/libraries/ESP8266WiFi/src/ESP8266WiFiType.h#L45))| 0 (WIFI_NONE_SLEEP), 1 (WIFI_LIGHT_SLEEP) or 2 (WIFI_MODEM_SLEEP)|0 (No sleep)|
|**PZEM004T**|| ||
|pzemAddr|PZEM IP address(es)| String |`PZEM004T_ADDRESS` (also see [wiki](https://github.com/xoseperez/espurna/wiki/Sensor-PZEM004T#configuration))|
|pzemSoft|Use SoftwareSerial| 0 (no) or 1 (yes) |0 (no)|
|pzemRX|RX GPIO for SoftwareSerial| Number |`PZEM004T_RX_PIN`|
|pzemTX|TX GPIO for SoftwareSerial| Number |`PZEM004T_TX_PIN`|

## Usage ##

You can configure your WiFi connection without web interface through the terminal. For instance:

```
set ssid0 myhome
set pass0 mypass
wifi.reset
```
