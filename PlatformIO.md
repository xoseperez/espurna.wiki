# Build & Flash the Firmware with PlatformIO

## Installing PlatformIO

You can check the [getting started](http://platformio.org/get-started) page in the PlatformIO site to know how to setup the environment for your platform. There are also some videos on YouTube about it. 

## Installing dependencies & building the firmware

PlatformIO will take care of the library dependencies. The first time you run the build process it will fetch and install all the libraries required by ESPurna in the specified versions.

For the most up-to-date list, please see [`code/platformio.ini`](https://github.com/xoseperez/espurna/blob/dev/code/platformio.ini) lib_deps = ... in the common section.

* Benoit Blanchon's [ArduinoJson](https://github.com/bblanchon/ArduinoJson)
* Marvin Roger's [AsyncMqttClient](https://github.com/marvinroger/async-mqtt-client) <sup> [[1]](#footnote1)</sup>
* Pascal Kurtansky's [Brzo I2C](https://github.com/pasko-zh/brzo_i2c) <sup> [[2]](#footnote2)</sup>
* The PatternAgents (et al.) [Embedis](https://github.com/thingSoC/embedis)
* Oscar Rovira's fork of Peter Lerup [ESPSoftwareSerial](https://github.com/krosk93/espsoftwareserial) <sup> [[3]](#footnote3)</sup>
* Hristo Gochkov's [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP)
* Hristo Gochkov's [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
* Mark Szabo (et al.) [IrRemoteES8266](https://github.com/markszabo/IRremoteESP8266) <sup> [[4]](#footnote4)</sup>
* Myles Eftos's [mDNSresolver](https://github.com/madpilot/mDNSResolver) <sup> [[5]](#footnote5)</sup>
* German Martin's [NtpCLientLib](https://github.com/gmag11/NtpClient)
* Paul Stoffregen (et al.) [OneWire](https://github.com/PaulStoffregen/OneWire) <sup> [[6]](#footnote6)</sup>
* Mariusz Kacki's [PMS](https://github.com/fu-hsi/PMS) <sup> [[7]](#footnote7)</sup>
* Nick O'Leary's [PubSubClient](https://github.com/knolleary/pubsubclient) <sup> [[1]](#footnote1)</sup>
* Randy Simons' [RemoteSwitch](https://github.com/jccprj/RemoteSwitch-arduino-library) <sup> [[8]](#footnote8)</sup>
* My fork of Michael Maregolis & Paul Stoffregen's [Time](https://github.com/xoseperez/Time)

And my own libraries:

* [DebounceEvent](https://bitbucket.org/xoseperez/debounceevent.git)
* [FauxmoESP](https://bitbucket.org/xoseperez/fauxmoesp.git) <sup> [[9]](#footnote9)</sup>
* [HLW8012](https://bitbucket.org/xoseperez/hlw8012.git) <sup> [[10]](#footnote10)</sup>
* [JustWifi](https://bitbucket.org/xoseperez/justwifi.git)
* [my92xx](https://github.com/xoseperez/my92xx) <sup> [[11]](#footnote11)</sup>
* [NoFUSS](https://bitbucket.org/xoseperez/nofuss.git) <sup> [[12]](#footnote12)</sup>

Notes in the list above: 

<a name="footnote1"><sup>1</sup></a> The firmware will be compiled either with AsyncMqttClient or PubSubClient, depending on the MQTT_USE_ASYNC setting. Default to use AsyncMqttClient.  
<a name="footnote2"><sup>2</sup></a> The firmware will be compiled either with Wire or Brzo I2C, depending on the I2C_USE_BRZO setting. Defaults to use the standard Wire library.  
<a name="footnote3"><sup>3</sup></a> Required when either MHZ19_SUPPORT, PMSX003_SUPPORT or V9261F_SUPPORT are set to 1 (sensor).  
<a name="footnote4"><sup>4</sup></a> Required for some LED controller with IR receivers.   
<a name="footnote5"><sup>5</sup></a> Required when MDNS_CLIENT_SUPPORT is set to 1.  
<a name="footnote6"><sup>6</sup></a> Required when DALLAS_SUPPORT is set to 1 (sensor).  
<a name="footnote7"><sup>7</sup></a> Required when PMSX003_SUPPORT is set to 1 (sensor).  
<a name="footnote8"><sup>8</sup></a> Required when RF_SUPPORT is set to 1.  
<a name="footnote9"><sup>9</sup></a> Required when ALEXA_SUPPORT is set to 1. This is the default value.  
<a name="footnote10"><sup>10</sup></a> Required when HLW8012_SUPPORT is set to 1 (sensor).  
<a name="footnote11"><sup>11</sup></a> Required when using LIGHT_PROVIDER_MY92XX.  
<a name="footnote12"><sup>12</sup></a> Required when NOFUSS_SUPPORT is set to 1.  

These libraries are automatically installed once you first try to build the project. But if you are updating to a newer version it's always a good idea to **manually force them to update**:

```bash
> pio lib update
```
Once you have all the code, you can check if it's working by:

```bash
> pio run -e itead-sonoff-basic
```

If it compiles you are ready to flash the firmware.

The built `.bin` file can be found at `.pio/build/itead-sonoff-basic/firmware.bin`

## Flash your board

Wire your board (check the [Hardware page](Hardware)) and flash the firmware (with ```upload```):

```bash
> pio run -t upload -e itead-sonoff-basic
```

(or any other environment, depending on the board you are working with).

## Customize build settings

### platformio.ini format

Please refer to the official PlatformIO documentation for `platformio.ini`:
https://docs.platformio.org/en/latest/projectconf/

ESPurna's platformio.ini has the following structure:
- `code/espurna/` is set as source code root directory 
- `code/platformio_override.ini` can be used to override existing or create new sections.
- `[common]` sections is used to set some variables that later will be used as `${common.variable}`
- `[env]` section implicitly provides keys for every environment, so we don't have to repeat ourselves
- `[env:...-base]` specifies framework (arduino, only available option), board (upload settings, variant build flags), ldscript (memory regions, flash constants and flash size), platform (PlatformIO build system version) and platform_packages (in case we need to change build tools versions)
- `[env:named]` extends from the `-base` environment and sets `src_build_flags` with our project-specific flags. Common way to specify hardware is to have `#if defined(HARDWARE_FLAG)` (see `code/espurna/config/hardware.h') and add `-DHARDWARE_FLAG` when you need to enable multiple `#define` options.

It is important to note that in case of repeating keys:
```ini
[env:example]
extends = esp8266-1m-base
src_build_flags = -DMY_CUSTOM_HARDWARE -DUSE_CUSTOM_H

[env:override]
extends = env:example
src_build_flags = -DANOTHER_HARDWARE
```
When building `env:override`, `-DUSE_CUSTOM_H` will not be added to the compiler build flags. To append to the existing variable you would need to explicitly specify the key that you want it to use. For example:
```ini
[env:example]
extends = esp8266-1m-base
src_build_flags = -DMY_CUSTOM_HARDWARE -DUSE_CUSTOM_H

[env:override]
extends = esp8266-1m-base
src_build_flags = ${env:example.src_build_flags} -DSOME_OTHER_FLAG=1
```

### build_flags and src_build_flags

- `src_build_flags` is used only by our project's files
- `build_flags` sets command line options for project's files, Core and libraries

For example, our `[env]` sections contains the following flags:
```ini
build_flags = -g -w -DNO_GLOBAL_EEPROM -DPIO_FRAMEWORK_ARDUINO_LWIP2_HIGHER_BANDWIDTH
```
Where:
- `-g` add debug information into the resulting `.elf` file
- `-w` suppresses build warnings for libraries and Core
- `-DNO_GLOBAL_EEPROM` is a compatibility flag that disables Core built-in EEPROM library which conflicts with the EEPROM_Rotate. (**WARNING** removing it will cause build to fail with recent Core versions, unless you also change `board_build.ldscript` to the value that will use the .ld file from the Core, see [tools/sdk/ld](https://github.com/esp8266/Arduino/tree/master/tools/sdk/ld))
- `-DPIO_FRAMEWORK_ARDUINO_LWIP2_HIGHER_BANDWIDTH` sets lwipv2 variant to 1460 MSS option, see https://docs.platformio.org/en/latest/platforms/espressif8266.html#lwip-variant and / or https://github.com/esp8266/Arduino/blob/9845deb2832bb28bf355d5ff652eb7908977b443/tools/platformio-build.py#L199-L244 for the upstream configuration options.

Any environment that wants to modify build flags needs to explicitly specify the existing build_flags variable as `build_flags = ${common.build_flags} -DLIBRARY_CUSTOM_FLAG=12345 -DPIO_FRAMEWORK_ARDUINO_ESPRESSIF_SDK221`.

### Custom environment
If you want to modify the stock configuration but you don't want to touch the repo files you can create a brand new environment in the `code/platformio_override.ini`:
```ini
[env:my-environment]
extends = esp8266-1m-base
src_build_flags = -DITEAD_SONOFF_BASIC -DDHT_SUPPORT=1
```

### custom.h
Add `-DUSE_CUSTOM_H` to `src_build_flags` and create `code/espurna/config/custom.h`. For example:
```cpp
#define WEB_EMBEDDED 0
#define NTP_SERVER              "it.pool.ntp.org"
#define MQTT_TOPIC              "my/topic"
#define DOMOTICZ_ENABLED 1
#define ALEXA_SUPPORT 0
```
(see `code/espurna/config/general.h` and `code/espurna/config/sensor.h` for available flags)

It is also possible to add flag through command line by setting OS environment variables `PLATFORMIO_SRC_BUILD_FLAGS` and `PLATFORMIO_BUILD_FLAGS`, for `src_build_flags` and `build_flags` respectively:
```sh
export PLATFORMIO_SRC_BUILD_FLAGS="-DUSE_CUSTOM_H"
```
We also provide a `ESPURNA_FLAGS` OS environment variable that is used by the [OTA](OTA#using-generic-environments):
```sh
export ESPURNA_FLAGS="-DUSE_CUSTOM_H"
```
`ESPURNA_FLAGS` is interchangeable with the `PLATFORMIO_SRC_BUILD_FLAGS` and both will append flags into the existing `src_build_flags` contents.

### Advanced options

#### `-DDISABLE_POSTMORTEM_STACKDUMP` (`build_flags` / `src_build_flags` option)

Used to disable serial print of postmortem stack dump after a board crashes. This functionality is part of the Arduino Core, so we build a dummy file with an empty printf function and replace the reference to printf in the resulting .o file. Kind of a hack, this should probably be configured in the Core itself. But, we need to write a patch for that.

#### `ESPURNA_PIO_PATCH_ISSUE_1610` (OS environment variable)

Temporary solution for the https://github.com/xoseperez/espurna/issues/1610, ATM this option is only used in CI to build release .bin files

#### `ESPURNA_PIO_SHARED_LIBRARIES` (OS environment variable)

Before building the source, PIO build system will call `pio lib -d <destination dir> install <platformio.ini lib_deps contents>`. This was introduces as a workaround for the [following change in PlatformIO 4.0](https://docs.platformio.org/en/latest/core/history.html#id13):
> - Library Management  
>   Switched to workspace .pio/libdeps folder for project dependencies instead of .piolibdeps" 

- In CI, destination dir is set to `~/.platformio/lib`
- Otherwise, destination is set to `${common.shared_libdeps_dir}`

#### `ESPURNA_BUILD_SINGLE_SOURCE` (OS environment variable)

Combine every .cpp into a single file to significantly speed up compilation process. This will also result in a reduced .bin size (~7KB smaller). ATM this option is only used in CI to build release .bin files

#### `ESPURNA_FLAGS`, `ESPURNA_IP`, `ESPURNA_AUTH`, `ESPURNA_BOARD` (OS environment variables)

- `ESPURNA_IP` flags upload type as OTA (when using `-t upload`) and adds `--ip=$ESPURNA_IP` to the espota.py arguments list
- `ESPURNA_AUTH` adds `--auth=$ESPURNA_AUTH` to the espota.py arguments list (depends on `ESPURNA_IP`)
- `ESPURNA_FLAGS` adds it's contents into the projects build flags (modify `src_build_flags` for the same result)
- (legacy) `ESPURNA_BOARD` updates build flags with `-D$ESPURNA_BOARD`. This was used previously as a platformio.ini substitution, but is no longer used and will be removed in the future.