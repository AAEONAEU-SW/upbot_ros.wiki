## 1. Install Ubuntu 16.04
Follow this guide: [official UP guide for Ubuntu installation](https://wiki.up-community.org/Ubuntu#Ubuntu_16.04_installation_and_configuration)
## 2. Install UPboard kernel
Follow this guide: [official UP guide for UPboard kernel installation](https://wiki.up-community.org/Ubuntu#Install_Ubuntu_kernel_4.15.0_for_UP_from_PPA_on_Ubuntu_16.04)
## 3. Install UPboard extras
Follow this guide: [official UP guide for UPboard extras installation](https://wiki.up-community.org/Ubuntu#Enable_the_HAT_functionality_from_userspace)
## 4. Install ROS Kinetic Kame
Follow this guide: [official ROS Kinetic Kame installation](http://wiki.ros.org/kinetic/Installation/Ubuntu)
<br>
Then:<br>
`$ mkdir -p ~/catkin_ws/src`<br>
`$ cd ..`<br>
`$ catkin_make`<br>
`$ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`<br>
`$ source ~/.bashrc`<br>

## 5. Install Realsense SDK
## 6. Test Realsense with ROS
## 7. Install OpenVINO
## 8. Test OpenVINO with ROS