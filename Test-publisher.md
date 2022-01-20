To test publisher, we will use `\cmd_vel` which is `geometry_msgs/Twist` type. It is used to control robot movement. To publish a topic, we need to create a `Topic` instance same as subscriber but instead of registering a callback function, we can just use `publish` function call.

```
          cmdVel = new ROSLIB.Topic({
            ros: ros,
            name: "/cmd_vel",
            messageType: "geometry_msgs/Twist",
          });
```

To use `publish` function, we need to create a message. In `cmd_vel`, we need to create `geometry_msgs/Twist` message type and, then, we can publish the message using `publish` function.

```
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
```

The html file is needed to add some buttons to publish the topic. Since we need to control robot movement in this example, we will use five buttons. The first four buttons are for forward, backward, ccw rotation and cw rotation and the last button is for stop the movement.  the `index.html` file is modified as following


```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <script src="{{ url_for('static', filename='js/roslib.min.js') }}"></script>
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
    <button onclick="moveup()">UP</button>
    <button onclick="movedown()">DOWN</button>
    <button onclick="moveleft()">LEFT</button>
    <button onclick="moveright()">RIGHT</button>
    <button onclick="movestop()">STOP</button>
  </body>
</html>
```

It can be seen that we just add five buttons with publish function to the code.

```
    <button onclick="moveup()">UP</button>
    <button onclick="movedown()">DOWN</button>
    <button onclick="moveleft()">LEFT</button>
    <button onclick="moveright()">RIGHT</button>
    <button onclick="movestop()">STOP</button>
```
Each function will publish `\cmd_vel` according to the button's name. For example, the function for forward movement is the following.

```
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
```

We can now run `app.py` to test our code.

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-20%20at%2021.00.35.png?raw=true)