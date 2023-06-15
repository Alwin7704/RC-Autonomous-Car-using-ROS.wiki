# Welcome to the RC-Autonomous-Car-using-ROS wiki!# 
# This page follows the continuation after the ROS Installation documentation Next install linters and checkers like flake8 and others
![image](https://github.com/Alwin7704/RC-Autonomous-Car-using-ROS/assets/104644352/d21581a2-5280-43e9-869b-ae59f6e3794a)
# Step 1 : Complete the installation of New ROS Environment.
# Step 2 : Then, create a new package using the catkin_create_pkg command. 

For example:

**"cd ~/catkin_ws/src**
**catkin_create_pkg rc_car_control rospy"**
This creates a new package named rc_car_control with rospy as a dependency.

# Step 3 : Create a Python script:
Inside the package, create a Python script that will receive keyboard commands and control the RC car. You can use the rospy library to interface with ROS and the pynput library to listen for keyboard inputs. 
[Rospy Library Documentation](http://wiki.ros.org/rospy) & 
[Pynput  Library Documentation](https://pynput.readthedocs.io/en/latest/)

# Step 4 : Sample Code 

```python
#!/usr/bin/env python

import rospy
from pynput import keyboard
from geometry_msgs.msg import Twist

def on_press(key):
    # Handle key press event
    if key == keyboard.Key.up:
        move_forward()
    elif key == keyboard.Key.down:
        move_backward()
    elif key == keyboard.Key.left:
        turn_left()
    elif key == keyboard.Key.right:
        turn_right()

def on_release(key):
    # Handle key release event
    stop_car()

def move_forward():
    # Implement forward motion logic here
    pass

def move_backward():
    # Implement backward motion logic here
    pass

def turn_left():
    # Implement left turn logic here
    pass

def turn_right():
    # Implement right turn logic here
    pass

def stop_car():
    # Implement car stop logic here
    pass

if __name__ == '__main__':
    rospy.init_node('rc_car_control')
    rospy.loginfo("RC car control node started")

    # Create a publisher for sending Twist messages
    cmd_vel_pub = rospy.Publisher('/cmd_vel', Twist, queue_size=1)

    # Start listening for keyboard inputs
    listener = keyboard.Listener(on_press=on_press, on_release=on_release)
    listener.start()

    rospy.spin()
```

# Step 5 : Build your ROS workspace 

Using the catkin_make command in the root of your workspace. Then, source the workspace and run the package:

**cd ~/catkin_ws
catkin_make
source devel/setup.bash
roslaunch rc_car_control rc_car_control.launch**


# NOTE: Autonomous driving .py materials will be updated soon! Stay tuned...
