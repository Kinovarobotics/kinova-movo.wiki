# Table of Contents
- [Requirements](#requirements)
- [Software Installations](#software-installations)
    - [ROS](#ros)
    - [MoveIt!](#moveit)
    - [Gazebo](#gazebo)
    - [Freenect2](#freenect2)
    - [Kinova MOVO package Install on development computer](#kinova-movo-package-install-on-development-computer)
- [Connecting to MOVO platform](#connecting-to-movo-platform)
- [Navigation in Gazebo](#navigation-in-gazebo)
    - [Installation](#installation)
    - [Testing navigation](#testing-navigation)


# Requirements

(OS and hardware): MOVO is officially supported only on Ubuntu 14.04 Trusty, x64 platform (core i5, core i7), 8GB RAM

# Software Installations

You will need to install several development packages to develop on MOVO.
Some of these are external to Kinova, and others are Kinova packages. If you experience any roadblocks with installation of Kinova packages, please report an issue here. For any issues specifically with external libraries, the support team for those libraries are probably the best bet for getting fixes. However, we are happy to answer any questions you have and offer help with any issues you have getting set up to develop with MOVO.
This section will direct you through the installation processes. 

## ROS

Install ROS: [ROS Ubuntu installation external link](http://wiki.ros.org/indigo/Installation/Ubuntu)  
following all steps in the Installation section. Perform the recommended install of ros-indigo-desktop-full, and make sure to follow the step to edit your .bashrc file, adding the ROS environment variables with source /opt/ros/indigo/setup.bash.

Install additional packages: 
`
sudo apt-get install ros-indigo-control-toolbox ros-indigo-moveit-core ros-indigo-costmap-2d ros-indigo-move-base ros-indigo-jsk-recognition ros-indigo-controller-manager ros-indigo-gazebo-ros* ros-indigo-hector* ros-indigo-rviz-imu-plugin ros-indigo-robot-pose-ekf ros-indigo-robot-localization ros-indigo-yocs-cmd-vel-mux ros-indigo-joint-* ros-indigo-grasp-planning-graspit-ros ros-indigo-jaco-graspit-sample ros-indigo-graspit-tools libsuitesparse-dev ros-indigo-costmap-converter ros-indigo-libg2o ros-indigo-eigen-conversions ros-indigo-eigen-stl-containers libeigen3-dev ros-indigo-trac-ik ros-indigo-moveit ros-indigo-ros-controllers ros-indigo-map-server ros-indigo-amcl ros-indigo-global-planner
`

Note: It is normal for the ROS installation to take a relatively long time. There are a lot of packages to install. 20-30 minutes is not unusual for this step.

## MoveIt!

Install MoveIt!: [MoveIt! installation external link](http://moveit.ros.org/install)  Follow instructions for Indigo

## Gazebo

Install Gazebo: [Gazebo installation external link](http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install)

## Freenect2

Install Freenect2:
- Create a directory Software with a sub-directory kinova.  
`mkdir -p ~/Software/kinova` . 
`cd ~/Software` .
- Get [libfreenect2](https://github.com/OpenKinect/libfreenect2). Follow the installation instructions for Linux, downloading and installing required components. Follow the instructions for Ubuntu 14.04.  
- In terms of optional components, follow the instructions to Install OpenNI2, and, if possible, install OpenCL. You do not need CUDA. Do NOT follow the steps to install CUDA. The libfreenect2 instructions will have you download the wrong NVIDIA drivers, and will cause you to waste a day trying to figure out why your computer has locked you out.
- Follow the instructions to build freenect. Replace the line 
`cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/freenect2 `
with `cmake .. -DCMAKE_INSTALL_PREFIX=~/Software/freenect2 -Dfreenect2_DIR=~/Software/freenect2/lib/cmake/freenect2`
- Once built and installed, create a symlink to link the library to cmake: 
`sudo ln -sf ~/Software/freenect2/lib/cmake/freenect2/freenect2Config.cmake /usr/share/cmake-2.8/Modules/Findfreenect2.cmake` (or cmake-3.0, be sure to check which cmake you are using first, looking in /usr/share/)
- Check to make sure your symlink worked: `ls -l /usr/share/cmake-2.8/Modules/Findfreenect2.cmake`
- Edit the file .bashc file to add the line 
`export freenect2_DIR=~/Software/freenect2/lib/cmake/freenect2/`

You might encounter the following error during the make process: 
Could not find a package configuration file provided by "Eigen3" with any of the following names:
Eigen3Config.cmake
eigen3-config.cmake

Make sure the FindEigen3.cmake file is in your cmake folder. The Eigen3 installer assumes the system uses cmake-2.8:
`sudo cp /usr/share/cmake-2.8/Modules/FindEigen3.cmake /usr/share/<cmake-your_version>/Modules/`

## Kinova MOVO package Install on development computer

Install the kinova-movo package 
- `cd ~/Software/kinova` and clone the repository: `git clone https://github.com/Kinovarobotics/kinova-movo.git`
- Create a workspace: `mkdir ~/movo_ws`
- Link the MOVO files to the workspace: `ln -s ~/Software/kinova/kinova-movo/ ~/movo_ws/src/ `
OR change the folder name: `mv ~/Software/kinova/kinova-movo/ ~/movo_ws/src`
- `cd ~/movo_ws/src`

Edit the items that are needed
- Open your `.bashrc` file and add: `source ~/movo_ws/devel/setup.bash` . 
- Re-source your .bashrc with `source ~/.bashrc`.
- Open the file `~/movo_ws/src/movo_network/movo_network_config.bash`
- If you are not working on the robot (simulation environment), then set `ROBOT_NETWORK` to be `eth0` or whatever network interface you are using.

For the real robot:
- If you are not on the master node (movo1), then change the value of `ROBOT_NETWORK` to the network interface to match the interface you are using to connect
- Uncomment the lines after “# Uncomment if movo2” if you are not compiling on the master.
- Set the values for configuration variables in movo_common/movo_config/movo_config.sh as needed
- Note: this is where you can set how many arms the robot has, the gripper type, pan tilt, etc.
- Create a ROS catkin workspace:
    - `cd ~/movo_ws/src`
    - Open your .bashrc and add: `source /opt/ros/indigo/setup.bash` . Make sure to re-source `~/.bashrc` . 
    - `catkin_init_workspace` -  this will initialize the catkin workspace, creating a top-level `CMakeLists.txt` file. NOTE: If you are using the Anaconda Python distribution, there is a known conflict with ROS that will prevent catkin from working properly.  To work around this, go into `~/.bashrc` , find a line that looks like `export PATH=/home/username/anaconda3/bin:$PATH`. Comment this line out. (Remember to re-source your .bashrc file afterwards). To use Anaconda again, simply uncomment the line.
- Build the workspace:
    - Change directory back to the root of the ROS catkin workspace, `~/movo_ws` with: `cd  ..`
    - Build the package: `catkin_make`

# Connecting to MOVO platform

- The development PC can be connected to MOVO in one of two ways:
    - As a wired connection using the RJ45 connector (Ethernet) on the HMI, or 
    - Wirelessly, via wifi (SSID: MoVoWifi password: Welcome00)
- Remote SSH onto movo: ssh movo@10.66.171.1  You will be prompted for the password; use Welcome00
- To enable tele-operation with the joystick, connect on the development computer. Open a terminal on the dev computer and type:
    - `cd ~/movo_ws`
    - `sws` # alias sws='source ./devel/setup.bash' defined in .bashrc
    - `roslaunch movo_remote_teleop movo_remote_teleop.launch`
- Enabling tele-operation with the joystick connect directly on movo. Open an ssh session on MOVO as described above, and:
    - `cd ~/movo_ws`
    - `sws` # alias sws='source ./devel/setup.bash' defined in .bashrc
    - `roslaunch movo_remote_teleop movo_remote_teleop.launch`

# Navigation in Gazebo
## Installation
1. Install the navigation stack:
    `sudo apt-get install ros-indigo-navigation`
2. Install gmapping:
     `sudo apt-get install ros-indigo-slam-gmapping`
3. **SIMULATION ONLY** Set up the odometry flag so that the robot will estimate pose using pure ROS calls and not the sensor fusion on the robot (**Note:** This is only for the simulation robot. For the real robot this should NOT be set to false)
    - Edit the movo_config.sh file: `~/movo_ws/src/movo_common/movo_config/movo_config.sh`
        - Change line 27 to false: `export MOVO_USE_PLATFORM_ODOMETRY=false`
4. Close all windows or re-source your .bashrc

### Create a map if needed (Skip if you already have one)
1. If you are in simulation, launch gazebo:  roslaunch movo_gazebo movo.launch
2. Launch the gmapping node: roslaunch movo_navigation_apps gmapping_demo.launch
Change the topic of Fixed Frame to base_link
3. Startup an rviz to see the map you're generating: 
    - `rosrun rviz rviz`
    - Add map visualizer - select topic `/map`
    - Add robotModel visualizer
4. Drive the robot around using the joystick until you have a good map of the room using the tele-op node
5. Save the map
    - `save_map simulation_room`
    - If you encounter error when saving, make sure your `save_map` function is your bashrc has the absolute path to the folder specified (e.g: `/home/username/catkin_ws/src/movo_v1/movo_common/movo_navigation/movo_navigation_apps/`...)

## Testing navigation
1. Launch gazebo: `roslaunch movo_gazebo movo.launch`
2. Run the custom rviz viewer from Stanley: `roslaunch movo_viz view_robot.launch function:=map_nav`
3. Launch autonomous navigation with the correct flags: `roslaunch movo_navigation_apps 2d_map_nav_demo.launch map_file:=simulation_room sim:=true`
4. Give a 2d pose estimate using RVIZ (the screen that you just launched will prompt you to do so). The robot will localize by driving in a circle
5. Send the robot to a place in the world using 2D Nav Points in RVIZ and watch your robot drive around!









