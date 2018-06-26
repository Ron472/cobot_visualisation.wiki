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
## visualisation_node
Adds objects and workcell to the planning scene of MoveIt.
## object_publisher_node (debug)
Publishes objects to the distance_node
## latency_analyser_node (debug)
Publishes objects to the distance_node and measures the time between sending an object and receiving a stop signal.