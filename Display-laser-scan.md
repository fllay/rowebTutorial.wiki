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

Once `/tf2_web_republisher` node is running, we can start to show laser scan point cloud on our web app. First we need to put where the scan data display in the page using 

```
<div id="map3d" class="col-8">
```

We can just place this above all buttons.

```
  <body>
    <h1>Simple ROS User Interface</h1>
    <p>Connection status: <span id="status"></span></p>
    <p>Last /txt_msg received: <span id="msg"></span></p>
    <div id="map3d" class="col-8"></div>
    <button onclick="moveup()">UP</button>
    <button onclick="movedown()">DOWN</button>
    <button onclick="moveleft()">LEFT</button>
    <button onclick="moveright()">RIGHT</button>
    <button onclick="movestop()">STOP</button>
  </body>
```

Now we can put javascript to display laser scan data.

```
          viewer3d = new ROS3D.Viewer({
            divID: "map3d",
            width: 800,
            height: 600,
            antialias: true,
          });

          var tfClient = new ROSLIB.TFClient({
            ros: ros,
            angularThres: 0.01,
            transThres: 0.01,
            rate: 10.0,
            fixedFrame: "map",
            serverName: "tf2_web_republisher",
          });

          var laserScan = new ROS3D.LaserScan({
            ros: ros,
            topic: "scan",
            tfClient: tfClient,
            rootObject: viewer3d.scene,
            material: {
              color: 0x880000,
              size: 0.1,
            },
          });
```
Note that we need `divID: "map3d",` to match the name of `div id="map3d" class="col-8"></div>`. The laser scan topic is given in the `topic` field of LaserScan instance.
```
          var laserScan = new ROS3D.LaserScan({
            ros: ros,
            topic: "scan",
            tfClient: tfClient,
            rootObject: viewer3d.scene,
            material: {
              color: 0x880000,
              size: 0.1,
            },
          });
```
It can be seen that we can also change the size and color of the point cloud by using `material` field.

We also need to include this javascript file. 

```
<script src="{{ url_for('static', filename='js/ros3d.min.js') }}"></script>
``` 

The complete html code is shown below.


```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <script src="{{ url_for('static', filename='js/roslib.min.js') }}"></script>
    <script src="{{ url_for('static', filename='js/ros3d.min.js') }}"></script>
    <script type="text/javascript" type="text/javascript">
      var ip = "";
      var cmdVel = null;
      document.onreadystatechange = () => {
        if (document.readyState === "complete") {
          ip = location.host;
          ip = ip.substring(0, ip.indexOf(":"));
          console.log(ip);
          var ros = new ROSLIB.Ros({
            url: "ws://" + "192.168.68.108" + ":9090",
          });

          ros.on("connection", function () {
            document.getElementById("status").innerHTML = "Connected";
          });

          ros.on("error", function (error) {
            document.getElementById("status").innerHTML = "Error";
          });

          ros.on("close", function () {
            document.getElementById("status").innerHTML = "Closed";
          });

          var listener = new ROSLIB.Topic({
            ros: ros,
            name: "/chatter",
            messageType: "std_msgs/String",
          });

          listener.subscribe(function (message) {
            console.log(
              "Received message on " + listener.name + ": " + message.data
            );
          });

          cmdVel = new ROSLIB.Topic({
            ros: ros,
            name: "/cmd_vel",
            messageType: "geometry_msgs/Twist",
          });

          viewer3d = new ROS3D.Viewer({
            divID: "map3d",
            width: 800,
            height: 600,
            antialias: true,
          });

          var tfClient = new ROSLIB.TFClient({
            ros: ros,
            angularThres: 0.01,
            transThres: 0.01,
            rate: 10.0,
            fixedFrame: "map",
            serverName: "tf2_web_republisher",
          });

          var laserScan = new ROS3D.LaserScan({
            ros: ros,
            topic: "scan",
            tfClient: tfClient,
            rootObject: viewer3d.scene,
            material: {
              color: 0x880000,
              size: 0.1,
            },
          });
        }
      };

      function moveup() {
        var twist = new ROSLIB.Message({
          linear: {
            x: 0.1,
            y: 0,
            z: 0,
          },
          angular: {
            x: 0,
            y: 0,
            z: 0,
          },
        });
        cmdVel.publish(twist);
      }

      function movedown() {
        var twist = new ROSLIB.Message({
          linear: {
            x: -0.1,
            y: 0,
            z: 0,
          },
          angular: {
            x: 0,
            y: 0,
            z: 0,
          },
        });
        cmdVel.publish(twist);
      }

      function moveleft() {
        var twist = new ROSLIB.Message({
          linear: {
            x: 0,
            y: 0,
            z: 0,
          },
          angular: {
            x: 0,
            y: 0,
            z: 0.5,
          },
        });
        cmdVel.publish(twist);
      }

      function moveright() {
        var twist = new ROSLIB.Message({
          linear: {
            x: 0,
            y: 0,
            z: 0,
          },
          angular: {
            x: 0,
            y: 0,
            z: -0.5,
          },
        });
        cmdVel.publish(twist);
      }

      function movestop() {
        var twist = new ROSLIB.Message({
          linear: {
            x: 0,
            y: 0,
            z: 0,
          },
          angular: {
            x: 0,
            y: 0,
            z: 0,
          },
        });
        cmdVel.publish(twist);
      }
    </script>
  </head>

  <body>
    <h1>Simple ROS User Interface</h1>
    <p>Connection status: <span id="status"></span></p>
    <p>Last /txt_msg received: <span id="msg"></span></p>
    <div id="map3d" class="col-8"></div>
    <button onclick="moveup()">UP</button>
    <button onclick="movedown()">DOWN</button>
    <button onclick="moveleft()">LEFT</button>
    <button onclick="moveright()">RIGHT</button>
    <button onclick="movestop()">STOP</button>
  </body>
</html>
```

The result is shown below.

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-21%20at%2010.12.28.png?raw=true)