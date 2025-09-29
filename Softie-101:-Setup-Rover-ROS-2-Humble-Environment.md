# Welcome to the Rover-2025 Wiki!

## 1. Install Ubuntu 22.04 (Jammy Jellyfish)

Download Ubuntu 22.04 image from [here](https://releases.ubuntu.com/jammy/). For dual booting only.

Several options are available for installing Ubuntu:

- **[Dual-boot](https://www.linuxtechi.com/dual-boot-ubuntu-22-04-and-windows-11/):**  (Best imo!!!!!!)  
  More steps involved, but it offers the best option for running simulators, and interfacing with other external devices such as the jetson.

- **[VirtualBox](https://www.virtualbox.org/):**  
  (Windows/Linux) Slow but open-source and easy to install. Does not support Mac with Arm processors.

- **[VMWare](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion):**  
  (Windows/Mac/Linux) Requires creating a Broadcom account to download; marginally better than VirtualBox. VMWare Fusion supports Mac.

- **[WSL](https://learn.microsoft.com/en-us/windows/wsl/install):**
  (Windows) Fast but might have graphics compatibility issues with Gazebo.

## 2. Install ROS 2 Humble and Colcon

ROS 2 Humble installation guide available [here](https://docs.ros.org/en/humble/Installation.html).

Colcon installation guide available [here](https://colcon.readthedocs.io/en/released/user/installation.html).

Colcon mixin repository https://github.com/colcon/colcon-mixin-repository.
```bash
colcon mixin add default https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml
colcon mixin update default
```

### Install Required ROS 2 Packages

Use the following command to install necessary packages
```bash
sudo apt install ros-humble-ros-ign* ros-humble-ros-gz* ros-humble-xacro \
ros-humble-joint-state-publisher ros-humble-joint-state-publisher-gui \
ros-humble-gazebo-msgs ros-humble-gazebo-plugins \
ros-humble-teleop-twist-keyboard ros-humble-ros2topic
```

Useful for your `.bashrc`. Use with caution. Put the following lines in `~/.bashrc`, don't run these line directly.
```bash
alias sros='source /opt/ros/humble/setup.bash && [ -f install/setup.bash ] && source install/setup.bash'
sros
alias kros='sudo pkill -f ros2; sudo pkill -f rviz; sudo pkill -f gazebo; sudo pkill -f gzserver; sudo pkill -f gzclient; sudo pkill -f ign; sudo pkill -f python3; sudo pkill -f rclpy; sudo pkill -f rosbridge'
```

Useful for WSL:
```bash
# Adapter settings: AMD, Intel, NVIDIA
export MESA_D3D12_DEFAULT_ADAPTER_NAME=NVIDIA
export MESA_NO_VULKAN=1
export MESA_LOADER_DRIVER_OVERRIDE=iris

# Display settings: 0 - WSL, 1 - Windows
# export DISPLAY=:0
# export DISPLAY=$(ip route list default | awk '{print $3}'):0

# Software rendering: 0 - hardware, 1 - software
# export LIBGL_ALWAYS_SOFTWARE=1
unset LIBGL_ALWAYS_SOFTWARE

# Disable indirect rendering: 0 - enable, 1 - disable
# export LIBGL_ALWAYS_INDIRECT=1
# export LIBGL_ALWAYS_INDIRECT=0

```

## 3. Rover code 
Creating the Rover Work Space Directory
```bash
mkdir -p ~/rover25_ws #creating the rover25_ws directory at the home directory of the current user
cd ~/rover25_ws #entering the rover25_ws directory we have just created.
```
Making a copy of the Rover Software 2025 Source Directory at rover25_ws directory we just created
```bash
git clone https://github.com/mcgill-robotics/rover-2025.git src
```

or if you are already in the McGill Robotics GitHub organization

```bash
git clone git@github.com:mcgill-robotics/rover-2025.git src
```

Then
```bash
cd ~/rover25_ws
colcon build
```

Test rviz
```bash
cd ~/rover25_ws
sros
ros2 launch sim rover_gz_sim.launch.py 
```
![image](https://github.com/user-attachments/assets/0ae5bf5f-a6cb-4fa9-8c6b-bc7662ccd6fe)



Test gazebo sim
```bash
cd ~/rover25_ws
sros
ros2 launch sim rover_gz_sim.launch.py 
```
![image](https://github.com/user-attachments/assets/86387489-1e86-4a0a-96e5-f9df55cb7ee2)

If the simulation crashes, try:
```bash
echo "export LIBGL_ALWAYS_SOFTWARE=1" >> ~/.bashrc
source ~/.bashrc
```

Once Gazebo launches, you can control it with this ROS node:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args --remap cmd_vel:=/cmd_vel
```


By the way, `sros` is `source /opt/ros/humble/setup.bash && [ -f install/setup.bash ] && source install/setup.bash`.

## 4. MoveIt2 setup for arm kinematics (TODO)

https://moveit.picknik.ai/humble/doc/tutorials/getting_started/getting_started.html
