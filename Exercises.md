_Some intro on how much that should be started before the exercise "starts"._
_Is it enough with "$ rosrun turtlesim turtlesim_node"?_

1. Setup a ROS publisher node which will draw different shapes using the turtlesim tutorial.
  + Turtlesim subscribes to topic [turtleX/cmd_vel](http://wiki.ros.org/turtlesim#Subscribed_Topics) which is of type [geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html), so the created node must publish on the correct topic data which will eventually draw a specific shape.
  + Create a parameter in the parameter server which allows selection of different shapes.

2. Modify the first program/node to use a service to dynamically switch between different shapes.

3. ROS provides another type of communication known as [actions](http://wiki.ros.org/actionlib/DetailedDescription), can the above programs be converted into using an action also providing some type of feedback?
