## What does it do?

DroneBridge Proxy module acts as an interface between UDP (wifi, android app) and the long range link. It is designed for bidirectional communication. It can/should be used to send and receive MSP or MAVLink messages (should not be used for telemetry). The proxy module is "connected" to the control module on the UAV. 

The module listens for messages on UDP port 1607. It returns messages to the clients IP:Port. As for now it also updates from the IP-Checker module every five seconds. However the dest-IP form the IP-Checker module is overwritten in case an UDP packet is received.

## What is it good for?

DroneBridge app uses the proxy module to upload missions and to get extra information from the flight controller. However, the modular design of DroneBridge allows you to hook up any program to the module. Just send your data via UDP to port 1607 on the ground station. One command per packet. All data is forwarded to the control module on the AirPi. From there it goes to the flight controller via a serial connection.

**It allows one to use [mwptools](https://github.com/stronnag/mwptools) with DroneBridge. Check out the wiki to learn more about it**
With mwptools one can create and upload missions to INAV based flight controllers.

Any other ground control software like QGroundControl or AMPPlanner etc. should work however they are untested. Configure them to send their messages to port 1607 on the ground station via UDP.
