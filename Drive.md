# Booting Up Drive

Booting up drive requires running three ROS nodes. You will need two terminals that are connected to the Jetson--these will run the drive_firmware_node and the drive_control_node. Then, the base station will run the gamepad_input_pub to get the controller input from your computer. You can also use the launch file under human_control_interface to run the node without taking up a terminal.

To confirm that this is working, you can check for input by echoing the gamepad_input_drive, drive_speed_input, and/or drive_speeds_info topics. They should all respond dynamically to your controller input.

# Drive Controls