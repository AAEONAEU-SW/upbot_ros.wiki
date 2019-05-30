# 1. Create a simulation application
1. Go back to [RoboMaker dashboard](https://console.aws.amazon.com/robomaker)
2. Click on **Simulation application** and press on **Create simulation application**
3. Give a name (e.g. _upbot-sim_)
4. Go to **sources** and add your source path, it should be something like:<br>
`s3://bucket-source/upbot.tar`<br>
***NOTE***: edit bucket-source with your bucket name
5. Press on **Create**

# 2. Create a Simulation Job
1. Click on **Simulation Job** and then press on **Create simulation job**
2. Choose how many **time** your simulation needs (e.g. _15minutes_)
3. Choose a **robomaker role** (e.g. _upbot-robomaker_)
4. Add a path for logs and bags, it should be something like:<br>
`s3://bucket-output`<br>
***NOTE***: edit bucket-output with your bucket name
5. Press on **Next**
6. Select **None** for robot application and confirm by pressing **Next**
7. Choose **upbot-sim** application
8. In **launch package name**, type:
`erwhi_gazebo`<br>
and in **launch file**:
`erwhi_gazebo.launch`<br>
9. Press **Next**
10. **Review** your simulation job, then press **Create**
11. Wait for green **running** label

# 3. Play with Erwhi in Gazebo
Simply:
* open **gazebo** with a double-click
![aws_gazebo_screenshot](https://user-images.githubusercontent.com/9216366/55979208-ed22b980-5c91-11e9-8cd4-c21092933211.png)
* open **rviz** with a double-click
* in rviz add **RobotModel** and **MapCloud**
* using **2D Nav Goal** the robot will reach a position
![aws_rviz_screenshot](https://user-images.githubusercontent.com/9216366/55979277-13485980-5c92-11e9-9bb4-bab9c0f08d85.png)
* to run autonomous navigation open **terminal** with a double-click and type:<br>
`$ roslaunch erwhi_navigation explore.launch`<br>