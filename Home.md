# **Beta v0.2 released!**
**[Download](https://github.com/seeul8er/DroneBridge/releases)**

Check out the installation guide and wifibroadcast wiki

# Blackbox
Note: MavLink & MSP uplink still missing

![Blackbox](https://github.com/seeul8er/DroneBridge/blob/master/wiki/Blackbox.png)

# Modules overview
The current concept of how the modules will communicate with each other in beta v0.3. Updated graphics follow.

![modules communication concept](https://raw.githubusercontent.com/seeul8er/DroneBridge/nightly/wiki/modules_quick_concept.png)

The Raspberry Pi only possesses one UART. A second serial connection can be made using USB to serial. Many flight controllers have a built in USB to serial port that can be used for this purpose. With MAVLink based flight controllers it will be possible to do all the communication (telemetry, missions, RC) with just one serial port connected to the Pi. The control module will then take over the entire communication with the flight controller. The telemetry module gets deactivated.

# Inter process communication
![IPC](https://raw.githubusercontent.com/seeul8er/DroneBridge/master/wiki/IPC.png)

# Differences to WBC 1.6 image
## Packages
* python3-pip
* python3
## Required python3 packages:
* python3-psutil
* python3-serial
* python3-sysv-ipc
* python3-netifaces

## Other stuff
In file `/etc/fstab` change line `/dev/mmcblk0p1  /boot           vfat    defaults,ro             0       2` to `/dev/mmcblk0p1  /boot           vfat    defaults,rw             0       2` to make config files writeable