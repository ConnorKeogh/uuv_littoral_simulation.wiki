# Updating the Seabed

## Creating a new mesh file

[Blender](https://www.blender.org/download/) - Download to create and edit a mesh file. See examples below:
[Helpful Instruction](https://www.youtube.com/watch?v=GNbH8Pf7nGk) for creating and editing mesh in Blender

Extract from Instruction video linked above
![image](https://github.com/ConnorKeogh/uuv_littoral_simulation/assets/125931151/778fb231-3252-417d-aac7-cb232a978b88)

Extract from completing this process myself
![image](https://github.com/ConnorKeogh/uuv_littoral_simulation/assets/125931151/fd1c0d2c-c080-48d7-a9e9-9fc4a954aa90)
![image](https://github.com/ConnorKeogh/uuv_littoral_simulation/assets/125931151/5215a9d2-3ce0-4669-954b-9af79e349d7d)

Or you can try to use a [Python script](https://github.com/uuvsimulator/uuv_simulator/wiki/Making-your-seabed-world-model) defined in another GitHub repo. See the following photo for an extract from their Wiki
![image](https://github.com/ConnorKeogh/uuv_littoral_simulation/assets/125931151/ece1ee29-8c09-438b-a5ff-3f90fbed43e1)

## Replacing the existing seabed
Once you have the new file that you are happy with, bring it across to the correct folder and replace the "seabed.stl" file. Recommendation is to archive it by renaming to "seabed_archive.stl" so that it can be referenced later if required.


`cd ~/catkin_ws/src/uuv_littoral_simulation/models/seabed/` 

![image](https://github.com/ConnorKeogh/uuv_littoral_simulation/assets/125931151/b0465cd8-1a75-4d4f-b7d6-d38ca802264a)

## Update the Gazebo Worlds
Once this is done, you may need to check the placement of other objects in the scene as it will likely have changed. 

`cd ~/catkin_ws/src/uuv_littoral_simulation/worlds/` 

`gazebo HTide_HObstacles.world` can open the model and then move the objects as you see fit. Remember to update their position in the .world files once you are happy with them. 

