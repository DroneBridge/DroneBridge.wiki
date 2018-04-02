Programms for groundstation and drone to control the drone. It is responsible for RC messages, configuration uploads/downloads the the flight controller and can handle all MAVLink traffic over one channel. 

One can choose whether to generate the flight controllers serial protocol on the groundstation or use the DroneBridge RC message/protocol. Since the latter one is much shorter in size it is recommended to use it. 

It allows for 12 channels.
If that is a problem for you feel free to create a issue. This helps developers to set priorities.
The code is optimised for minimal system calls and super low latency.

# Supported RCs
 - Turnigy i6S
 - FlySky i6S

**It is very easy to implement support for your RC. Just take a look at the reference implementation in `i6s.c`**

# Calibrating your RC
**It is recommended you calibrate your RC before using it. It is the only way to make sure the full resolution of the RCs output is used.**

1. Calibrate your RC the way you would do it without DroneBridge. Use your RCs built in way of calibrating it
2. On your RC: Set the end-points of every channel to max or (max-1). The i6S e.g. allows to set them to 120%. That is necessary as some RCs only output 8 bit (255 steps of resolution) over USB and you do not want to loose any resolution.
3. Plug in the RC to a computer running Linux (e.g. Raspberry Pi or Ubuntu) and run `sudo apt-get install joystick`
4. Run `jscal -c /dev/input/js0` where js0 is your RC. You might have to try `js1` or `js2`. Follow the instructions.
5. Run `jscal -p /dev/input/js0` and copy the output to `DroneBridgeGround.ini` located in `/boot` on the DroneBridge image. Set the variable `joy_cal=<the_output_of jscal -p /dev/input/js0>`
6. Restart the groundstation

With release v0.4 there will be a more convenient way of calibrating your RC using the DroneBridge app.