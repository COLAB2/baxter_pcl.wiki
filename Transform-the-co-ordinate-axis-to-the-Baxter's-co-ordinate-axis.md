`$ rosrun tf static_transform_publisher <x> <y> <z> <qx> <qy> <qz> <qw> <parent frame> /camera_link 50`

      <x> – x distance of 3d camera from the <parent frame>
      <y> -  y distance of 3d camera from the <parent frame>
      <z>  - z distance of 3d camera from the <parent frame>
      <qx> - rotation of 3d camera around x – axis from the <parent frame>
      <qy> - rotation of 3d camera around y – axis from the <parent frame>
      <qz> - rotation of 3d camera around z -axis from the <parent frame>

# How to find x,y,z?

Terminal window 1: Run openni2

 `$ cd ros_ws` 

 `$ ./baxter.sh` 

 `$ roslaunch openni2_launch openni2.launch`

Terminal window 2:  Key in some default values to specify the location of camera w.r.t Baxter

 `$ cd ros_ws` 

 `$ ./baxter.sh` 

 `$ rosrun tf static_transform_publisher 1 0 0 .1 0 0 0 /torso /camera_link 50` 

Terminal window 3: Run rviz visualizer

 `$ cd ros_ws` 

 `$ rosrun rviz rviz` 

A GUI window appears as shown in the figure below 

![Rviz GUI Window](https://github.com/mclumd/baxter_pcl/blob/master/images/gui.png)

1. From the displays panel in the top left, in the global options change the fixed frame to “torso”
2. click on add button and select the “RobotModel” option  from the selectable,
3. similarly click on “TF” from the selectable
4. Expand the TF from the display panel and deselect “show names” and “show Axes” options.

![Transformation Image](https://github.com/mclumd/baxter_pcl/blob/master/images/transform.png)


 






