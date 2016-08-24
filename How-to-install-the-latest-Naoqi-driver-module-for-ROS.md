# Overview
The naoqi_driver module is a NAOqi module that also acts as a ROS node. It bridges with ROS, and publishes several sensor data as well as the robot position.


# Before starting
Make sure your Virtual Nao is ready.

## Making enough system space 

* Create directories "/home/opt/portage" and "/home/opt/tmp".
* Edit "/usr/share/portage/config/make.globals" and replace "/usr/portage" with "/home/opt/portage", replace "/var/tmp" with "/home/opt/tmp".
```
nano /usr/share/portage/config/make.globals
```
* Move non-critical /usr subdirectories to /opt e.g.
```
mkdir /home/opt/usr
cp -a /usr/share /home/opt/usr/share
rm -rf /usr/share
ln -sf /home/opt/usr/share /usr/share
```

## Updating Portage Tree

Sync the Portage tree using the mirrors by fetching the latest differences.
```
emerge --sync
emerge portage
```