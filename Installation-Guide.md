# Basic setup
The basic setup is exactly the same as with EZ-WifiBroadcast.
You need:
* Two Raspberry Pis (Pi Zero W should work but Pi 2 or 3 are recommended)
* Two SD cards with min. 8GB storage
* A Pi camera (v1 or v2)
* Two wifi sticks ([Supported wifi adapters](https://github.com/bortek/EZ-WifiBroadcast/wiki/List-of-Wifi-cards-and-doungles))

Just write the image onto the SD cards using e.g. [Win32 Disk Imager (Windows)](https://sourceforge.net/projects/win32diskimager/) or your favorite Linux tool (e.g. dd or [some GUI tools](https://www.fossmint.com/3-best-gui-enabled-usb-image-writer-tools-on-linux/))
Connect the Pi camera module to the raspberry pi that will be on the drone. Make sure your power supply for both Pis provides min. 2A output current and stable 5V!

**For further details please read the instructions given here: [WifiBroadcast setup and installation guide]( https://github.com/bortek/EZ-WifiBroadcast/wiki#installation--setup)**

## Connecting your MultiWii based flight controller
**Supported flight controllers run Betaflight, Cleanflight or iNAV.**
**The default setup is for iNAV which uses MSPv2. To use with Cleanflight/Betaflight change the setting in the config to version 1**

The telemetry module and android app currently only support LTM telemetry as this is the default for MultiWii.

The Raspberry Pi has one **3.3V** UART port. You can connect this one to a UART on your FC **which also runs on 3.3V** (TX -> RX, RX -> TX). Configure your FC so that it sends MSP or LTM over the serial port. Make sure you change the serial port setting in the DroneBridgeRX.ini file to match the right DroneBridge module with the chosen functionality  (MSP or LTM). Do not use the same port for both! Deactivate the telemetry module if you do not use/need it.

### Example setup using a Raspberry Pi 3 on the drone side
#### Telemetry
**Connect Pi UART**, which is _Pin 06_ (Ground), _Pin08_ (GPIO14), _Pin 10_ (GPIO15)) **to FC UART** **(has to be 3.3V or use regulator)** Connect TX to RX, RX to TX and Ground to Ground. Setup telemetry over this UART on FC. Change setting `interface_telemetry` in `/boot/DroneBridgeRX.ini` to `/dev/ttyAMA0` or `/dev/serial0`

![pi 3 header](https://images.computerfrage.net/media/fragen/bilder/raspberry-pi-model-b-vergleichbare-pins/0_original.jpg?v=1408441560000)

#### RC/MSP/control module
To be able to use the control module or to send any MSP command to the FC using DroneBridge you need to set up a interface used by the control module. As there is only one UART on the Pi it is recommended you **connect to your FC via USB**. If you need more than one UART you can also connect a FTDI adapter to your air Pi. This is recommended if you want to use SUMD as RC link to FC. Most F3/F4/F7 flight controllers come with a micro USB connector which is by default configured as a MSP UART to change settings via the different configurators. Just get a micro USB cable and connect the FC to your Pi. Change setting `interface_MSP` in `/boot/DroneBridgeRX.ini` to `/dev/ttyACM0`. Which should be the default setting.
**The FC usually gets powered by USB so do not connect any other power source to the FC.**

# Using multiple wifi cards
DroneBridge just as WifiBroadcast allows the use of more than one wifi adapter. Check out the EZ-WifiBroadcast Project for further information.

**Beware: This feature is untested.**

In the DroneBridge configuration files you can specify `interface_selection`. Set it to `auto` and one wifi adapter is automatically selected for all modules.

Set `interface_selection` to `manual` and you can specify an interface for every module. So you can e.g. use one wifi stick for video and telemetry and the other one for RC. You can even set them to different frequencies to avoid packet loss and bad video. To change the interface for the control module e.g. set `interface_control=18a6f716a511` where `18a6f716a511` is the MAC address of the interface to be used. To change the frequency you need to edit the wifibroadcast settings. Visit [WifiBroadcast config options](https://github.com/bortek/EZ-WifiBroadcast/wiki/Configuration-options)

PLEASE NOTE: As of release v0.3 DroneBridge modules do not support diversity reception!