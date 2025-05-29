# Booting Up Drive

Booting up drive requires running three ROS nodes. You will need two terminals that are connected to the Jetson--these will run the drive_firmware_node and the drive_control_node. Then, the base station will run the gamepad_input_pub to get the controller input from your computer. You can also use the launch file under human_control_interface to run the node without taking up a terminal.

To confirm that this is working, you can check for input by echoing the gamepad_input_drive, drive_speed_input, and/or drive_speeds_info topics. They should all respond dynamically to your controller input.

# Schema

The control schema relies on a geared speed system where the rover will decelerate to 0 when receiving no input. It has two steering modes: tank and dynamic. Here is the full schema mapped:


X -> accelerate forward

O -> accelerate backward

Square -> acknowledge faults (if the rover ever stops responding, hit this!)

Left trigger -> gear down (decrease max speed)

Right trigger -> gear up (increase max speed)

Left button -> tank turn left

Right button -> tank turn right

Right stick -> dynamic steer (point wheels in direction stick points)
