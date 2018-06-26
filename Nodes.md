# Nodes
**Nodes contained by the cobot_visualisation package:**<br/>
- [distance_node](#distance_node)
- [visualisation_node](#visualisation_node)
- [object_publisher_node (debug)](#object_publisher_node-debug)
- [latency_analyser_node (debug)](#latency_analyser_node-debug)

**Node communication:**

![Node communication](https://github.com/Ron472/cobot_visualisation/blob/master/images/node_communication.jpg)

## distance_node
Calculates distance between objects and the robot.
- Receiving object data from sensor system
- Get robot position via tf
- Distance calculation
- Sending data

## visualisation_node
- Receiving visualisation data from distance_node
- Adding workcell to planning scene
- Adding objects to planning scene
- Visualize distance between closest object and robot
- Color restrictions
- Switch between workcell and arena

## object_publisher_node (debug)
Publishes objects to the distance_node
- Calculate objects position
- Give objects a color
- Send object data to distance_node

## latency_analyser_node (debug)
Publishes objects to the distance_node and measures the time between sending an object and receiving a stop signal.
- Publish object in and out of safety range to the distance_node
- Receive a stop signal from distance_node
- Timing the delay