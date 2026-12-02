# Autonomous Warehouse Robot — ROS 2 Jazzy

A simulation-based autonomous mobile robot (AMR) project using **ROS 2 Jazzy, Gazebo Harmonic and C++**.

This repository documents an incremental build of a warehouse robot: simulation environment → robot modelling → sensing and control → mapping/localization → autonomous navigation → C++ mission management.

> **Status:** In development. The warehouse environment launches locally, including shelves, boxes and a physical ground-plane fix. Cross-machine portability of the GUI-saved Fuel model paths is still being worked on.

## Technology

| Component | Stack |
|---|---|
| OS | Ubuntu 24.04 LTS |
| ROS | ROS 2 Jazzy |
| Simulator | Gazebo Harmonic |
| Robot application | C++17 |
| Startup scripts | Python ROS 2 launch |
| Navigation roadmap | SLAM Toolbox, AMCL, Nav2 |
| Visualization | RViz2 |

## Step-by-step tutorials

Each lesson covers **WHAT**, **WHY**, **HOW**, practical commands, verification, common errors and industrial use.

| Lesson | Tutorial | Status |
|---|---|---|
| 01 | [Workspace and package setup](docs/01-workspace-setup.md) | Documented |
| 02 | [Warehouse environment — building, shelves, boxes, physics and launch](docs/02-warehouse-environment.md) | Working locally; portability follow-up |
| 03 | [Robot description using Xacro — links, joints, RViz and Gazebo spawning](docs/03-robot-description.md) | Completed locally; documented |
| 04 | ros2_control integration | Planned |
| 05 | SLAM mapping | Planned |
| 06 | AMCL localization | Planned |
| 07 | Nav2 autonomous navigation | Planned |
| 08 | Costmaps and path planning | Planned |
| 09 | Waypoint navigation | Planned |
| 10 | C++ mission manager | Planned |
| 11 | Fault handling and recovery | Planned |
| 12 | System testing and evaluation | Planned |

## Project structure

```text
warehouse_ws/
├── src/
│   ├── warehouse_description/
│   ├── warehouse_gazebo/
│   │   ├── worlds/
│   │   ├── launch/
│   │   └── models/
│   ├── warehouse_bringup/
│   ├── warehouse_navigation/
│   └── warehouse_missions/
├── docs/
│   ├── 01-workspace-setup.md
│   ├── 02-warehouse-environment.md
│   └── 03-robot-description.md
└── README.md
```

## Quick start (after completing Lessons 01–02)

```bash
source /opt/ros/jazzy/setup.bash
cd ~/warehouse_ws
colcon build --packages-select warehouse_gazebo --symlink-install
source install/setup.bash
ros2 launch warehouse_gazebo warehouse.launch.py
```

For a **fresh machine**, follow [Lesson 01](docs/01-workspace-setup.md) and [Lesson 02](docs/02-warehouse-environment.md), and obtain the Fuel models. The current local GUI-saved populated world may reference paths specific to the original user's computer, so the quick-start command is not yet guaranteed to reproduce the complete environment on a different computer.

## Objectives

- Model a differential-drive mobile robot and its LiDAR / IMU.
- Simulate wheel motion and odometry with ros2_control.
- Build an occupancy map using SLAM Toolbox.
- Localize with AMCL.
- Navigate between warehouse stations with Nav2.
- Build a C++ mission manager for pickup/delivery tasks.
- Test obstacles, navigation recovery and repeatability.

## Packages

| Package | Purpose |
|---|---|
| `warehouse_description` | Robot Xacro/URDF and sensor definitions |
| `warehouse_gazebo` | Simulation world and Gazebo integration |
| `warehouse_bringup` | Combined system startup |
| `warehouse_navigation` | SLAM, localization and navigation setup |
| `warehouse_missions` | C++ mission manager |

## Credits and external assets

Warehouse building: [OpenRobotics, Warehouse — Gazebo Fuel](https://fuel.gazebosim.org/1.0/OpenRobotics/models/Warehouse) (2023). Other shelves, racks, boxes and pallets were placed through Gazebo Fuel. Assets belong to their respective creators and remain subject to their licenses. This repository does not claim ownership of third-party models.

## Related learning

[ROS 2 Jazzy Robotics Roadmap](https://github.com/charles-shaju/ros2-jazzy-robotics-roadmap)

## License

Project license to be selected; verify third-party asset licenses independently.
