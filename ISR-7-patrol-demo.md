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

1. 
```
roslaunch vizzy_launch vizzy_real.launch
```
2. 
```
roslaunch vizzy_navigation vizzy_real.launch
```
on a third terminal connected to vizzy-desktop (though *ssh* or *mosh*):




or, if you want to use a map called *my_map* you run this (check the [Creating a map tutorial](https://github.com/vislab-tecnico-lisboa/vizzy/wiki/Creating-a-map) to learn how to create maps):

```
roslaunch vizzy_speech_servers fullWozSystem.launch map_file:=my_map.yaml obstacles_map_file:=my_map_obst.yaml
```






roslaunch vizzy_behavior_trees behavior_tree.launch tree:=patrol_and_charging loop_rate:=1.0