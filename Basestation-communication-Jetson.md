
# How to enable communication between 2 ros nodes through LAN 
## Info:
This note taken by Ida and Barry during our research on 05/04/2025. While we are trying to proof-of-concept that we can publish and subscribe to a ros topic through LAN. (related to rover issue: https://github.com/mcgill-robotics/rover-2025/issues/73).

## Setup:
- The Jetson is connected to the Dlink router via Ethernet (for now)
- The user's computer is connected to the Dlink router via Wifi
## Check connection:
- From local user:

`ssh rover@rover-desktop.local`

- To check if the network configuration is complete you can ping the machines by doing:

`rover@rover-desktop:~$ ping your_local_ip`

`user@userscomp:~$ ping rover-desktop.local`

## Running ROS2 on machines

Machine 1:
```
$ source /opt/ros/your_ros2_distribution/setup.bash # You can put that line into your ~/.bashrc
$ ros2 run demo_nodes_cpp talker
```
Machine 2:

```
$ source /opt/ros/your_ros2_distribution/setup.bash # You can put that line into your ~/.bashrc
$ ros2 run demo_nodes_cpp listener
```

## Visual Representation
<img width="580" alt="image" src="https://github.com/user-attachments/assets/33f52743-aef0-4a27-9ebc-2726783e2a9d" />


## Resources:
- https://roboticsbackend.com/ros2-multiple-machines-including-raspberry-pi/
- https://risc.readthedocs.io/2-ros-network-wifi-ethernet.html