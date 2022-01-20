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

