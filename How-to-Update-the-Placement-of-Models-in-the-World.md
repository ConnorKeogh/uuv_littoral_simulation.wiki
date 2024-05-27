TODO
# Updating the placement of models

Each of the models in the file can have their positions updated with ease. This could be to lower the tide on the water level, change the orientation of boats or just adding general obstacles. To update the pose is very simple, find the relevant values between with `<pose> </pose>`. 

Note that the six numbers you will see are X Y Z ROLL PITCH YAW. 

To make the tide low
```
<include>
  <uri>model://ocean</uri>
  <pose>0 0 -0.1 0 0 0</pose>
</include>

<include>
  <uri>model://water_level</uri>
  <pose>0 0 -0.11 0 0 0</pose>
</include>
```

To make the tide high
```
<include>
  <uri>model://ocean</uri>
  <pose>0 0 0 0 0 0</pose>
</include>

<include>
  <uri>model://water_level</uri>
  <pose>0 0 -0.01 0 0 0</pose>
</include>
```

![image](https://github.com/ConnorKeogh/uuv_littoral_simulation/assets/125931151/dd919a2c-1404-4c3c-b1f5-fc90df07d71e)
