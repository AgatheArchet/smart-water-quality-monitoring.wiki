Finally, once collected by the Raspberry Pi, the data must be correctly sorted and filtered before being sent to the user. A middleware architecture will be used (ROS melodic).

#### Table of contents

- [1. Topics and nodes presentation](#1-topics-and-nodes-presentation)
- [2. Launch ROS on the Raspberry Pi](#2-launch-ros-on-the-raspberry-pi)
- [3. Tools proposed](#3-tools-proposed)


### Material needed

* 1 Computer with Linux OS
* An Arduino IDE on your computer
* 1 Arduino Bluno (DFRobot Bluno = Uno + BLE integrated module) ready to communicate through Bluetooth
* 1 USB-micro USB cable which ALLOWS data transmission
* 1 Raspberry Pi 3B+, working on a Linux Kernel, with bluepy library installed and Bluetooth enabled  
* 1 Micro-SD card for the Raspberry Pi
* 1 Power supply for the Raspberry Pi (cable, battery, etc.)

> This wiki assumes you have already read the **BLE communication between an Arduino Bluno and a Raspberry Pi** wiki section.


## 1. Topics and nodes presentation

The ROS architecture needs to take into account Bluetooth data reception, Kalman filtering applied to the raw data, and data transmission to the user.

Three nodes are used to separate each step:

| Node                | File                     | Mission                                                                    |
|---------------------|--------------------------|----------------------------------------------------------------------------|
| ble_interface_node  | *ble_interface_node.py*  | connects to the device via BLE, collects notifications, and sorts the data |
| kalman_node         | *kalman_node.py*         | filters the raw data, and allows graphical debugging                       |
| user_interface_node | *user_interface_node.py* | receives the filtered data and displays it to the user                     |

