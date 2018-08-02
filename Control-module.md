Programs for ground station and AirPi to control the UAV. It is responsible for DroneBridge RC messages, configuration uploads/downloads to the flight controller and can handle all MAVLink traffic transparently.

One can choose whether to generate the flight controllers serial protocol on the ground station or use the DroneBridge RC message/protocol. Since the latter one is much shorter when it comes to packet size it is the recommended one. 

The DroneBridge RC implementation allows for 12 channels.
The code is optimised for minimal system calls and low latency. The update rate is fixed at about 60Hz with should be enough for all kinds of applications. Higher update times will result in more interference with the video downlink.

# Supported RCs
 - Turnigy i6S
 - FlySky i6S
 - OpenTX based RCs like all FrSky ones (tested with FrSky X-Lite)

It is very easy to implement support for your RC or any other kind of input device. Just take a look at the reference implementation in `i6s.c` or `opentx.c`.

# Calibrating your RC
**It is recommended you calibrate your RC before using it. It is the only way to make sure the full resolution of the RCs output is used.**

1. Calibrate your RC the way you would do it without DroneBridge. Use your RCs built-in way of calibrating it
2. Go into the app and see what the output of the channels is
3. If the range is not correct go and click on "adjust DroneBRidge RC endpoints" (this has no effect on i6S, see below)
4. Remove and replug the RC into the ground station
5. If the endpoints are still of go adjust them on your transmitter

i6S has hard-coded calibration parameters. Hitting "adjust DroneBRidge RC endpoints" will have no effect. It is expected that your endpoints are set to 120%. That way all of the available 8bit resolution is used. Calibrate your RC first with the built-in method of the transmitter.