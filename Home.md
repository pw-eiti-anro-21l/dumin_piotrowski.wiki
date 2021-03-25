Package translator contains two nodes:
    -KeyLogger
    -publisher_member_function

KeyLogger node waits for keyboard inputs and publishes them to topics /keylogger/press and /keylogger/release as ros2 Char types.
Publisher_member_function publishes linear and angular speeds on /turtle1/cmd_vel as ros2 based on data recived from mentioned above topics.

![](https://github.com/pw-eiti-anro-21l/dumin_piotrowski/blob/master/Przechwytywanie.PNG)
![](https://i.ibb.co/vZPnZbV/Microsoft-Teams-image.png)

Instruction:

	-first paste package to your workspace
	-open turtlesim with: "ros2 run turtlesim turtlesim_node" command in your terminal
	-open new terminal window
	-enter your workspace folder in command line using "cd dev_ws" command
	-build package with "colcon build --packages-select translator" command
	-now to open the talker node:
		-open new teminal window
		-source this path with command ". install/setup.bash"
		-type "ros2 run translator talker
	-to open the listener node:
		-open new teminal window
		-source this path with command ". install/setup.bash"
		-type "ros2 run translator listener
		
Now you'll able to control turtlesim through the talker node by pressing:

	-w - foward
	-s - backward
	-a - rotate left
	-d - rotate right