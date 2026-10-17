# Drive

Drive is set up to run on any Windows or Linux computer. Please make sure you are **not** using the broken PS4 controller--if drive kills itself and its terminal, you are using the broken PS4 controller. The red one is known to work.

## Setup
If you are running Windows, you will need MQTT to run drive. Install it following the instructions [here](https://github.com/mcgill-robotics/rover-2025/wiki/MQTT:-Installation-and-Set-Up).

The current best branch for drive is [main](https://github.com/mcgill-robotics/rover-2025). Pull this branch down on your machine and ensure that it is the active branch on the Jetson. 

## On Your Computer
Connect your PS4 controller to your laptop and run [gamepad_input_mqtt_pub.py](https://github.com/mcgill-robotics/rover-2025/blob/main/human_control_interface/src/gamepad_input_mqtt_pub.py). It can be found under human_control_interface/src. This broadcasts controller inputs to the Jetson over MQTT.

## On the Jetson
Use ssh to access the Jetson. The new Jetson can be found at rover@192.168.1.67, and the old one is rover@192.168.1.69. Both use the password "mcgillrobotics". 

Once you have accessed the jetson, run [drive_control_mqtt.py](https://github.com/mcgill-robotics/rover-2025/blob/main/drive/scripts/drive_control_MQTT.py), found under drive/scripts. This will accept controller inputs from the previous script and broadcast to the motors. 

## Controlling Drive
See [drive control schema](https://github.com/mcgill-robotics/rover-2025/wiki/Drive#controller-layout)

