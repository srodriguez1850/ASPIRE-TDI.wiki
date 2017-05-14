# Task Delegation Interface for ASPIRE

## What is it?
The Task Delegation Interface (TDI for short) is an abstraction interface to allow application developers to connect and control a set of drones in a household, as part of our Automation Supporting Prolonged Independent Residence for the Elderly and related projects (see [Intelligent Robotics Lab](http://robotics.illinois.edu/projects/)).

## How do I run it?
You will need a machine running the latest version of Robot Operating System, [Kinetic Kame](http://wiki.ros.org/kinetic/Installation/Ubuntu). After setting up your [environment](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment), clone this repository inside your `catkin_ws` directory. Compile the required services with `catkin_make clean` and `catkin_make install`. Launch the TDI with:
```
roslaunch aspire_tdi tdi.launch
```

## It doesn't do anything!
The TDI works as an interface, all you have to do is open a socket to port 4000 in your preferred executable language to communicate with it. See [here](about:blank) on proper communication protocol.