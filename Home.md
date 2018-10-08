# **Beta v0.5 released!**
**[Download](https://github.com/seeul8er/DroneBridge/releases)**

Check out the installation guide and wifibroadcast wiki

# Blackbox

![Blackbox](https://github.com/seeul8er/DroneBridge/blob/master/wiki/Blackbox.png)

# Modules overview
How the modules communicate with each other in beta v0.3+.

![modules communication](https://github.com/seeul8er/DroneBridge/blob/nightly/wiki/Modules.png)

The Raspberry Pi only possesses one UART. A second serial connection can be made using USB to serial. Many flight controllers have a built in USB to serial port that can be used for this purpose. With MAVLink based flight controllers it will be possible to do all the communication (telemetry, missions, RC) with just one serial port connected to the Pi. The control module will then take over the entire communication with the flight controller. The telemetry module gets deactivated.

# Differences to WBC 1.6 image
## Packages
* python3
* python3-pip
* ntp

## Required python3 packages:
* python3-psutil
* python3-serial
* python3-sysv-ipc
* python3-netifaces
* python3-rpi.gpio
* python3-evdev
* python3-pyric

`apt install python3 python3-pip ntp python3-psutil python3-serial python3-sysv-ipc python3-netifaces python3-rpi.gpio python3-evdev python3-pyric`

## Packages on hold to prevent overwrite:
* debconf (might not be necessary)
* firmware-brcm80211 (might not be necessary)
* firmware-ralink
* firmware-realtek
* hostapd (might not be necessary)
* raspberrypi-kernel
* raspberrypi-sys-mods (might not be necessary)
* va-driver-all (might not be necessary)

`apt-mark hold debconf firmware-brcm80211 firmware-ralink firmware-realtek hostapd raspberrypi-kernel raspberrypi-sys-mods va-driver-all`

## Mount /boot writable to enable changes of settings files
In file `/etc/fstab` change line `/dev/mmcblk0p1  /boot           vfat    defaults,ro             0       2` to `/dev/mmcblk0p1  /boot           vfat    defaults,rw             0       2` to make config files writeable