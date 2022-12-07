> Note: By default, telnet server will disallow connections in STA mode.

## Description

Basic telnet server. Supports all serial connection terminal commands.

## Build settings

| Build flag | Description | Default value |
| --- | --- | --- |
| `DEBUG_TELNET_SUPPORT` | Show debug messages | `1` (on) |
| `TELNET_SUPPORT` | | `1` (enabled) |
| `TELNET_AUTHENTICATION` | Require password when connecting | `1` (on) |
| `TELNET_PORT` | | `23` |
| `TELNET_STA` | Allow connections when in STA mode | `0` (off) |
| `TELNET_SUPPORT` | Enable Telnet module | `1` (on) |
| `TELNET_MAX_CLIENTS` | Maximum amount of simultaniously connected clients | `1` |
| `TELNET_LINE_BUFFER_SIZE` | Temporary buffer size; when data arrives in multiple pacckets, without a trailing new line | `256` |
| `TELNET_REVERSE_SUPPORT` | Initiate connection with a remote server using `telnet.reverse` terminal command or MQTT topic | `0` (disabled) |

## Configuration

|Key|Description|Possible values|Default value|
| --- | --- | --- | --- |
| telnetSTA | Allow connections in STA mode | 0 (no) or 1 (yes) | 0 (no) |
| telnetAuth | Require password when connecting | 0 (no) or 1 (yes) | 1 (yes) |
| telnetPort | | | 23 |
