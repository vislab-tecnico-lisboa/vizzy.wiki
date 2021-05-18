* Required [YARP applications](https://github.com/vislab-tecnico-lisboa/vizzy/wiki/How-to-start-Vizzy-up#yarp) (right click on each Module and hit *run*):
  * On Entities -> Application -> Vizzy_Startup_with_ROS (double click to open window):
    * yarprobotinterface (**the robot will move to calibrate!**)
    * yarpidl_rosmsg
    * vizzyUpperBodyJoints
    * vizzy_iKinGazeCtrl
    * fixationPointStatusBridge
    * fixationPointActionBridge


![YARP modules](images/base_demo_yarp.gif)


Open 4 terminals connected to vizzy-desktop (though *ssh* or *mosh* or using *tmux* to be able to detach):

1. Terminal 1:
```
roslaunch vizzy_launch vizzy_real.launch
```
2. Terminal 2:
```
rosrun vizzy_navigation random_movement.py
```
3. Terminal 3:
```
roslaunch vizzy_navigation docking_action_server.launch
```
3. Terminal 4:
```
roslaunch vizzy_behavior_trees behavior_tree.launch tree:=patrol_and_charging loop_rate:=1.0
```
