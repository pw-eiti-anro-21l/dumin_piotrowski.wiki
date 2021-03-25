Package translator contains two nodes:
    -KeyLogger
    -publisher_member_function

KeyLogger node waits for keyboard inputs and publishes them to topics /keylogger/press and /keylogger/release as ros2 Char types.
Publisher_member_function publishes linear and angular speeds on /turtle1/cmd_vel as ros2 Twist type in regular intervals. subscribes to mentioned above topics and translates recived messages to linear and angular speeds.


