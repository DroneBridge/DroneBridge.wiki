**Milestones for past and upcoming releases:**

## Beta v0.3 (released)
* ✔ Based on Wifibroadcast 1.6RC6
* ✔ support LTM and MAVLink telemetry over telemetry module
* ✔ support LTM and MAVLink telemetry in DroneBridge Android app over same port
* ✔ Auto detection on telemetry type in telemetry module (MAVLink stream and LTM packet wise)
* ✔ Implementation of DroneBridge RC protocol
* ✔ Status module sends status-frames and rc-channel-frames to Android app
* ✔ Android app can display RC values from MAVLink telemetry and rc-channel-frames from status module
* ✔ Full move to DroneBridge raw protocol v2
* ✔ Control module on drone sends received packet count (RC related) to status module
* ✔ Control module has two open raw ports: One for MAVLink/MSP up/downlink and for DroneBridge RC messages
* ✔ Creating libdb_common: A library doing all the raw protocol related stuff for faster development
* ✔ Full move to libdb_common with all modules implemented in C
* ✔ Allow to request individual settings (DB, wbc) using the DroneBridge communication protocol --> smaller packets, less traffic and better control
* ✔ Implement DroneBridge proxy module to manage MSP/MAVLink messages between raw and UDP interface
* ✔ MSP/MAVLink transparent up and downlink using control module and proxy module
* ✔ Support MAVLink over only one serial port (telemetry, RC, commands over one module and serial port) using control module
* ✔ Make all UDP ports configurable
* ✔ Add RC via SUMD option to control module for use with MAVLink FCs: --> [DB_RC] --> control module --> [SUMD] --> FC
* ✔ Allow to easily configure serial port setup and module setup via the Android app and the communication module

## Beta v0.3.1 (released)

* ✔ Provide a new MAVLink config option that is a simple pass through

## Beta v0.4

* ✔ Verified SUMD RC output in UAV
* ✔ App sends user data for debugging purposes (only on crash)
* ✔ Implement telemetry module (air and ground) in C for less CPU usage
* ✔ Merge telemetry module code & proxy module code into one executable
* ✔ Release DroneBridge for ESP32 (ultra cheap medium-range UAV link)
* ✔ Added working example on how to use DroneBridge python lib
* ✔ New and more robust hotspot checker (move away form EZ-Wifibroadcasts way of doing things)
* ✔ Fixed OSD via proxy telemetry

## Beta v0.5 and later...
* Make it easier/more convenient to calibrate the RC. Use of jscal-store & jscal-restore. Make it possible to init calibration from DroneBridge app. No jscal -s command required anymore. But keep it so users can execute other cool stuff on RC init like remapping of channels etc.
* Allow for RC overrides on DroneBridge control module. Override messages are received by status module and written to corresponding shared memory
* Implement diversity reception on all ground modules
* Upload and verify missions using android app
* Allow to select video source on drone and phone: Pi camera or UVC (easycap) (directly to phone or to AirPi)
* Create a less CPU intensive OSD that looks nicer and is optimized for aerial photography. Use it instead of WBC OSD
* Allow the creation of missions for iNAV and MAVLink in the Android app
* Implement head tracking module that uses RC overwrite
* Implement head tracking in Android app and send data to head tracking module and allows for VR goggles to be used
* Allow DroneBridge to start in "Desktop-Mode" on ground pi to use with mwptools (iNAV) or QGroundControl, AMP Planner 2 UgCS (MAVLInk)