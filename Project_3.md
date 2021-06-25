Lab3

Package requires:

* ros2 foxy installed
* orocos_kad package
* kdl_parser

Installation:

* Build package using colcon in your workspace

Running package:
> all nodes and launch files must be run from workspace folder

* package contains 3 launch files that can be run using "ros2 launch <LaunchFile>"
    1. my_robot.launch.py - runs rviz, my_robot.urdf.xml in robot_state_publisher and joint_state_publisher_gui
    2. my_robot_KDL.launch.py - runs all mentionded above and KDL_DKIN node
    3. my_robot_NONKDL.launch.py - runs all mentionded above and NONKDL_DKIN.py node

* Nodes KDL_DKIN and NONKDL_DKIN.py can be run using "ros2 run <NodeName>"

Nodes graph:
* NONKDL_DKIN.py
![](https://github.com/pw-eiti-anro-21l/dumin_piotrowski/blob/master/project3/rqt_NONKDL.png?raw=true)

* KDL_DKIN
![](https://github.com/pw-eiti-anro-21l/dumin_piotrowski/blob/master/project3/rqt_KDL.png?raw=true)

Tests:

* Visual in rviz:

![](https://github.com/pw-eiti-anro-21l/dumin_piotrowski/blob/master/project3/Nodes_comparison.png?raw=true)
![](https://github.com/pw-eiti-anro-21l/dumin_piotrowski/blob/master/project3/Nodes_comparison2.png?raw=true)
![](https://github.com/pw-eiti-anro-21l/dumin_piotrowski/blob/master/project3/orientation.png?raw=true)

* Numerical in rqt topic monitor:
 
![](https://github.com/pw-eiti-anro-21l/dumin_piotrowski/blob/master/project3/values_comparison1.png?raw=true)
![](https://github.com/pw-eiti-anro-21l/dumin_piotrowski/blob/master/project3/values_comparison2.png?raw=true)

Both nodes produce accurate coordinates of tip, but NONKDL_DKIN.py has noticable delay.