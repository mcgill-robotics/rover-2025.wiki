In order to make the teleoperation process of the Rover smoother and less dependent on software (Ubuntu & ROS), we wanted to use a different communication protocol such that more people in the team are capable of using our code.

After an extensive research, we concluded that MQTT (Message Queuing Telemetry Transport) was the best alternative.

# Installation
## Windows
Download the MQTT installer for your computer [here](https://mosquitto.org/download/).
Make sure you enable it to run on the background.

## Linux
Run the following commands:

`sudo apt update`

`sudo apt install mosquitto mosquitto-clients`

Start the service:

`sudo systemctl start mosquitto`

## Install paho
paho is a library that allows devices to communicate with MQTT brokers.

Run this on your command line:

`pip install paho-mqtt`


