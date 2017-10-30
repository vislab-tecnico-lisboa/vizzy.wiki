# Install ROS

Follow steps from: http://wiki.ros.org/kinetic/Installation/Ubuntu


# Install YARP from sources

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