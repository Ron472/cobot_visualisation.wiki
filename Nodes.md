**Nodes contained by the cobot_visualisation package:**<br/>
- [distance_node](#distance_node)
- [visualisation_node](#visualisation_node)
    - [Color restrictions](#color-restrictions)
    - [Use the workcell as a static world (default)](#use-the-workcell-as-a-static-world-default)
    - [Use the arena as a static world](#use-the-arena-as-a-static-world)
- [object_publisher_node (for debugging)](#object_publisher_node-debug)
- [latency_analyser_node (for debugging)](#latency_analyser_node-debug)

**Node communication:**

![Node communication](https://github.com/Ron472/cobot_visualisation/blob/master/images/node_communication.jpg)

## distance_node
Calculates distance between objects and the robot. And decid
The following subjects are documented in the [report](https://github.com/Ron472/cobot_visualisation/blob/master/Visualisation%20package%20report.pdf):
- Receiving object data from sensor system
- Get robot position via tf
- Distance calculation
- Sending a stop signal
- Sending data

## visualisation_node
Visualizes detected objects and adds them to the planning scene of the path planner. The distance between the closest object and the robot is also visualized.
The following subjects are documented in the [report](https://github.com/Ron472/cobot_visualisation/blob/master/Visualisation%20package%20report.pdf):
- Receiving visualisation data from distance_node
- Adding workcell to planning scene
- Adding objects to planning scene
- Visualize distance between closest object and robot

### Color restrictions
Moveit_visual_tools doesn't use RGB(0-255) colors. It's using the [standard colors](https://github.com/PickNikRobotics/rviz_visual_tools#available-colors) from Rviz visual tools.
The visualisation node uses a [function](https://github.com/Ron472/cobot_visualisation/blob/fd960a5a3e41ebe0802dd8678e0e3981bbcf7e53/cobot_visualisation/src/visualisation_node.cpp#L283) to convert a color expressed with RGB values to the standard colors.<br/>
The first step is to distinguish colors from grey scales. A grey scale color is detected when all red green and blue values are equal. The RGB color will now be converted to a HSV color. H(0-360) S(0-255) V(0-255). The supported colors in the visualisation can be seen in this table:<br/>
![Supported colors](https://github.com/Ron472/cobot_visualisation/blob/master/images/Supported%20colors.jpg)

### Use the workcell as a static world (default)
The current workcell object is a placeholder for testing path planning.<br/>
![Workcell](https://github.com/Ron472/cobot_visualisation/blob/master/images/workcell.png)<br/>
To use the workcell change [lines 115 and 116](https://github.com/Ron472/cobot_visualisation/blob/a4e5c2f2ebc14642bb0de7deb0a5f5dcb8056ab3/cobot_visualisation/src/visualisation_node.cpp#L115-L116) to:
```
//publishCollisionArena();
publishCollisionWorkcell();
```
and [lines 332 and 333](https://github.com/Ron472/cobot_visualisation/blob/a4e5c2f2ebc14642bb0de7deb0a5f5dcb8056ab3/cobot_visualisation/src/visualisation_node.cpp#L332-L333) of the visualisation source code to:
```
vis.publishCollisionWorkcell();
//vis.publishCollisionArena();
```

### Use the arena as a static world
The arena has been used with the real UR5 to prevent MoveIt from planning through the table and moving to far side to side.<br/>
![Arena](https://github.com/Ron472/cobot_visualisation/blob/master/images/arena.png)<br/>
To use the arena change [lines 115 and 116](https://github.com/Ron472/cobot_visualisation/blob/a4e5c2f2ebc14642bb0de7deb0a5f5dcb8056ab3/cobot_visualisation/src/visualisation_node.cpp#L115-L116) to:
```
publishCollisionArena();
//publishCollisionWorkcell();
```
and [lines 332 and 333](https://github.com/Ron472/cobot_visualisation/blob/a4e5c2f2ebc14642bb0de7deb0a5f5dcb8056ab3/cobot_visualisation/src/visualisation_node.cpp#L332-L333) of the visualisation source code to:
```
//vis.publishCollisionWorkcell();
vis.publishCollisionArena();
```

## object_publisher_node (for debugging)
Publishes objects to the distance_node for testing the distance and visualisation nodes when no object detection system is available.
- Calculate objects position
- Gives objects a color (RGB)
- Send object data to distance_node

## latency_analyser_node (for debugging)
Publishes objects to the distance_node and measures the time between sending an object and receiving a stop signal. This node might be useful for optimising the speed of the distance node.
- Publish object in and out of safety range to the distance_node
- Receive a stop signal from distance_node
- Measuring the time delay