# Setup Instruction Manual
## Special Mention
Not all of the models included within this have been created by myself. Most items have details within the folder for where they come from and for those that do not, please see the [Gazebo Library](https://app.gazebosim.org/Cole/fuel/models/Sunken%20Ship).


## Pre-Requisites

Ensure you have the following downloaded: 

1. [Ubuntu 20.04](https://releases.ubuntu.com/focal/)
2. [ROS Noetic](https://wiki.ros.org/noetic/Installation/Ubuntu)
3. [Gazebo-11](https://classic.gazebosim.org/)

## Setup

Ensure that the ROS Noetic setup has been completed and that you have a catkin workspace within your folder structure. If not, use the below commands to get it.
``` 
cd ~/home
mkdir catkin_ws
cd catkin_ws/
mkdir catkin_ws/src
```
Then clone the repository into the catkin_ws/src folder
```
cd ~/catkin_ws/src
git clone https://github.com/ConnorKeogh/uuv_littoral_simulation
cd catkin_ws/
catkin_make
```
You will need to make sure that the Gazebo models can be found when using your world files. To do this, you will need to add the following to your bashrc file, which can be accessed using `gedit ~/.bashrc`. 

```bash
source /usr/share/gazebo-11/setup.sh
source /opt/ros/noetic/setup.bash
source $HOME/catkin_ws/devel/setup.bash

export GAZEBO_PREFIX=$HOME/catkin_ws/install
export GAZEBO_RESOURCE_PATH=${GAZEBO_PREFIX}/share/gazebo-11:${GAZEBO_RESOURCE_PATH}
export GAZEBO_MODEL_PATH=${GAZEBO_PREFIX}/share/gazebo-11/models:${GAZEBO_MODEL_PATH}
export GAZEBO_PLUGIN_PATH=${GAZEBO_PREFIX}/lib:${GAZEBO_PREFIX}/lib/x86_64-linux-gnu:${GAZEBO_PLUGIN_PATH}
export GAZEBO_MODEL_PATH=$HOME/catkin_ws/src/uuv_littoral_simulation/models:$GAZEBO_MODEL_PATH
```
Once this is saved and closed, ensure to source the bashrc file using `source ~/.bashrc`. 

## Opening A World File 
Now you can open some of the files to use. You can either go through Gazebo if you want to alter to model for your own purpose. 

There are six different worlds created, with ranging tides (Low, High) and obstacles (No, Low, High). 
`cd ~/catkin_ws/src/uuv_littoral_simulation/worlds`

`gazebo HTide_HObstacle.world` High tide and high obstacles

`gazebo HTide_LObstacle.world` High tide and low obstacles

`gazebo HTide_NObstacle.world` High tide and no obstacles

`gazebo LTide_HObstacle.world` Low tide and high obstacles

`gazebo LTide_LObstacle.world` Low tide and low obstacles

`gazebo LTide_NObstacle.world` Low tide and no obstacles


Or you can use the roslaunch function 

`roslaunch uuv_littoral_simulation HTide_HObstacle.launch`

`roslaunch uuv_littoral_simulation HTide_LObstacle.launch`

`roslaunch uuv_littoral_simulation HTide_NObstacle.launch`

`roslaunch uuv_littoral_simulation LTide_HObstacle.launch`

`roslaunch uuv_littoral_simulation LTide_LObstacle.launch`

`roslaunch uuv_littoral_simulation LTide_NObstacle.launch`

