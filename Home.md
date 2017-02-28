### Project Purpose
This project was completed for EE5900: Introduction to Robotics, at Michigan Tech. The goals were as follows:

•	Finally interface with a real life Jackal robot.

•	Create a URDF model of the SICK 2XX LIDAR.

•	Integrate the SICK LIDAR and publish the scan data in a proper frame.

•	Autonomously navigate and map a floor in the EERC (8).

### Approach and Implementation

#Interfacing with the Robot

Interfacing with the real Jackals is really no different that doing so with a simulated Jackal. The only additional step on any computer that needs to recognize the Jackal as the ROS master is to set the ROS_MASTER_URI parameter to the Jackal which you are using. This is done with the remote-jackal.sh file provided by Dr. Bos. For example this is required on a laptop if you want to view the jackal in RVIZ.

#URDF Model

The addition of the LIDAR to the robot model was done by creating a new URDF file that has two links, the LIDAR mount and the LIDAR body. The geometry of the mount is defined by the .stl file used to print it and the geometry of the body was simply defined by a box with the dimensions of the LIDAR. Two joints were also needed, one to attach the LIDAR to the mount and one to attach the mount to the front_mount.

#LIDAR Integration

Integrating the LIDAR was done with the use of the sicktoolbox_wrapper. Running the node from our launch file and setting the port and baud parameters was all that was required. The default frame is called simply “laser” and by calling our LIDAR body link “laser” we avoided having to define an additional transform.

#Navigation and Mapping

To autonomously navigate the floor of the EERC we used a modified algorithm from the “Autonomous Map Building” project. This algorithm was originally developed by Derek Chopp, Akhil Kurup, and myself, James Radwill. The algorithm works quite simply. If the robot approaches an obstacle head on it will rotate until the path is free. If it approaches an obstacle on its side, it turns the other way. And if the path ahead is free it will proceed forward with a slight random angular velocity to cause a meandering effect. During the navigation of the EERC rosbag is used to log the /tf and /scan topics. This file can be played back, offline to produce a map of the floor such as the one below.

![](https://github.com/jtradwil/deepwater_bird/blob/master/map.JPG)

### Credit
The integration and development tasks were broken down as follow:

Aswin Jayaprakash: Developed and tested the bagging and mapping portion of the project.

Prithvi Kambhampati: Incorporated and modified the navigation script.

James Radwill: Developed the URDF description of the LIDAR and integrated the sicktoolbox_wrapper. Also the team leader.

The navigation script was originally developed by Derek Chopp, Akhil Kurup, and James Radwill.

### Installation and Operation
To run this project first clone this repository to one of the Michigan Tech Jackals.

`git clone https://github.com/jtradwil/deepwater_bird.git`

Copy the SICK.urdf file to /rsestudent/home.

Build the workspace and source the setup file.

Finally to launch the project roslaunch the launch the launch file.

The project will run until completion of the navigation script at which time all of the nodes will be terminated.
In the bags folder within jackal_drive package, there will be nav.bag file. Copy this to your local machine. There is a second launch file to play back the bag and make a map. Execute this in a new terminal with a local roscore. The map will be generated in the maps folder.

