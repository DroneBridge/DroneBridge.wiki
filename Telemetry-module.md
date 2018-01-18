# How to activate?
**As of release v0.3 almost everything that a standard WifiBroadcast image can do is supported by DroneBridge. Please do not use WBC to deliver telemetry or to do other things.**
DroneBridge telemetry module is activated by default. To activate manually:

In `wifibroadcast-1.txt` set: 
* `TELEMETRY_TRANSMISSION=db`

In `DroneBridgeAir.ini` set: 
* `en_tel=Y`
* `interface_telemetry=<your UART/USB connected to FC>` (e.g. `/dev/ttyAMA0` or `/dev/serial0` for UART)

In `DroneBridgeGround.ini` set: 
* `en_tel=Y`
* `port_smartphone_ltm=1604`

# How to deactivate?
In `DroneBridgeAir.ini` set: 
* `en_tel=N`

If you want wbc telemetry instead of db just go inside `wifibroadcast-1.txt` and set: 
* `TELEMETRY_TRANSMISSION=wbc`

Make sure DroneBridge telemetry is disabled. Otherwise it will not work.

# What can it do?
DroneBridge telemetry:
* supports auto detection of MAVLink & LTM telemetry
* bundles MAVLink telemetry to create less overhead.
* sends frames without splitting (long range and groundstation to app). Less lost frames.
* sends LTM frame right after it is available --> lower latency
* does not use FEC --> smaller packets, some bad frames are acceptable
* compatible with WifiBroadcast OSD and DroneBridge app
* Handles sending of data to secondary screen (app) by itself (like any other DroneBridge module)

WifiBroadcast uses the same technique for telemetry as for video. Which means it adds extra information to every packet to be able to perform a forward error correction (FEC). It also buffers the data from the flight controller, waiting till there is "enough" to be sent. This leads to multiple LTM frames being sent over the radio link at once. Some of the LTM frames even get split up in between frames, causing problems when being reassembled if a packet is lost.