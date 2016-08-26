# Overview
The naoqi_driver module is a NAOqi module that also acts as a ROS node. It bridges with ROS, and publishes several sensor data as well as the robot position.


# Before starting
Make sure your ROS is installed properly.

## Making enough system space 

* Create directories "/home/opt/portage" and "/home/opt/tmp".
* Edit "/usr/share/portage/config/make.globals" and replace "/usr/portage" with "/home/opt/portage", replace "/var/tmp" with "/home/opt/tmp".
```
nano /usr/share/portage/config/make.globals
```
* Move non-critical /usr subdirectories to /opt e.g.
```
mkdir -p /home/opt/usr
cp -a /usr/share /home/opt/usr/share
rm -rf /usr/share
ln -sf /home/opt/usr/share /usr/share
```

## Updating Portage Tree

Upgrade portage to support EAPI 4 at least and then sync the Portage tree using the mirrors by fetching the latest differences.
```
emerge --sync
emerge -u portage
```
* Upgrade CMake to cmake-2.8.12.2-r1 or up. Download and build CMake from source [here](https://cmake.org/download/)
```
wget https://cmake.org/files/v3.6/cmake-3.6.1.tar.gz
tar xzvf cmake-3.6.1.tar.gz
cd cmake-3.6.1
./bootstrap --prefix=/usr
make
make install
```

## Upgrading qibuild

The naoqi driver module is made to be compiled with qibuild so you first need to install or upgrade it to the date.
```
pip install --upgrade qibuild
```

# Installation

## 1. Compiling from source
Set up environment and start using qibuild
```
mkdir ~/qibuild_ws
cd ~/qibuild_ws
qibuild init
```
When qibuild compiles, it will only look for dependencies within a toolchain. By default, qitoolchain does not come with ROS packages. 
```
cd ~/qibuild_ws
qitoolchain create ros_nao
qibuild add-config ros_nao -t ros_nao
git clone https://github.com/ros-naoqi/ros-toolchain.git
./ros-toolchain/update_toolchain.sh local_ros ros_nao
```
Download the dependencies.
```
cd ~/qibuild_ws
qisrc add https://github.com/aldebaran/gtest.git
qisrc add https://github.com/aldebaran/libqiprobes.git
qisrc add https://github.com/aldebaran/libqicore.git
qisrc add https://github.com/aldebaran/libqi.git
```
Download source and compile it.
```
cd ~/qibuild_ws
qisrc add https://github.com/ros-naoqi/naoqi_driver.git
cd ./ros-naoqi/naoqi_driver
pip install --upgrade empy
pip install --upgrade nose
source ~/.bash_profile
qibuild configure -c ros_nao
qibuild make -c ros_nao
```
Once compilation is over, the resulting binary will be in ~/qibuild_ws/naoqi_driver/build-ros_nao/sdk/bin/naoqi_driver_node

## 2. Copying compiled files onto the real Nao
Using WinSCP or ssh, copy the folder to Nao.
```
$ scp -r ~/qibuild_ws/naoqi_driver/build-ros_nao/sdk/bin/naoqi_driver_node nao@192.168.1.2:/home/nao/ros
```

## 3. Launching ROS on Nao
```
$ roslaunch naoqi_driver naoqi_driver.launch nao_ip:=192.168.1.2 roscore_ip:=192.168.1.11 network_interface:=wlan0
```
The roscore IP is the IP of Matlab. The parameter network_interface specifies the network interface the bridge is connected. By default, this is set to eth0. Changing this becomes important to establish a correct network connection between Nao and Matlab, when you are connected via a different network device, such as wlan0 or vpn0 etc. 