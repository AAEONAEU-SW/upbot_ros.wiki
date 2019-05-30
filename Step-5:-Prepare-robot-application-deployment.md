# 1. Create UPbot robot in RoboMaker
1. Go to [RoboMaker console](https://console.aws.amazon.com/robomaker) and check that you are on **right region**
2. Click on **Robots** and then press on **Create robot**
3. Give a **name** (e.g. _upbot-robot_), choose **X86_64** as architecture.
4. Choose **create new** as greengrass group and choose your **IAM role** (e.g. _upbot-robomaker-greengrass_)
5. Press **Create**
6. Press on **Download** to save greengrass configurations and a file will be downloaded (e.g. _upbot-robot-setup.zip_)
7. Click on **Download** referencing **x86_64 Amazon Linux**, a file called ***greengrass-linux-x86_64-***_version_***.tar.gz*** is downloaded

# 2. Setup your hardware
1. Attach your **up squared** to a monitor, internet connection, keyboard and mouse, then proceed.
2. Use a USB pendrive and connect to your UP Squared and **copy** files in **Downloads folder**.
***NOTE***: If you made previews steps on UP Squared you would have got files in **Downloads folder** 
3. **Uncompress** files on UP Squared
4. Open a **terminal** and type:<br>
`$ sudo mv ~/Downloads/greengrass /`<br>
5. Copy files from folder _upbot-robot-setup/certs_ into **/greengrass/certs**
6. Using terminal type:<br>
`$ cd /greengrass/certs`<br>
`$ sudo wget -O root.ca.pem https://www.amazontrust.com/repository/AmazonRootCA1.pem`<br>
last command download a file called **root.ca.pem**, you can check if this file is not empty by typing:<br>
`$ cat root.ca.pem`
7. Create a gcc_user on your UP Squared, so open **terminal**:<br>
`$ sudo adduser --system ggc_user`<br>
`$ sudo addgroup --system ggc_group`<br>
`$ sudo usermod -a -G dialout ggc_user`<br>
`$ sudo usermod -a -G leds ggc_user`<br>
`$ sudo usermod -a -G video ggc_user`
8. Create **udev rules**:<br>
`$ cd /etc/udev/rules.d`<br>
then:<br>
`$ sudo nano 50-myusb.rules`<br>
and write:<br>
`KERNEL=="ttyUSB[0-9]*",MODE="0666"`<br>
`KERNEL=="ttyACM[0-9]*",MODE="0666"`<br>
**save** and **close** nano (_CTRL+X_ and _Y+ENTER_)<br>
9. Change **leds** permissions:<br>
`$ sudo chmod 666 /sys/class/leds/upboard\:blue\:/brightness`<br>
`$ sudo chmod 666 /sys/class/leds/upboard\:yellow\:/brightness`<br>
`$ sudo chmod 666 /sys/class/leds/upboard\:green\:/brightness`<br>
`$ sudo chmod 666 /sys/class/leds/upboard\:red\:/brightness`<br>
10. **Reboot**:<br>
`$ sudo reboot`

# 3. Start Greengrass
1. When your UP Squared is turned on, open **terminal**:<br>
`$ cd /greengrass/ggc/core`<br>
`$ sudo ./greengrassd start`<br>
***NOTE***: if an error occur you can use [greengrass checker](https://github.com/aws-samples/aws-greengrass-samples)
2. Now you UP Squared is connected to AWS Greengrass.

# 4. Create a fleet
1. Go back on [AWS RoboMaker](https://console.aws.amazon.com/robomaker) also on another device and check if your **region** is right.
2. Click on **Fleets** and press on **Create fleet**
3. Give a name (e.g. _upbot-fleet_) and press **Create**
4. Scroll down and press on **Register new**, check **upbot-robot** and press **Register robot**