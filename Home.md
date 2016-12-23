Welcome to the barrett_hand_sim_dart wiki!

This package contains code that realizes grasp learning described in article:
Seredyński, Dawid, and Wojciech Szynkiewicz. "Fast Grasp Learning for Novel Objects." Challenges in Automation, Robotics and Measurement Techniques. Springer International Publishing, 2016. 681-692.

You need:
- Ubuntu 16.04
- ROS kinetic (Robot Operating System)

and some libraries installed on your system (you can use apt-get install):
- libassimp-dev
- freeglut3

## Installation

To run the code you need to install catkin workspace first:

1. Source ROS kinetic workspace (e.g. source /opt/ros/kinetic/setup.bash)
1. Download https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/barretthand_sim_setup.sh

2. Change permission of the script, so you can execute it (e.g. chmod 755 barretthand_sim_setup.sh)

3. Run the script. It takes one arg: name of directory where the new workspace will be installed (e.g. ./barretthand_sim_setup.sh ws_bh_sim)

4. Packages should be downloaded and compiled automatically. If any error occur, install required libraries listed in the compiler err output (if any).

## Running the code
