Before we start to show interactive marker, we need to create some interactive markers. It can be start by using `one-dof-marker.py`. There are two parameters which will be used in web app.
```
# create an interactive marker server on the topic namespace 
server = InteractiveMarkerServer("simple_marker_tutorial")
    
# create an interactive marker for our server
int_marker = InteractiveMarker()
int_marker.header.frame_id = "map"
```

The first parameter is the server topic name. In this example the server topic name is `simple_marker_tutorial` and the second parameter is fixed frame id `map`.

We can now start the interactive marker server
```
pi@eru:~/tutorial/scripts$ ./one_dof_marker.py  
```
We also need to start `interactive_marker_proxy` so that it can relay the makers to roslibjs 
```
rosrun interactive_marker_proxy proxy topic_ns:=/simple_marker_tutorial target_frame:=/map
```