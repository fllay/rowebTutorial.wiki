To connect web app to ROS, we need to install rosbridge-server
```
sudo apt-get install ros-<rosdistro>-rosbridge-server
```
and the server can be started by
```
roslaunch rosbridge_server rosbridge_websocket.launch
```

Then modify `app.py` to include necessary javascritps.

```
#!/usr/bin/env python
from flask import Flask, render_template
from flask import send_from_directory
import os
from flask_cors import CORS, cross_origin

template_dir = os.path.abspath('../html')
STATIC_DIR = os.path.abspath('../html/static')
print(STATIC_DIR)
app = Flask(__name__, template_folder=template_dir, static_folder=STATIC_DIR)
cors = CORS(app)
@app.route("/static/<path:path>")
def static_dir(path):
   print(path)
   return send_from_directory("static", path)

@app.route('/')
def home():
   return render_template('index.html')
if __name__ == '__main__':
   app.run(host='0.0.0.0', port="9112")
```

The connection to ROS can be established by using roslibjs function like

```
                var ros = new ROSLIB.Ros({
                    url: 'ws://' + '192.168.68.108' + ':9090'
                });
```

The rosbridge-server is usually running at port 9090. To create the instant, we need to know the IP address of the server. If they are in the same machine, we can just use 127.0.0.1 for the address.

The complete html code is shown below and we can now modify `index.html` using the following code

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
            }
        };
    </script>
</head>

<body>
    <h1>Simple ROS User Interface</h1>
    <p>Connection status: <span id="status"></span></p>
    <p>Last /txt_msg received: <span id="msg"></span></p>
</body>

</html>
```

There are some callback functions for connection status:

```
                ros.on('connection', function () {
                    document.getElementById("status").innerHTML = "Connected";
                });

                ros.on('error', function (error) {
                    document.getElementById("status").innerHTML = "Error";
                });

                ros.on('close', function () {
                    document.getElementById("status").innerHTML = "Closed";
                });
```


The first one will be called when the connection is successful while the second one will be called when there is a connection error. The last one is called when the connection is terminated.

We can now start the server.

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

The connection status will be display on the web as shown below.

![image](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-20%20at%2010.45.14.png?raw=true)