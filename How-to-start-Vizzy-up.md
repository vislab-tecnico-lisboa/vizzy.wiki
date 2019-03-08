# Power sources and emergency buttons

* __Main battery__. This battery has an adaptor (Kokan) that is plugged to the electric plug on one side and the battery plug on the other side. Connect it to the only free plug that is on the back of the robot, and then turn on the adaptor. Wait for  5 seconds while some lights blink. After that, if a red light is continuously on, the battery is charging. If a light is green, the battery is charged. Important: Do not leave the adaptor on after the battery is charged, because it will not charge anymore. Leave the adaptor off for a while and then turn it back on.

* __Segway RMP 50__. To charge the battery, plug the cable to the electric plug on one side and the three hole plug to the Segway. There are two lights next to the plug, the important one is the rightmost one. If the plug on the segway side is connected properly and the battery is charging, the red light should turn on. If the battery is charged, the light turns off during 5 minutes. If the light is red, means that is still charging. If you hear a beep every second, the battery is low and you have to plug it for charging, otherwise at some point it will beep almost continuously and will shut down.

* __Control/Power Boards and motors__. There is an emergency button (See picture below) that switches off the power to the motors and control boards. It is a red button in a yellow box. Push the button to interrupt the power supply. To resume the power supply, turn the button until is lifted up a little.

[[images/1 20160720_164523.jpg]]

# Connections overview

* __Battery to power source__. There is one cable that connects the battery to the power source. The cable is divided in two and connected by a plug similar to the main battery charging. This plug is usually connected, so most of time you should not need to touch it. But in case the main battery is totally uncharged, unplug that connector and plug the adaptor directly to the battery during 5 minutes.

