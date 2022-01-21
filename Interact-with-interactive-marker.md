Before we start to show interactive marker, we need to create some interactive markers. It can be start by using `one-dof-marker.py`. There are two parameters which will be used in web app.
```
# create an interactive marker server on the topic namespace 
server = InteractiveMarkerServer("simple_marker_tutorial")
    
# create an interactive marker for our server
int_marker = InteractiveMarker()
int_marker.header.frame_id = "map"
```

The first parameter is the server topic name. In this example the server topic name is `simple_marker_tutorial` and the second parameter is fixed frame id `map`. 

```
          var tfClientM = new ROSLIB.TFClient({
            ros: ros,
            angularThres: 0.01,
            transThres: 0.01,
            rate: 10.0,
            fixedFrame: "/map",
          });

          var imClient = new ROS3D.InteractiveMarkerClient({
            ros: ros,
            tfClient: tfClientM,
            topic: "/simple_marker_tutorial",
            camera: viewer3d.camera,
            rootObject: viewer3d.selectableObjects,
          });
```

We have used `/simple_marker_tutorial` in the `topic` field of the InteractiveMarkerClient instance and the fixed frame `/map` is used in 
`TFClient` instance. The complete code is shown below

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

          var tfClientM = new ROSLIB.TFClient({
            ros: ros,
            angularThres: 0.01,
            transThres: 0.01,
            rate: 10.0,
            fixedFrame: "/map",
          });

          var imClient = new ROS3D.InteractiveMarkerClient({
            ros: ros,
            tfClient: tfClientM,
            topic: "/simple_marker_tutorial",
            camera: viewer3d.camera,
            rootObject: viewer3d.selectableObjects,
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


We can now start the interactive marker server
```
pi@eru:~/tutorial/scripts$ ./one_dof_marker.py  
```
We also need to start `interactive_marker_proxy` so that it can relay the makers to roslibjs 
```
rosrun interactive_marker_proxy proxy topic_ns:=/simple_marker_tutorial target_frame:=/map
```

Then, the web server can be started.

```
pi@eru:~/tutorial/scripts$ ./app.py
```

The result of shown below. The maker can be move and we will see the values in the interactive marker sever change accordingly.


```
pi@eru:~/tutorial/scripts$ ./one_dof_marker.py  
simple_marker is now at 0.0, 0.0, 0.0
simple_marker is now at 0.0, 0.0, 0.0
simple_marker is now at -0.00702847616735, 0.0, 0.0
simple_marker is now at -0.0551800990632, 0.0, 0.0
simple_marker is now at -0.132366214355, 0.0, 0.0
simple_marker is now at -0.238786533649, 0.0, 0.0
simple_marker is now at -0.335824286041, 0.0, 0.0
simple_marker is now at -0.40391685027, 0.0, 0.0
simple_marker is now at -0.472146706568, 0.0, 0.0
simple_marker is now at -0.523600717333, 0.0, 0.0
simple_marker is now at -0.565347721637, 0.0, 0.0
```


![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-21%20at%2011.35.40.png?raw=true)

