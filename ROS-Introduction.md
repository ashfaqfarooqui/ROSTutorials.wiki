The idea of this tutorial is to get an understanding of what ROS is and its basic concepts and features it provides.
 
This [introduction](http://wiki.ros.org/ROS/Introduction) will help getting a basic overview and objectives of ROS, and the basic concepts and terminologies user in ROS can be understood [here](http://wiki.ros.org/ROS/Concepts]). 

To get a better understanding of the [Computation graph](http://wiki.ros.org/ROS/Concepts#ROS_Computation_Graph_Level) (which is the core) some hands on examples and visualization will be very useful. ROS community provides a very good set of [tutorials](http://wiki.ros.org/ROS/Tutorials) to get started, for the purpose of this tutorial we stick to a small subset of these tutorials just to get an understanding and feeling for ROS.

The linux distribution provided has ROS installed and configured, [this](https://github.com/ashfaqfarooqui/ROSTutorials) repository can be used to run the exercises and play around. 

On first time running you may be required to create the working directory and source it, this can be done by using the following commands( Open the terminal using ```ctrl+alt+T``` Copy paste these lines onto the terminal):

```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
cd ~/catkin_ws/
catkin_make
sh -c "echo \"source /opt/ros/indigo/setup.bash\" >> ~/.bashrc"
sh -c "echo \"source ~/catkin_ws/devel/setup.bash\" >> ~/.bashrc"
sh -c "echo \"export ROS_MASTER_URI=http://localhost:11311\" >> ~/.bashrc"
sh -c "echo \"export ROS_HOSTNAME=localhost\" >> ~/.bashrc"

```

If there is a need to compile and build the code go to the ```cd ~/catkin_ws``` folder and run ```catkin_make --install```. 

The tutorials [Nodes](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes), [Topics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics), [Services and parameters](http://wiki.ros.org/ROS/Tutorials/UnderstandingServicesParams) give an insight into the various concepts. Additionally ROS has some tools that are very useful for development later in this tutorial, [rqt and launch files](http://wiki.ros.org/ROS/Tutorials/UsingRqtconsoleRoslaunch) (instead of *beginner_tutorials*, we use our own repository). 


