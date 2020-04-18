**UARTReplacement** is a configurable plugin for the [CSpect](http://www.cspect.org/) emulator. 

The plugin replaces the internal CSpect emulated [ESP](https://wiki.specnext.dev/ESP8266-01). The replacement UART writes binary bytes to the serial port, whereas the internal CSpect UART constrains bytes to ASCII characters 0x00..0x3f. This doesn't matter so much for sending AT commands to the ESP-01, but programming the ESP with [low-level SLIP commands](https://github.com/espressif/esptool/wiki/Serial-Protocol) requires a binary UART.

The UART dynamically responds to baud rate changes written to the [Next](https://www.specnext.com/about/)'s UART I/O ports, using prescaler calculations taking into account the current video timing.

## Installation
You must be running CSpect version 2.12.20, or newer. The latest version of CSpect is always available to download [here](http://www.cspect.org/).

The latest tested version of the plugin is always available at the [releases](https://github.com/Threetwosevensixseven/CSpectPlugins/releases/latest) page.

Download the `CSpectPlugins.zip` file, then extract the `UARTReplacement.dll` and `UARTReplacement.dll.config` files. Exit CSpect, then copy these into your CSpect directory (the one which contains `CSpect.exe`).

CSpect is supplied with some plugins preinstalled. If your CSpect installation already has these two files, skip to the [Configuration](#Configuration) section unless you wish to update to the latest plugin version.

Restart CSpect to enable the plugin.

## Uninstallation
To uninstall, exit CSpect and delete the `UARTReplacement.dll` file from the CSpect directory.

## Configuration
The plugin can be configured by editing the `UARTReplacement.dll.config` file in your favourite text editor. Always restart CSpect after changing the configuration. You may configure these settings:

### PortName
Set this to the name of the serial port you are using on your host operating system, for example `COM5` or `/dev/ttyS0`.

The default value is `COM1`.

## Serial Port Exclusive Use
CSpect can operate in two modes. The default mode internally emulates a cut-down ESP-01 directly, without using a serial port. The passthrough mode uses the <nobr>`-com`</nobr> argument on the CSpect command line to specify a PC serial port to pass the UART traffic to, for example <nobr><code>-com="COM1:115200"</code></nobr>.

CSpect passthrough mode and this plugin both require exclusive use of the serial port in order to operate, and CSpect passthrough mode locks the port for exclusive use before the plugin initiates. Therefore you should also use this plugin in default mode, without specifying a <nobr>`-com`</nobr> argument on the CSpect command line. Always specify the [PortName](https://github.com/Threetwosevensixseven/CSpectPlugins/wiki/UART-Replacement#portname) in the `UARTReplacement.dll.config` file instead.

## Baud Rate
The routine for the prescaler baud calculations does an integer division: `clock rate / prescaler value`, using truncation instead of rounding. For example, using HDMI timings the plugin calculation for 115200 baud is `27000000 / 234 = 115384` baud. 

In practice, this is what is most likely to work, as the ESP-01 effectively uses a similar calculation in its divider chain circuit. Issuing these commands:

```
AT+UART_CUR=115200,8,1,0,0
AT+UART_CUR?
```

also reports `115384` baud. (Note that `AT+UART_CUR?` is only available on more recent ESP firmwares, but older firmwares also operate the divider chain in the same way.)