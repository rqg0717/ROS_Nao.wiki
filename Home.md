# Welcome to the ROS_Nao wiki!


# Overview
To install ROS Indigo distribution on Nao, we need to install ROS required system dependencies first. Nao's operating system is based on a Gentoo x32_86 architecture, so we need to use the emerge tool to install the dependencies, since no compiler is available on Nao. To install ROS, we use robotpkg. [robotpkg ](http://robotpkg.openrobots.org/)is a compilation framework and packaging system for installing robotics software developed by the robotic community. 

# Before starting
Make sure your Nao robot is ready.

## 1.Factory Reset
+ Get a Flash Drive larger than 512MB. Delete all existing partitions using GParted on linux or Diskpart on Windows. For more details please see: [Clean up a USB drive](http://doc.aldebaran.com/2-1/software/naoflasher/naoflasher.html#usb-cleanup-windows).
+ Get a NAOFlasher and the OpenNao image from [Aldebaran Software](https://community.aldebaran.com/en/resources/software) according to the Operating System of your computer.
+ Write the image to the USB.
+ Plug the USB drive into the Nao's USB port and reboot it.

**Note:** For some reasons, sometimes you need to create a Primary partition on the USB after you clean it up. For most time, PNY USB drives do not work with the NAOFlasher.

## 2. Installing and configuring the package managers

**Note:** For Nao the main user is _nao_, and like any GNU/Linux system, there is a super-user _root_. By default, passwords are usernames. Therefore, changing user to _root_ using the _su_ command will request the password _root_ . e.g.

```
$ ssh nao@192.168.1.2
login: nao
password: nao
nao [0] ~ $ su
password: root
root@nao [0] ~ $
```
* Download ROS_Nao/install.sh to /home/nao.
* Execute the install.sh script.
```
root@nao [0] nao # sudo sh install.sh
```

## 3. Making enough system space 
<del>Move /usr to the SD card.
**WARNING:** This will require a immediate reboot, Nao will become non-operational until rebooted after /usr is moved.

<del>Copy /usr into /opt
```
sudo rsync -aP /usr /opt/
```
<del>Create the new mount point
```
echo "/opt/usr /usr none bind" | sudo tee -a /etc/fstab
```
<del>Move the current /usr directory to a new location so we can clean it up later.
```
sudo mv /usr /usr.bak
```
* Create directories "/opt/portage" and "/opt/tmp".
* Edit "/usr/share/portage/config/make.globals" and replace "/usr/portage" with "/opt/portage", replace "/var/tmp" with "/var/tmp".
```
nano /usr/share/portage/config/make.globals
```
* Move non-critical /usr subdirectories to /opt
```
mkdir /opt/usr
cp -a /usr/share /opt/usr/share
rm -rf /usr/share
ln -sf /opt/usr/share /usr/share
```
# Installation

## 1. Setting up the virtual-nao
* Download OpenNAO OS VM from
[OpenNAO OS VirtualBox 2.1.2](https://community.ald.softbankrobotics.com/en/dl/ZmllbGRfY29sbGVjdGlvbl9pdGVtLTU1NC1maWVsZF9zb2Z0X2RsX2V4dGVybmFsX2xpbmstMC1mYTc0ZTQ%3D?width=500&height=auto)

* Get **VirtualBox** from [VirtualBox download](https://www.virtualbox.org/wiki/Downloads)

* Getting started with the virtual-nao following [NAOqi OS Tutorials](http://doc.aldebaran.com/2-1/dev/tools/index_opennao.html)

**Note:** For both real Nao and virtual-nao the main user is _nao_, and like any GNU/Linux system, there is a super-user _root_. By default, passwords are usernames. Therefore, changing user to _root_ using the _su_ command will request the password _root_ . e.g.

```
$ ssh nao@192.168.1.2
login: nao
password: nao
nao [0] ~ $ su
password: root
root@nao [0] ~ $
```
## 2. Preparing the external dependencies on the virtual-nao

* Install apr-1.5.2.

```
cd apr-1.5.2`
./configure --prefix=/home/nao/apr
make
make install
```
* Install apr-util-1.5.4.

```
cd ../apr-util-1.5.4
./configure --prefix=/home/nao/apr-util --with-apr=/home/nao/apr
make
make install
```
* Install apache-log4cxx-0.10.0.

```
cd ../apache-log4cxx-0.10.0

./configure --prefix=/home/nao/log4cxx --with-apr=/home/nao/apr --with-apr-util=/home/nao/apr-util
```
**Note:** The first time you install log4cxx, you must modify the following source code.

+ nano src/main/cpp/inputstreamreader.cpp and add #include <string.h>
e.g.
```
#include <log4cxx/logstring.h>
#include <log4cxx/helpers/inputstreamreader.h>
#include <log4cxx/helpers/exception.h>
#include <log4cxx/helpers/pool.h>
#include <log4cxx/helpers/bytebuffer.h>
//add the following line
#include <string.h>
```

this will fix inputstreamreader.cpp:66: error: 'memmove' was not declared in this scope
make[3]: *** [inputstreamreader.lo] error 1

+ nano src/main/cpp/socketoutputstream.cpp and add #include <string.h>
e.g.
```
#include <log4cxx/logstring.h>
#include <log4cxx/helpers/socketoutputstream.h>
#include <log4cxx/helpers/socket.h>
#include <log4cxx/helpers/bytebuffer.h>
//add the following line
#include <string.h>
```

this will fix socketoutputstream.cpp:52: error: 'memcpy' was not declared in this scope


+ nano src/examples/cpp/console.cpp and add #include <string.h>, #include <stdio.h>.

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
//add the above lines
#include <log4cxx/logger.h>
#include <log4cxx/consoleappender.h>
#include <log4cxx/simplelayout.h>
#include <log4cxx/logmanager.h>
#include <iostream>
#include <locale.h>
```
this will fix:
console.cpp: In function 'int main(int, char**)':
console.cpp:58: error：'puts' no declaration

