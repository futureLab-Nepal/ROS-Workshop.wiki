Welcome to the ROS-Workshop wiki!

# System Installation


Install Ubuntu 18.04 LTS for installation of ROS melodic

## Setup your sources.list
`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`

## Setup your keys
`sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654`

## Installation
`sudo apt update`

## Desktop Full Install
`sudo apt install ros-melodic-desktop-full`

## Initialize rosdep
`sudo rosdep init
rosdep update`

## Environment setup
`echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc`

## Install dependencies for building packages
`sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential`

## Install terminator for multi window terminal
`sudo apt get install terminator`

This will complete the installation of ROS.

Next install the packages for running the simulation of turtlebot3 in ROS.


