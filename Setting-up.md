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
<html>
<head>
<meta charset="utf-8" />
</head>
 <body>
<h1>Simple ROS User Interface</h1>
</body>
</html>
```