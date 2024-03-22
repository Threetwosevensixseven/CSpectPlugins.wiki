**UARTReplacement** is a configurable plugin for the [CSpect](http://www.cspect.org/) emulator, which replaces the internal CSpect emulated [ESP](https://wiki.specnext.dev/ESP8266-01) and [Raspberry Pi Accelerator](https://wiki.specnext.dev/Pi:Main_Page) UARTs.

The replacement UARTs write binary bytes to the serial port, whereas the internal CSpect UARTs constrain bytes to ASCII characters `0x00..0x3f`. This doesn't matter so much for sending AT commands to the ESP-01, but programming the ESP with [low-level SLIP commands](https://github.com/espressif/esptool/wiki/Serial-Protocol) requires a binary UART. Also the [NextPi](https://wiki.specnext.dev/Pi:NextPi) SUPervisor uses non-ASCII control bytes.

The UARTs dynamically respond to baud rate changes written to the Next's [UART I/O ports](https://gitlab.com/SpectrumNext/ZX_Spectrum_Next_FPGA/-/blob/1a711c9af61876f22ffd9512fa8d8544d3f53b16/cores/zxnext/ports.txt#L364), using prescaler calculations taking into account the [current video timing](https://gitlab.com/SpectrumNext/ZX_Spectrum_Next_FPGA/-/blob/dad52d4a91e43850c55bc1e3c76cebfe45d49164/cores/zxnext/nextreg.txt#L232).

The UARTs also drive the serial [DTR](https://en.wikipedia.org/wiki/Data_Terminal_Ready)
and
[RTS](https://en.wikipedia.org/wiki/RS-232#RTS,_CTS,_and_RTR)
lines in response to ESP 
[RST](https://gitlab.com/SpectrumNext/ZX_Spectrum_Next_FPGA/-/blob/dad52d4a91e43850c55bc1e3c76cebfe45d49164/cores/zxnext/nextreg.txt#L48)
and GPIO
[enable](https://gitlab.com/SpectrumNext/ZX_Spectrum_Next_FPGA/-/blob/dad52d4a91e43850c55bc1e3c76cebfe45d49164/cores/zxnext/nextreg.txt#L927)
and
[control](https://gitlab.com/SpectrumNext/ZX_Spectrum_Next_FPGA/-/blob/dad52d4a91e43850c55bc1e3c76cebfe45d49164/cores/zxnext/nextreg.txt#L929)
nextregs; and Pi GPIO
[enable](https://gitlab.com/SpectrumNext/ZX_Spectrum_Next_FPGA/-/blob/dad52d4a91e43850c55bc1e3c76cebfe45d49164/cores/zxnext/nextreg.txt#L887)
and
[control](https://gitlab.com/SpectrumNext/ZX_Spectrum_Next_FPGA/-/blob/dad52d4a91e43850c55bc1e3c76cebfe45d49164/cores/zxnext/nextreg.txt#L882)
nextregs. This is required for ESP
[boot mode selection](https://docs.espressif.com/projects/esptool/en/latest/esp8266/advanced-topics/boot-mode-selection.html),
and for a proposed NextPi GPIO protocol to control the SUPervisor and applications when the UART is otherwise engaged.

## Installation
You must be running CSpect version 2.19.4.4, or newer. The latest version of CSpect is always available to download [here](http://www.cspect.org/).

The latest tested version of the plugin is always available at the [releases](https://github.com/Threetwosevensixseven/CSpectPlugins/releases/latest) page.

Download the `CSpectPlugins.zip` file, then extract the `UARTReplacement.dll` and `UARTReplacement.dll.config` files. Exit CSpect, then copy these into your CSpect directory (the one which contains `CSpect.exe`).

CSpect is supplied with some plugins preinstalled. If your CSpect installation already has these two files, skip to the [Configuration](#Configuration) section unless you wish to update to the latest plugin version.

Restart CSpect to enable the plugin.

**If you're using this plugin, _do not_ start CSpect with the `-com` or `-com2` arguments.**

## Uninstallation
To uninstall, exit CSpect and delete the `UARTReplacement.dll` file from the CSpect directory.

## Configuration
The plugin can be configured by editing the `UARTReplacement.dll.config` file in your favourite text editor. Always restart CSpect after changing the configuration. You may configure these settings:

### EspPortName
Set this to the name of the serial port you are using on your host operating system to talk to the ESP, for example `COM3` or `/dev/ttyS0`.

The default value is `COM1`.

### PiPortName
Set this to the name of the serial port you are using on your host operating system to talk to the Pi, for example `COM52` or `/dev/ttyS1`.

The default value is `COM2`.

### PiMapGpio4And5ToDtrAndRtsEnable
Set this to `True` if you want writes to Pi GPIO pin 4 to drive the serial port DTR line, and writes to Pi GPIO pin 5 to drive the serial port RTS line.

The default value is `False`.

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