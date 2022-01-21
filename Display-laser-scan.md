In order to display any position data on the web, we need to publish `tf` to the roslibjs. There is a ROS package to to republish `tf` to roslibjs called `tf2_web_republisher` [http://wiki.ros.org/tf2_web_republisher](http://wiki.ros.org/tf2_web_republisher). It can be installed by `sudo apt-get install ros-<rosdistro>-tf2-web-republisher`. Then just execute it with 

```
rosrun tf2_web_republisher tf2_web_republisher
```
We can check whether or not the node is running.

```
pi@eru:~$ rosnode list
/agv_interface
/base_footprint_to_base_link
/base_footprint_to_imu_link
/base_link_to_laser
/ekf_localization
/interactive_marker_proxy
/laser_filter
/lino_base_node
/rosbridge_websocket
/rosio_1325_1642687962476
/rosout
/rosserial_lino
/rplidar_node
/tf2_web_republisher
```