* __CAN communication board to control boards and power boards__. This communication board has two important lights: One on the connection side, where there are four gray cables connected. This orange light turns on when the pc turns on and indicates that everything booted up properly. The second light is located in the middle of the board, between the board and the hard disk. If that light is blinking and the motors are off, it means that there should be a problem with the communication. In this case run the canLoader (which will be explained in the troubleshooting section.

* Motors to Power/Control Boards

# Turning PC, Segway, control boards and motors on.

There are two switches next to the waist of Vizzy. The switches are labelled as “Power” and “Boards”. The “Power” one is the main switch, which provides battery power to the pc and power boards of motor control (See picture below) [[images/2 20160720_164434.jpg]]. The PC (vizzy-desktop) must be turned on by pushing power button on the motherboard, which is next to the error digital display of the motherboard, at the left side of the RESET button (See picture below) [[images/3 20160721_112156.jpg]]. The switch closer to the motor (“Boards”) turns on the power and control boards of the motors. The segway has two buttons, a yellow button with a thunder and a green button. Push first the green button on and then the yellow one. [[images/4a 20160720_164718.jpg]] [[images/4b 20160720_164739.jpg]] [[images/4c 20160720_164750.jpg]] The sequence is illustrated in the above picture.

# Laptop configuration (vislab-PORTEGE-R930).

After turning on the laptop, select the Ubuntu option in the boot loader. Then, login with user vizzy and the corresponding password. In order to connect remotely to the PC (vizzy-desktop), find the wireless Access Point Vizzy_ap and connect to it. The IP addresses are:

```
10.10.1.90	Access Point (Vizzy 5G)
10.10.1.80	vizzy-desktop
10.10.1.53	vislab-PORTEGE-R930 (The new laptot's name is vizzy-laptop)
```

In case something is not working, the connection to the Access Point may be the problem. There is also the option of connecting the laptop to the Access Point with Ethernet cable, which is very useful if you want to debug code and run GUI software such as yarpmmotorgui and yarplogger. To do this, just plug the Ethernet cable from the laptop to the router and select the connection “Ethernet 10.10.1.53” (TBD on the new laptop)

# Vizzy's PC (vizzy-desktop) network configuration.

## ISR network configuration
The Access Point (AP, named Vizzy_5G) does not provide internet access to vizzy-desktop. So if you want to access the internet (usually just for commits and pulls), you need to connect the purple ethernet cable underneath the table where Vizzy usually is, and plug it to the router, which allows to connect to the 10.10.1.X network (visnet). In order to check the wired connection, ping to 10.10.1.80. The default connection is through the AP and to set it up you just need to plug the short purple cable between the AP and the ethernet plug of vizzy-desktop. If any of the connections does not work  just unplug the ethernet cable and wait for 30 seconds, and then connect it again. The gateway (10.10.1.254) needs to be set properly.

## Outside ISR network configuration using Vodafone modem
The difference to the above connection, is just to delete the gateway from the Vizzy5G connection using the command ```sudo nm-connection-editor```, and plug the Vodafone wifi modem to one of the USB ports. You may need to unplug and plug again the network cable on vizzy-desktop.


# Running software

* icub-cluster.py (at laptop), graphical interface for running yarpserver and yarprun remotely. The command to be run in a terminal is as follows:
```
icub-cluster.py vizzy-cluster-at-vizzy-laptop.xml
```
Then, click on More, click on the “vizzy-desktop” checkbox and type `roscore` in the framebox. Execute the command and close the small window.
Finally, click on the ros checkbox and run `yarpserver (Run)` and `yarp run (Run selected)` on vizzy’s laptop. Please verify that all the gray boxes have a green checkbox in them.

* yarpmanager (at laptop), graphical interface for running YARP modules
```
yarpmanager --from robots/vizzy/ymanager.ini
```
An example of the GUI after issuing the command is in the Figure below. [[images/5 yarpmanager0.png]] You can see several folders in the Entities box. The only one you will use is the Applications one.
After selecting the Applications folder, several Applications will show up. The current files in the vislab-PORTEGE-R930 laptop will display as follows [[images/6 yarpmanagerOne.png]]
According to the demo, you will select some of the Applications displayed. A list of current demos and required applications is shown in the next section.

* yarpmotorgui (at vizzy-desktop), graphical interface for controlling the torso, head and arm motors
```
yarpmotorgui --robot vizzy --context vizzyRobotMotorGui --from vizzy_robot_motor_gui.ini
```

# Running ROS demos.

The desired procedure is to have just one launcher that starts all the needed nodes for the demo (usually this should be done at vizzy-desktop, to avoid as much as possible sending lots of data through the wireless). Currently we have the navigation and the pedestrian follower (mentioned in Section 6.b). As mentioned in Section 7, in addition to the roslaunch demo you need to run: (i) icub-cluster and (ii) yarpmanager application Vizzy_Startup_with_ROS. Then issue the following commands in a terminal:

```
  simpleClient --robot vizzy --part left_shoulder_arm
  set poss (0 0 0 0 0 0 0 0)
  quit

  simpleClient --robot vizzy --part right_shoulder_arm
  set poss (0 0 0 0 0 0 0 0)
  quit
```

The above commands move the arms to a rest position for navigation. 

* roslaunch (at vizzy-desktop), that starts the Segway RMP 50 driver and controller, laser, cameras in ROS, URDF spawner and other ROS modules for different demos. Our rule of thumb is to have one launcher file for each demo. Before running this, verify that the Segway is charged and on.
If you want to __run the navigation__ that interacts with rViz markers at the seventh floor of ISR, run:
```
roslaunch vizzy_demos pedestrian_following_real.launch
```
If you want to __run the same launcher, but using a different map__, just add the map_file parameter. For the above example would be:
```
roslaunch vizzy_demos pedestrian_following_real.launch  map_file:=empty.yaml
```
If you want to __run the person detection and tracking only__ (the robot does not follow the person using the segway), run:
```
roslaunch vizzy_demos pedestrian_following_real.launch map_file:=empty.yaml follower:=false
```
If you are going to __run only the ball tracker__, the roslaunch command is:
```
roslaunch vizzy_demos follower_and_gestures_real.launch
```
In the case above, the robot is not going to detect people and the ROS camera driver of the dragonfly cameras is not executed.
**Important**: For any of the above demos you still need to start the motors (yarpmanager Application Vizzy_Startup_with_ROS explained in Section 7)

## Visualization
Finally, for visualization purposes, execute rviz:
```
rosrun rviz rviz
```
Then select the visualization file (.rviz) set for the navigation/person follower demo.

# Running the ball tracker and grasping demo (YARP demo - currently not working)

The ball tracking and grasping requires three yarpmanager applications:
* Vizzy_Startup_with_ROS
* Left_Eye_Camera_320x240_for_ball_tracking
* Ball_Tracking_and_Grasping_for_Vizzy_with_ROS_visual_@_vislab-PORTEGE-R930_both_arms
* Visualization in rViz.
The applications are listed in the execution order, that must be followed.
As the name suggests, the first one to double click with the left button of the mouse is Vizzy_Startup_with_ROS. After selecting it with the mouse, you should see the image as follows:
[[images/7 yarmanager_VizzyStartUpWithRos.png]]
You can see several modules on the right side box. The buttons on the top allow you to (from right to left): Help, kill, stop, disconnect, connect, run and refresh. If you push any of those buttons, the corresponding action will be executed on all the modules of the selected application.
In the case of Vizzy_Startup_with_ROS, it is better not to run all the modules because of some dependencies that are not implemented yet. Thus, you have to select groups of modules with the mouse or the keyboard, then click the mouse-right-button and select the action. In the figure below [[images/8 yarpmanager_selectedApplications.png]] you can see an example of some selected modules
**Running all modules of Vizzy_Startup_with_ROS**: The order of the groups is as follows:
1. robotInterface. Confirm that the power button of the power/control boards is on. After execution, Vizzy should have the head pointing straight forward and the eyes gazing at a very far point (Version and vergence 0). The arms should be symmetric, having the shoulder flexion a bit up (20deg) and the elbow flexion around 40 deg. Please wait until the calibration procedure is finished (i.e. no motor is moving anymore) [[images/9a IMG_20160312_004252.jpg]] [[images/9b IMG_20160312_004311.jpg]]

Pictures that show Vizzy’s pose after running successfully yarprobotinterface
2. yarpidl_rosmsg. Run them and wait for around 1 sec.
3. vizzyUpperBodyJoints. Run them and wait for around 2 secs.
4. cartesian* modules. Run them and wait for around 5 secs. (This one is not necessary for the following persons demo, just for the ball tracking and grasping)
5. vizzy_iKinGazeCtrl, fixationPointStatusBridge and fixationPointActionBridge. Run them and wait for around 5 secs.
Note that you just need to run the modules (no connections needed)

**Running all the modules of Left_Eye_Camera_320x240_for_ball_tracking**: No groups here needed. Just push the run button and then the connect button.

**Running all the modules of Ball_Tracking_and_Grasping_for_Vizzy_with_ROS_visual_@_vislab-PORTEGE-R930_both_arms**: No groups here needed. Just push the run button, wait for around 10 secs and then push the connect button. Now if you place the red ball in front of Vizzy’s left camera, the robot should aim at grasping the ball if reachable.

**Running visualization in rViz**: This will help you to debug, so it is strongly recommended to run. In a terminal at the laptop, type:
```
rosrun rviz rviz
```
Then select the visualization file (.rviz) set for the ball tracker demo.

# Troubleshooting
* Low battery/battery does not charge
* Segway does not turn on
* Control boards firmware initialization. Run canLoader
* Torn power/control cable
* Fingers are not at home position before the robot is shutdown (either normally or due to a trouble). You need to start the yarprobotinterface program with a configuration file that allows to move the fingers on negative encoder values. Issue the command `yarprobotinterface --from yarprobotinterfacecalibfingers.ini`, then open the motor control GUI yarpmotorgui by `yarpmotorgui --robot vizzy --context vizzyRobotMotorGui --from vizzy_robot_motor_gui.ini` and move the finger to the correct home position. Remember to do a power off/power on cycle on the controlboards to reset the encoders.
* Vizzy-desktop does not boot up properly. There are two known problems:
    * The battery of the motherboard is discharged and the motherboard displays an error related with NVRAM settings before shuts down. Check the error in the [error code file](files/Vizzy_motherboard_error_codes.pdf "Motherboad errors PDF"). If it is an NVRAM error, change the motherboard battery and restart the computer.
    * After rebooting the disk several times on linux, there is a regular checkdisk that needs user intervention by pushing the key "S" to skip the check. Thus, you need to plug a keyboard before booting vizzy-desktop and wait for around 1 minute and then press the "S" key.
* If the clocks on vizzy-desktop and a networked device (vizzy-laptop for instance) are not synchronized tf's throw an exception (extrapolation into the future/past). The most successful setup until now, has Vizzy's laptop as an ntp server for Vizzy. To do that follow the following steps:
  1. Install ntpdate on Vizzy and on the laptop: `sudo apt install ntpdate && sudo apt install ntp`
  2. Edit the configuration file on laptop: `sudo vim /etc/ntp.conf` and on the last lines of the file add:
    ```bash
    # Allow LAN machines to synchronize with this ntp server
    restrict 10.10.1.80 mask 255.255.255.0 nomodify notrap
    ```
  3. Edit the configuration file on Vizzy: `sudo vim /etc/ntp.conf` and add the following server bellow the list of servers on `# Specify one or more NTP servers.`:
    ```bash
    pool 10.10.1.82 iburst
    ```
  4. Check the clock delay between vizzy-laptop and vizzy-desktop. On vizzy-desktop execute:
         `ntpdate -q 10.10.1.82`
      The output should be something like `server 10.10.1.80, stratum 3, offset -0.001962, delay 0.02850`
      If the offset is greater than 1ms, you should synchronize the clock with the following commands on vizzy-desktop:
      `sudo service ntp stop`
      `ntpdate -q 10.10.1.82`
      `sudo service ntp start`

      It might take several trials to succeed. 
