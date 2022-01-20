We are now ready to receive data from any running ROS node. Let add subscriber code into the html file.

```
                var listener = new ROSLIB.Topic({
                    ros: ros,
                    name: '/chatter',
                    messageType: 'std_msgs/String'
                });

                listener.subscribe(function (message) {
                    console.log('Received message on ' + listener.name + ': ' + message.data);
                    
                });
```

In this code, we add a subscriber to listen to `chatter` topic. The message type can be specify in `messageType` field. In this exmaple, the message type is `std_msgs/String`.

The complete code is shown in the following

```
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8" />
    <script src="{{ url_for('static', filename='js/roslib.min.js') }}"></script>
    <script type="text/javascript" type="text/javascript">
        var ip = ""
        document.onreadystatechange = () => {
            if (document.readyState === 'complete') {
                ip = location.host;
                ip = ip.substring(0, ip.indexOf(':'));
                console.log(ip)
                var ros = new ROSLIB.Ros({
                    url: 'ws://' + '192.168.68.108' + ':9090'
                });

                ros.on('connection', function () {
                    document.getElementById("status").innerHTML = "Connected";
                });

                ros.on('error', function (error) {
                    document.getElementById("status").innerHTML = "Error";
                });

                ros.on('close', function () {
                    document.getElementById("status").innerHTML = "Closed";
                });

                var listener = new ROSLIB.Topic({
                    ros: ros,
                    name: '/chatter',
                    messageType: 'std_msgs/String'
                });

                listener.subscribe(function (message) {
                    console.log('Received message on ' + listener.name + ': ' + message.data);
                    
                });
            }
        };
    </script>
</head>

<body>
    <h1>Simple ROS User Interface</h1>
    <p>Connection status: <span id="status"></span></p>
    <p>Last /txt_msg received: <span id="msg"></span></p>
</body>
``` 

Before we start the server, the publisher node is needed to start first. The publisher node is `pub.py` and it is in the scripts directory. It can simply start by just executing `pub.py`

```
pi@eru:~/tutorial/scripts$ ./pub.py 
[INFO] [1642663392.053529]: hello world 1642663392.05
[INFO] [1642663392.153998]: hello world 1642663392.15
[INFO] [1642663392.254076]: hello world 1642663392.25
[INFO] [1642663392.354069]: hello world 1642663392.35
[INFO] [1642663392.454365]: hello world 1642663392.45
[INFO] [1642663392.554085]: hello world 1642663392.55
[INFO] [1642663392.654262]: hello world 1642663392.65
[INFO] [1642663392.754060]: hello world 1642663392.75
[INFO] [1642663392.854153]: hello world 1642663392.85
[INFO] [1642663392.954285]: hello world 1642663392.95
```
Now we can start `app.py`

```
pi@eru:~/tutorial/scripts$ ./app.py 
/home/pi/tutorial/html/static
 * Serving Flask app "app" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://0.0.0.0:9112/ (Press CTRL+C to quit)
```

The result will show in console of the browser.

![](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-20%20at%2014.25.36.png?raw=true)