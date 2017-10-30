# Install ROS

Follow steps from: http://wiki.ros.org/kinetic/Installation/Ubuntu


# Install YARP from sources

## Setup environment variables

Create the file /home/vizzy/.bash_env with the following text

    export YARP_ROOT=/home/vizzy/repositories/yarp
    export YARP_DIR=$YARP_ROOT/build
    export YARP_ROBOT_NAME=vizzy
    export icub_firmware_shared_DIR=/home/vizzy/repositories/icub-firmware-shared/build
    export ICUB_ROOT=/home/vizzy/repositories/icub-main
    export ICUB_DIR=$ICUB_ROOT/build
    export YARP_DATA_DIRS=$YARP_DIR/share/yarp:$ICUB_DIR/share/iCub
    export YARP_COLORED_OUTPUT=1
    export YARP_FORWARD_LOG_ENABLE=1
    export PATH=$PATH:$ICUB_DIR/bin:$YARP_DIR/bin

Invoke the file at the /home/vizzy/.bashrc script

    source ~/.bash_env


## Install dependencies

    sudo apt-get install qtbase5-dev qtdeclarative5-dev qtmultimedia5-dev \
      qtdeclarative5-qtquick2-plugin qtdeclarative5-window-plugin \
      qtdeclarative5-qtmultimedia-plugin qtdeclarative5-controls-plugin \
      qtdeclarative5-dialogs-plugin libqt5svg5

## Clone and compile

At the folder /home/vizzy/repositories

    git clone https://github.com/robotology/yarp.git
    cd yarp
    mkdir build
    cd build
    ccmake ../




# CFW board driver installation
sudo apt-get install git

git clone https://github.com/robotology/cfw002.git