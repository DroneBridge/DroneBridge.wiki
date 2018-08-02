# How to activate?
**As of release v0.3 almost everything that a standard WifiBroadcast image can do is supported by DroneBridge. Please do not use WBC to deliver telemetry.**
DroneBridge telemetry module is activated by default. The ground implementation is fully integrated into the code of the proxy module. To activate manually:

In `wifibroadcast-1.txt` set: 
* `TELEMETRY_TRANSMISSION=db`

In `DroneBridgeAir.ini` set: 
* `en_tel=Y`
* `interface_telemetry=<your UART/USB connected to FC>` (e.g. `/dev/serial0` for UART or `/dev/serial1` for USB)

In `DroneBridgeGround.ini` set: 
* `port_smartphone_ltm=1604`

# How to deactivate?
In `DroneBridgeAir.ini` set: 
* `en_tel=N`

# What can it do?

* supports auto-detection of MAVLink & LTM telemetry
* Transparent link when set to MAVLink
* Parsing of messages when set to LTM
* does not use FEC --> smaller packets, some bad frames are acceptable
* compatible with WifiBroadcast OSD and DroneBridge app
* Handles sending of data to secondary screen (app) by itself (like any other DroneBridge module)

It is not recommended to use the telemetry module in combination with MAVLink since it only allows for a directional link. As the Raspberry Pi does only have one dedicated UART you will not be able to upload anything to the flight controller via MAVLink since the telemetry module does not support this.

Use the control module instead! It creates a transparent bi-directional link and can handle MAVLink messages of all kind.

WifiBroadcast uses the same technique for telemetry as for video. Which means it adds extra information to every packet to be able to perform a forward error correction (FEC). It also buffers the data from the flight controller, waiting until there is "enough" to be sent. This leads to multiple LTM frames being sent over the radio link at once. Some of the LTM frames even get split up in between frames, causing problems when being reassembled if a packet is lost.