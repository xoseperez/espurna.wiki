## **Installing the Arduino IDE** ##

You can install the Arduino IDE by downloading it from [arduino.cc](https://www.arduino.cc/en/Main/Software). Do not download the installer but the compressed file targeted to your OS. This way you will be able to decompress it on your system or on an USB pendrive for instance and carry it with you anywhere. They call it **portable** Arduino IDE.

All you have to do is decompress it (unzip it or unbzip it) where you want, open the folder and create a "portable" subfolder there. Now you can open the Arduino IDE by clicking on the executable.

## **Setting up the IDE** ##

### Install the Arduino Core for ESP8266 ###

First step is to install support for ESP8266 based boards on the Arduino IDE through the Board Manager. These instruction are copied and adapted from the Arduino Core for ESP8266 documentation here: [https://github.com/esp8266/Arduino/](https://github.com/esp8266/Arduino/).

* Start Arduino and open Preferences window.
* Enter `https://arduino.esp8266.com/stable/package_esp8266com_index.json` into *Additional Board Manager URLs* field. You can add multiple URLs, separating them with commas. 
* Open Boards Manager from Tools > Board menu and find *esp8266* platform (and don't forget to select your ESP8266 board from Tools > Board menu after installation).
* Select the version you need from a drop-down box.
* Click *install* button.

## **Add a new flash layout** ##

**This step is not required but strongly recommended.**

Since version 1.13.6, ESPurna includes custom board configurations to help with IDE builds:
- https://github.com/xoseperez/espurna/tree/dev/dist/arduino_ide/
- https://github.com/xoseperez/espurna/tree/dev/dist/ld/

Depending on the Core version that you want to use, choose either `latest` or `2.3.0` directories.

## **Installing dependencies** ##

The ESPurna project relies on several 3rd party and custom libraries. These libraries have to be loaded in you arduino environment before attempting to build the project. Some of these libraries are available through the library manager in Arduino IDE, others you will have to install them manually.

![Arduino IDE - Library options](images/arduino/arduino-libraries.jpg)

### Installing libraries from the Library Manager ###

Click on the "Manage Libraries" menu under "Sketch > Include Library". You will be presented a form with a search box on top. The first thing it will do is to connect to the Arduino servers to download the latest list of available libraries. Then you will have to search and install them. Please note that some libraries are optional and depend on the functionalities you want to include.

This is the list, in **bold** the text you have to search for:

|Library|Repository|Notes|
|-|-|-|
|**ArduinoJson** by Benoit Blanchon|[GIT](https://github.com/bblanchon/ArduinoJson)|ESPurna is not yet compatible with ArduinoJson 6.X.X, use 5.13.5 instead|
|**Brzo I2C** by Pascal Kurtansky|[GIT](https://github.com/pasko-zh/brzo_i2c)|Required when I2C_USE_BRZO is 1|
|**Embedis** by David Turnball and Tom Moxon|[GIT](https://github.com/thingSoC/embedis)||
|**IRRemoteESP8266** by Sebastien Warin et al.|[GIT](https://github.com/markszabo/IRremoteESP8266)|Required when IR_SUPPORT is 1|
|**OneWire** by Paul Stoffregen (et al.)|[GIT](https://github.com/PaulStoffregen/OneWire)|Required when DALLAS_SUPPORT is 1|
|**PubSubClient** by Nick O'Leary|[GIT](https://github.com/knolleary/pubsubclient)|Required when MQTT_LIBRARY is MQTT_LIBRARY_PUBSUBCLIENT <sub>see a note below</sub>|
|**Arduino-MQTT** by Joël Gähwiler|[GIT](https://github.com/256dpi/arduino-mqtt)|Required when MQTT_LIBRARY is MQTT_LIBRARY_ARDUINOMQTT <sub>see a note below</sub>|

> **Note**: The PubSubClient library requires a little modification in order to work with long MQTT message payloads (like when using Domoticz integration). You will need to edit the '**PubSubClient.h**' file (for me that file is under the '**C:\Users\xose\Documents\Arduino\libraries\arduino_281549\src\PubSubClient.h**' folder), line 26 and change the MQTT_MAX_PACKET_SIZE to at least 512. If you intend to use JSON payload, increase value to 1024. For example:

```
// MQTT_MAX_PACKET_SIZE : Maximum packet size
#ifndef MQTT_MAX_PACKET_SIZE
#define MQTT_MAX_PACKET_SIZE 512
#endif
```
> **Note**: The Arduino-MQTT library also uses `#define MQTT_MAX_PACKET_SIZE ...`, but you can specify it in "arduino.h" instead of modifying library source code.

![Arduino IDE - Library options](images/arduino/arduino-library-manager.jpg)

### Installing libraries manually ###

You will have to install manually the libraries that are not available from the Library Manager. The Arduino IDE lets you install a library from a ZIP file, so we will download all the required libraries from their repositories in a ZIP file and install them. You can look for them manually but I have gathered the URLs to those ZIP files here for convenience:

|Library|Repository|ZIP|Notes|
|-|-|-|-|
|**AsyncMqttClient** by Marvin Roger|[GIT](https://github.com/marvinroger/async-mqtt-client)|[ZIP](https://github.com/marvinroger/async-mqtt-client/archive/master.zip)|Required if MQTT_LIBRARY is MQTT_LIBRARY_ASYNCMQTTCLIENT (default value)|
|**DebounceEvent** by Xose Pérez|[GIT](https://github.com/xoseperez/debounceevent)|[ZIP](https://github.com/xoseperez/debounceevent/archive/master.zip)||
|**EEPROM_Rotate** by Xose Pérez|[GIT](https://github.com/xoseperez/eeprom_rotate)|[ZIP](https://github.com/xoseperez/eeprom_rotate/archive/master.zip)||
|**ESPSoftwareSerial**|[GIT](https://github.com/plerup/espsoftwareserial)|[ZIP](https://github.com/plerup/espsoftwareserial/archive/master.zip)|Required if either MHZ19_SUPPORT, PMSX003_SUPPORT or V9261F_SUPPORT are set to 1|
|**ESPAsyncTCP** by Hristo Gochkov|[GIT](https://github.com/me-no-dev/ESPAsyncTCP)|[ZIP](https://github.com/me-no-dev/ESPAsyncTCP/archive/master.zip)|See note 1 below|
|**ESPAsyncWebServer** by Hristo Gochkov|[GIT](https://github.com/me-no-dev/ESPAsyncWebServer)|[ZIP](https://github.com/me-no-dev/ESPAsyncWebServer/archive/master.zip)|See note 2 below|
|**FauxmoESP** by Xose Pérez|[GIT](https://bitbucket.org/xoseperez/fauxmoesp)|[ZIP](https://bitbucket.org/xoseperez/fauxmoesp/get/master.zip)|Required if ALEXA_SUPPORT is 1 (default value)|
|**HLW8012** by Xose Pérez|[GIT](https://github.com/xoseperez/hlw8012)|[ZIP](https://github.com/xoseperez/hlw8012/archive/master.zip)|Required if HLW8012_SUPPORRT is 1|
|**JustWifi** by Xose Pérez|[GIT](https://github.com/xoseperez/justwifi)|[ZIP](https://github.com/xoseperez/justwifi/archive/master.zip)||
|**mDNSResolver** by Myles Eftos|[GIT](https://github.com/madpilot/mDNSResolver)|[ZIP](https://github.com/madpilot/mDNSResolver/archive/master.zip)|Required if MDNS_CLIENT_SUPPORT is 1|
|**my92xx** by Xose Pérez|[GIT](https://github.com/xoseperez/my92xx)|[ZIP](https://github.com/xoseperez/my92xx/archive/master.zip)|Required if LIGHT_PROVIDER_MY92XX|
|**NoFUSS** by Xose Pérez|[GIT](https://bitbucket.org/xoseperez/nofuss)|[ZIP](https://bitbucket.org/xoseperez/nofuss/get/master.zip)|Required if NOFUSS_SUPPORT is 1|
|**NtpCLientLib** by Germán Martín (fork)|[GIT](https://github.com/xoseperez/NtpClient/tree/develop)|[ZIP](https://github.com/xoseperez/NtpClient/archive/develop.zip)|Development branch is required|
|**RemoteSwitch** by Randy Simons (fork)|[GIT](https://github.com/xoseperez/RemoteSwitch-arduino-library)|[ZIP](https://github.com/xoseperez/RemoteSwitch-arduino-library/archive/master.zip)|Required if RF_SUPPORT is 1|
|**Time** by Michael Maregolis and Paul Stoffregen (fork)|[GIT](https://github.com/xoseperez/Time)|[ZIP](https://github.com/xoseperez/Time/archive/master.zip)||
|**PZEM004T** by @olehs|[GIT](https://github.com/olehs/PZEM004T)|[ZIP](https://github.com/olehs/PZEM004T/archive/master.zip)|Required if PZEM004T_SUPPORT is 1|

(1) If you are using Arduino core 2.3.0 stable, please install and use this version, [ESPAsyncTCP #9b0cc37](https://github.com/me-no-dev/ESPAsyncTCP/tree/9b0cc37cd7bdf4b7d17a363141d2e988aa46652c).

(2) Please note that versions newer than https://github.com/me-no-dev/ESPAsyncWebServer/commit/313f3372c61f6f4bff9c157f02a07ba912d3d4d9 have been reported as having websocket authentication issues with Safari and iOS. It is recommended to use that commit version for the moment.

Download the ZIP files from the links in the table above only for those libraries you actually need. If you are unsure start with the mandatory ones. Then use the menu under "Sketch > Include Library > Add .ZIP Library..." and load them one by one.

![Arduino IDE - Library options](images/arduino/arduino-libraries-zip.jpg)

Depending on your level of GIT confidence you can check out the repositories for all of them into your library folder instead of installing them as ZIP files.

**Note: when updating the project to a newer version, come back here and update the libraries before reporting an issue in the issue tracker.**

## Open ESPurna in the IDE ##

Assuming you have already checked out the project from github using git, you just have to open the '**code/espurna/espurna.ino**' file. The rest of the files will open as tabs in the IDE. Unfortunately the IDE does not support opening files under subfolders, and that includes the configuration files you will have to modify in the next step.

## Configuring the hardware ##

The ESPurna firmware uses build flags to target specific boards or enable support for certain sensors. The Arduino IDE does not have a friendly way to specify build flags from the interface so the best option is to manually modify the '**code/espurna/config/arduino.h**' file to define what we want to build. Edit that file with your favorite editor (it's not accessible from the IDE, the pic below is from Atom) and uncomment the options to suit your need. In the example below we are compiling for Sonoff TH with DHT support.

![Arduino IDE - Hardware configuration from Atom](images/arduino/arduino-hardware.jpg)

Also, you might want to take a look at other compilation options and default values in '**code/espurna/config/general.h**'.

## Building & Flashing the firmware ##

First you will have to choose the right board and memory map. Here you have a list of the supported board types and the suggested configuration:

|Board type|Board names|Flash size|Flash mode|IwIP|
|-|-|-|-|-|
|ESP-12 based modules|Wemos D1 & D1 mini, NodeMCU, Electrodragon, OpenEnergyMonitor MQTT Relay Board,... |4M (3M SPIFFS)|DOUT|LWIP v2|
|Generic ESP8285 module|Sonoff 4CH, Sonoff 4CH Pro, Sonoff Touch, Sonoff B1, Sonoff T1, AI-Thinker Wifi Light|1M (no SPIFFS)*|DOUT|LWIP v2|
|Generic ESP8266 module|All the rest|1M (no SPIFFS)*|DOUT|LWIPv2|

* If you don't see the "1M (no SPIFFS)", you are using Core 2.3.0
Please install custom boards.local.txt and ld script if that's the case.

When using custom boards.local.txt and ld scripts:

|Board type|Board names|Flash size|Flash mode|IwIP|
|-|-|-|-|-|
|Generic ESP8266 module|Any|DOUT|Any|

There will be 4 additional flash sizes available:
- 1M (1 EEPROM Sector, no SPIFFS)
- 2M (4 EEPROM Sectors, 1M SPIFFS)
- 4M (4 EEPROM Sectors, 1M SPIFFS)
- 4M (4 EEPROM Sectors, 3M SPIFFS)

![Arduino IDE - Library options](images/arduino/arduino-board-options.jpg)

Now you are ready to build the project clicking on the 'tick' button. Take a close look at the output window in the IDE for errors (in red). Common errors here could be missing libraries (go back to the installing dependencies section above) or the "Unsupported hardware" error, meaning you have not defined the target device (go back to the configuring hardware section).

Finally, if there were no errors, connect your device (check the [Hardware](Hardware) document for instruction on how to connect your device to flash it), choose the port your programmer is listening to, and flash it clicking on the 'upload' button.
