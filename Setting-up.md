First, clone this repository

```git clone https://github.com/fllay/rowebTutorial.git```

The directory of this repository is 

```
.
├── CMakeLists.txt
├── README.md
├── html
│   ├── index.html
│   └── static
│       └── js
│           ├── GaugeMeter.js
│           ├── axios.min.js
│           ├── easeljs.min.js
│           ├── eventemitter2.min.js
│           ├── gauge.js
│           ├── gauge.min.js
│           ├── jquery-3.2.1.min.js
│           ├── main.js
│           ├── nav2d.js
│           ├── nav2d.min.js
│           ├── python_compressed.js
│           ├── ros2d.js
│           ├── ros2d.min.js
│           ├── ros3d.min.js
│           └── roslib.min.js
├── include
│   └── tutorial
├── package.xml
├── scripts
│   ├── add_two_ints_server.py
│   ├── app.py
│   ├── da.py
│   ├── one_dof_marker.py 
│   ├── pub.py
│   └── sub.py
├── src
└── srv
    └── AddTwoInts.srv
```

There are some JavaScripts in `html/static/js` directory. There are also some ROS nodes in scripts directory. They will be used to generate data for testing our web interface.


Fist, we modify `index.html` by 

```
<!DOCTYPE html>
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
  </head>
  <body>
    <h1>Simple ROS User Interface</h1>
  </body>
</html>
```

and `app.py`by

```
#!/usr/bin/env python
from flask import Flask, render_template
import os

template_dir = os.path.abspath('../html')
app = Flask(__name__, template_folder=template_dir)

@app.route('/')
def home():
   return render_template('index.html')
if __name__ == '__main__':
   app.run(host='0.0.0.0', port="9112")
```

We can now test to see that the web server is working by run `app.py` 

```
pi@eru:~/tutorial/scripts$ ./app.py 
 * Serving Flask app "app" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://0.0.0.0:9112/ (Press CTRL+C to quit)
```

We can then use Chrome to open the IP address of the robot

![image](https://github.com/fllay/rowebTutorial/blob/main/images/Screen%20Shot%202565-01-20%20at%2010.45.14.png?raw=true)
