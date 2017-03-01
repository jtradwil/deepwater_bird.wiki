# Project Purpose
This project was completed for EE5900: Introduction to Robotics, at Michigan Tech. The goals were as follows:

•	Finally interface with a real life Jackal robot.

•	Create a URDF model of the SICK 2XX LIDAR.

•	Integrate the SICK LIDAR and publish the scan data in a proper frame.

•	Autonomously navigate and map a floor in the EERC (8).

# Approach and Implementation

###Interfacing with the Robot

Interfacing with the real Jackals is really no different that doing so with a simulated Jackal. The only additional step on any computer that needs to recognize the Jackal as the ROS master is to set the ROS_MASTER_URI parameter to the Jackal which you are using. This is done with the remote-jackal.sh file provided by Dr. Bos. For example this is required on a laptop if you want to view the jackal in RVIZ.

###URDF Model

The addition of the LIDAR to the robot model was done by creating a new URDF file that has two links, the LIDAR mount and the LIDAR body. The geometry of the mount is defined by the .stl file used to print it and the geometry of the body was simply defined by a box with the dimensions of the LIDAR. Two joints were also needed, one to attach the LIDAR to the mount and one to attach the mount to the front_mount.

###LIDAR Integration

Integrating the LIDAR was done with the use of the sicktoolbox_wrapper. Running the node from our launch file and setting the port and baud parameters was all that was required. The default frame is called simply “laser” and by calling our LIDAR body link “laser” we avoided having to define an additional transform.

###Navigation and Mapping

To autonomously navigate the floor of the EERC we used a modified algorithm from the “Perception: Map Building” project. This algorithm was originally developed by Derek Chopp, Akhil Kurup, and myself, James Radwill. The algorithm works quite simply. If the robot approaches an obstacle head on it will rotate until the path is free. If it approaches an obstacle on its side, it turns the other way. And if the path ahead is free it will proceed forward with a slight random angular velocity to cause a meandering effect. During the navigation of the EERC rosbag is used to log the /tf and /scan topics. This file can be played back, offline to produce a map of the floor such as the one below.

![](https://github.com/jtradwil/deepwater_bird/blob/master/map.JPG)

# Credit and Contributions
The integration and development tasks were broken down as follow:

Aswin Jayaprakash: Developed and tested the bagging and mapping portion of the project.

Prithvi Kambhampati: Incorporated and modified the navigation script.

James Radwill (Team Leader): Developed the URDF description of the LIDAR, integrated the sicktoolbox_wrapper, and documented the project.

The navigation script was originally developed by Derek Chopp, Akhil Kurup, and James Radwill.

# Installation and Operation
Add the following lines to etc/hosts on the development workstation. These define the static IPs of the jackals to which you have to connect to.

    # MTU Clearpath Jackals
    141.219.120.40 jackal1
    141.219.120.43 jackal2
    141.219.120.41 jackal3
    141.219.120.42 jackal4
    141.219.120.44 jackal5

Once added, you can SSH into the robot using the command

`ssh rsestudent@jackalx`

Where x is the jackal ID number

Clone the project repository into the jackal you just connected to

`git clone https://github.com/jtradwil/deepwater_bird.git`

Copy the SICK.urdf file to /rsestudent/home.

`cp <your directory>/deepwater_bird/lab_five_ws/src/jackal_drive/SICK.urdf /rsestudent/home`

The jackal will need to be restarted at this point in order to use the URDF file. You will need to ssh into it again to proceed.

Start a screen, build the workspace and source the setup file.

`screen`

`cd <your directory>/deepwater_bird/lab_five_ws`

`catkin_make`

`source ./devel/setup.bash`

Finally to launch the project roslaunch the launch file.

`roslaunch jackal_drive lab_five.launch`

If you want to view the Jackal in RVIZ on a local machine you will have to clone the repository, build the package, and source the setup file in a similar fashion as described above. Additionally, you will need to source the remote-jackal.sh file. This is located at `deepwater_bird/lab_five` and is configured for the course's vmware image. After all this you can simply launch RVIZ.

`roslaunch jackal_viz view_robot.launch`

The project will run until completion of the navigation script, which is currently configured for 10 minutes.

In the bags folder within jackal_drive package, there will be nav.bag file. Copy this to your local machine in the same location within the project directory. There is a second launch file to play back the bag and make a map. Execute this in a new terminal, so that it doesn't attempt to use the jackal as the ROS master.

`roslaunch jackal_drive lab_five_replay.launch`

The map will be generated in the maps folder in the jackal_drive package.

