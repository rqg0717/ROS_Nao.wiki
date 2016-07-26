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
* Move non-critical /usr subdirectories to /opt e.g.
```
mkdir /opt/usr
cp -a /usr/share /opt/usr/share
rm -rf /usr/share
ln -sf /opt/usr/share /usr/share
```
# Installation

## 1. Installing system dependencies

The system dependencies required by roscore are log4cxx, netifaces, pyyaml, libpoco, apr, apr-util.
```
$ sudo emerge log4cxx netifaces pyyaml poco apr apr-util
$ sudo etc-update
$ sudo emerge --autounmask-write log4cxx netifaces pyyaml poco apr apr-util
```
If everything went well, now you can install ROS packages directly on Nao.

## 2. Installing Nao-specific ROS packages

All robotpkg packages (including ROS) are installed in /opt/openrobots. 
```
$ sudo robotpkgin install nao-robot
```

## 3. Launching ROS on Nao

You need to log out/log in to load ROS environment variables.
```
$ source ~/.bash_profile
$ roslaunch nao_bringup nao.launch

```

**Note:** error: libtinyxml.so.2 not found: simply create a symlink:
``` 
ln -s /usr/lib/libtinyxml.so /usr/lib/libtinyxml.so.2
```

# Get Started with MATLAB

*Use rosinit to initialize ROS in MATLAB and assume that you want to advertise your MATLAB's IP address to the ROS network:
```
rosinit('Nao_IP', 'NodeHost','MATLAB_IP')
```

*Use rostopic list to see available topics in the ROS network. 
```
rostopic list
```
It will list the following ROS topics:
```
/blink/cancel                       
/blink/feedback                     
/blink/goal                         
/blink/result                       
/blink/status                       
/body_pose/cancel                   
/body_pose/feedback                 
/body_pose/goal                     
/body_pose/result                   
/body_pose/status                   
/bumper                             
/cmd_pose                           
/cmd_step                           
/cmd_vel                            
/diagnostics                        
/diagnostics_agg                    
/diagnostics_toplevel_state         
/fade_rgb                           
/foot_contact                       
/imu                                
/joint_angles                       
/joint_angles_action/cancel         
/joint_angles_action/feedback       
/joint_angles_action/goal           
/joint_angles_action/result         
/joint_angles_action/status         
/joint_states                       
/joint_stiffness                    
/joint_stiffness_trajectory/cancel  
/joint_stiffness_trajectory/feedback
/joint_stiffness_trajectory/goal    
/joint_stiffness_trajectory/result  
/joint_stiffness_trajectory/status  
/joint_trajectory/cancel            
/joint_trajectory/feedback          
/joint_trajectory/goal              
/joint_trajectory/result            
/joint_trajectory/status
/nao_camera/camera_info             
/nao_camera/image_raw             
/nao_speech/parameter_descriptions  
/nao_speech/parameter_updates       
/odom                               
/rosout                             
/rosout_agg                         
/run_behavior/cancel                
/run_behavior/feedback              
/run_behavior/goal                  
/run_behavior/result                
/run_behavior/status                
/speech                             
/tactile_touch                      
/tf                                 
/tf_static                          
/word_recognized  
```

*Publish Messages
Create a publisher that sends ROS string messages to the /speech topic
```
speechpub = rospublisher('/speech', rostype.std_msgs_String);
strMsg = rosmessage(speechpub);
strMsg.Data = 'hello world';
send(speechpub, strMsg);
```

*Use rosshutdown to shut down the ROS network in MATLAB. This deletes the global node. It is recommended to use rosshutdown once you are done working with the ROS network.
```
rosshutdown
```
