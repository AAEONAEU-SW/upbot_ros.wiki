# 1. Create a robot application
1. Click on **Robot applications** and press **Create robot application**
2. Give a name (e.g. _upbot-app_) and select **ROS** and **Kinetic**
3. Add **X86_64 source file** like in simulation application:<br>
`s3://bucket-source/upbot.tar`<br>
***NOTE***: change **bucket-source** with the name of your bucket.
4. Press **Create**
# 6. Deploy your application
1. Click on **Deployments** and press **Create deployment**
2. Select **upbot-fleet** and **upbot-app**
3. If you haven't got a version just **create new**
4. Type in **package name**:<br>
`upbot_ros`<br>
and in **launch file**:<br>
`simulation.launch`<br>
5. Press **Create**
# 7. Your application is deployed
* You will see **inProgress** status
* If you go in Robots and click on **upbot** you will see percentage of deployment
# 8. Test
On UP Squared open a new terminal tab.<br>
Type:<br>
`$ rviz`<br>
RViz will open.  Add **Robot Model** and set **Fixed Frame** as **odom**.<br>
<br>
You will watch something like this:<br>
![rviz screen](https://user-images.githubusercontent.com/9216366/58652657-5cbd3880-8314-11e9-9cf5-9002bbed4159.png)<br>
<br>
Open a new terminal and type:<br>
`$ rosrun rqt_robot_steering rqt_robot_steering`<br>
Last command will open a new window with 2 cursors that allow you to move the robot.<br>
<br>
![robot_steering](https://user-images.githubusercontent.com/9216366/58652704-765e8000-8314-11e9-8eae-bfe49152877e.png)
<br>
<br> 
