To connect web app to ROS, we need to install rosbridge-server
```
sudo apt-get install ros-<rosdistro>-rosbridge-server
```
and the server can be started by
```
roslaunch rosbridge_server rosbridge_websocket.launch
```