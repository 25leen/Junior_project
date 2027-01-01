# UGV-Based Multi-Spectral Detection of Surface and Shallow-Buried Landmines

A junior project to design and simulate an unmanned ground vehicle (UGV) that
finds and maps landmines, keeping people out of the danger zone. The planned
system combines ROS 2 navigation and LiDAR mapping with deep learning on RGB,
near-infrared and thermal images.

<img src="assets/images/robot_concept_design.jpg" alt="Concept design of the robot: a blue tracked vehicle with a camera arm" width="480">

*Concept design. The simulated model is a simpler four-wheeled robot.*

## Current state

The repository contains the robot model and its Gazebo simulation:

- Four-wheel differential drive, controlled through `/cmd_vel`
- RGB camera, 360° LiDAR and IMU
- A launch file that starts Gazebo with an empty world, spawns the robot and
  bridges its topics to ROS 2

Mapping, coverage path planning and the landmine detection model are described
in the [report](seminar_2/Vanguard_Project_Report.pdf).

## Repository layout

```text
.
├── assets/images/               Robot concept design
├── research_paper/              Research papers the project draws on
├── seminar_1/                   First seminar and project report
│   ├── Junior_project_seminar1_.pdf
│   └── junior_project_report_f.pdf
├── seminar_2/                   Second seminar
│   ├── Vanguard_Project_Report.pdf
│   ├── Seminar_2.pdf            Presentation
│   ├── vanguard_sim_demo.mp4    Simulation demo video
│   └── شروط_فنية_مشروع_فصلي.pdf
└── mine_ws/                     ROS 2 workspace
    └── src/mine_bot_description/
        ├── launch/sim.launch.py Simulation launch file
        ├── urdf/mine_bot.urdf   Robot model, sensors and Gazebo plugins
        └── test/                Code style tests
```

`colcon build` creates `build/`, `install/` and `log/` inside `mine_ws/`. Git
ignores them.

## Getting started

You need [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation.html) on
Ubuntu 24.04. Install the packages the simulation uses:

```bash
sudo apt install python3-colcon-common-extensions ros-jazzy-ros-gz ros-jazzy-robot-state-publisher ros-jazzy-teleop-twist-keyboard
```

Build the workspace, starting from the top folder of this repository:

```bash
source /opt/ros/jazzy/setup.bash
cd mine_ws
colcon build --symlink-install
```

Launch the simulation:

```bash
source install/setup.bash
ros2 launch mine_bot_description sim.launch.py
```

To drive the robot, run this in a second terminal:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

## ROS 2 topics

| Topic | Type | Direction |
| --- | --- | --- |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | ROS 2 to Gazebo |
| `/odom` | `nav_msgs/msg/Odometry` | Gazebo to ROS 2 |
| `/tf` | `tf2_msgs/msg/TFMessage` | Gazebo to ROS 2 |
| `/joint_states` | `sensor_msgs/msg/JointState` | Gazebo to ROS 2 |
| `/clock` | `rosgraph_msgs/msg/Clock` | Gazebo to ROS 2 |
| `/camera/image_raw` | `sensor_msgs/msg/Image` | Gazebo to ROS 2 |
| `/scan` | `sensor_msgs/msg/LaserScan` | Gazebo to ROS 2 |
| `/imu` | `sensor_msgs/msg/Imu` | Gazebo to ROS 2 |

## Team

**Students:** Leen Alhomsi, Omar Alkabbani, Firas AlSowis

**Supervisors:** Dr. Riad Sonbol, Eng. Marwa Alsafadi, Eng. Alhussain Tofailea
