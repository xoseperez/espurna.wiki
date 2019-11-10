# Alexa #

**Notice!**<Br>

Current integration using the [fauxmoESP](https://bitbucket.org/xoseperez/fauxmoesp) has known problems when communicating with the most recent Alexa firmware versions, see [#1904](https://github.com/xoseperez/espurna/issues/1904)

## Configuration ##

| Configuration key | Build flag | Description |
| --- | --- | --- |
| | `ALEXA_SUPPORT` | (default:`1`) |
| `alexaEnabled` | `ALEXA_ENABLED` | (default:`1`) Enable Alexa integration on boot |
| `alexaName` | `ALEXA_HOSTNAME` | (default: `""`) Instead of using device's hostname, use the specified name instead |
