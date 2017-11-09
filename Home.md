# **Beta v0.1 released!**
**[Download](https://github.com/seeul8er/DroneBridge/releases)**

Check out the installation guide and wifibroadcast wiki

# Modules overview
![Concept](https://raw.githubusercontent.com/seeul8er/DroneBridge/master/wiki/Concept.png)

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