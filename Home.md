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

2. Download https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/barretthand_sim_setup.sh

3. Change permission of the script, so you can execute it (e.g. chmod 755 barretthand_sim_setup.sh)

4. Run the script. It takes one arg: name of directory where the new workspace will be installed (e.g. ./barretthand_sim_setup.sh ws_bh_sim)

4. Packages should be downloaded and compiled automatically. If any error occur, install required libraries listed in the compiler err output (if any).

## Running the code

You need to source the workspace in every terminal (e.g. source [workspace_top_dir]/sim/devel/setup.bash).

1. Run roscore

2. Load Barretthand urdf model into ROS parameter server: roslaunch barrett_hand_defs upload_robot.launch

3. Run robot state publisher: rosrun robot_state_publisher robot_state_publisher

4. In another terminal run ROS rviz: rosrun rviz rviz

5. In rviz add RobotModel for visualization

6. Generate grasp model (grasp learning): rosrun barrett_hand_sim_dart gen_models.sh

7. Generate object models (for novel objects): rosrun barrett_hand_sim_dart gen_om.sh

8. Generate query densities (transfer learned grasps to novel objects): rosrun barrett_hand_sim_dart gen_qd.sh

9. Run simulation experiments: rosrun barrett_hand_sim_dart exp.sh

You should also add some visual markers (click "add"->"by topic") to see the models of objects.



