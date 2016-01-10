## Overview

The Joy to Servo example allows one to control a servo motor using a joystick controller. The general flow of control is in the below diagram:

![Control Diagram](https://github.com/amlalejini/misc_arduino_ros_examples/blob/master/wiki/images/servo_control.png?raw=true)

ROS will handle talking to our off-the-shelf xbox 360 controller (connected to the ROS machine). We'll then use our own ROS node to listen for inputs from the joystick and use those inputs to control a cheap servo motor from Radioshack. The motor is wired to an Arduino Micro programmed with the code [here](https://github.com/amlalejini/misc_arduino_ros_examples/tree/master/arduino_src/servo_control_example). 

## The Physical

## Arduino Code

## ROS Code
