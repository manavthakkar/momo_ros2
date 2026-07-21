# Mecanum Maxon control

This package converts ROS 2 `geometry_msgs/Twist` commands on `/cmd_vel` to four
Maxon EPOS4 profile-velocity targets through `ros2_canopen`.

Wheel order and CAN node mapping:

1. front-left (`cia402_device_1`)
2. front-right (`cia402_device_2`)
3. rear-left (`cia402_device_3`)
4. rear-right (`cia402_device_4`)

The checked-in controller configuration contains the dimensions, 21:1 gearbox
ratio, node order, and motor directions verified on this MoMo robot.

## Build

The matching `ros2_canopen` source is vendored in this workspace at
`src/ros2_canopen`. No files outside this workspace are needed at build time or
runtime.

Install the native build and teleoperation dependencies once:

```bash
sudo apt update
sudo apt install -y libtool libtool-bin libboost-all-dev \
  ros-jazzy-diagnostic-updater ros-jazzy-joy ros-jazzy-teleop-twist-joy
```

```bash
cd /home/itlbot2/ros2_jazzy
source /opt/ros/jazzy/setup.bash
# Overlay any packages already built in this workspace.
source install/setup.bash 2>/dev/null || true
colcon build --symlink-install \
  --base-paths src/ros2_canopen src/mecanum_maxon_control \
  --packages-up-to mecanum_maxon_control \
  --cmake-clean-cache
source install/setup.bash
```

Source `/opt/ros/jazzy/setup.bash` first in every new terminal. Otherwise CMake
cannot discover system ROS packages such as `diagnostic_updater`.

## CAN and launch

### After every PC reboot

This PC does not currently configure `can0` persistently. After every reboot (or
after reconnecting/resetting the CAN adapter), initialize SocketCAN at the EPOS4
bus rate before starting ROS 2:

```bash
sudo ip link set can0 down 2>/dev/null || true
sudo ip link set can0 type can bitrate 1000000 restart-ms 100
sudo ip link set can0 up
ip -details -statistics link show can0
```

The final command must show `can0` as `UP` and bitrate `1000000`. If `can0` does
not exist, verify that the Kvaser USB adapter is connected, then run:

```bash
sudo modprobe kvaser_usb
ip link show can0
```

No separate EPOS4 initialization command is required. The launch file resets,
configures, starts, and enables all four CANopen drives. Once `can0` is up, launch:

```bash
sudo -E bash -c "source /opt/ros/jazzy/setup.bash && \
  source /home/itlbot2/ros2_jazzy/install/setup.bash && \
  ros2 launch mecanum_maxon_control mecanum_drive.launch.py"
```

Wait for this message before publishing `/cmd_vel`:

```text
All four EPOS4 drives initialized in profile velocity mode
```

The CANopen container needs raw SocketCAN access on this PC, so launch it with
the `sudo -E` command above. Initial PDO setup can take about 30 seconds; the
`cmd_vel` controller starts after a 45-second safety delay.

Test at low speed with all wheels clear of the floor:

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.05, y: 0.0}, angular: {z: 0.0}}"
```

The controller latches the last velocity until a new command arrives. For joystick
teleoperation (hold button 4 as the dead-man switch):

```bash
ros2 launch mecanum_maxon_control mecanum_teleop.launch.py
```

For keyboard control, leave `mecanum_drive.launch.py` running and use:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Use `k` or the space bar to send zero velocity and stop the robot.

Mecanum strafing uses `linear.y`; forward/reverse uses `linear.x`; rotation uses
`angular.z`.

## MoMo drivetrain calibration

The controller uses the dimensions and conversion from the original MoMo ROS 1
configuration: 0.10 m wheel radius, 0.54 m wheelbase, 0.58 m track width, and a
21:1 motor-to-wheel reduction. CANopen nodes 1 through 4 correspond to
front-left, front-right, rear-left, and rear-right respectively.
