# Lesson 01 — ROS 2 Workspace and Package Setup

> Project: Autonomous Warehouse Robot | Ubuntu 24.04 LTS · ROS 2 Jazzy · Gazebo Harmonic

## Goal

Set up a reusable ROS 2 workspace for a simulated autonomous mobile robot (AMR). This lesson creates the project structure; the warehouse environment is built in [Lesson 02](02-warehouse-environment.md).

## WHAT: Workspace and ROS 2 packages

A ROS 2 **workspace** is a directory containing packages that are built together with `colcon`. A **package** groups related nodes, descriptions, launch files, configurations and dependencies. Our workspace is named `warehouse_ws`.

## WHY: Separate responsibilities

Separating the robot description, simulation, startup logic, navigation and missions makes each component easier to test, reuse and maintain.

| Package | Responsibility |
|---|---|
| `warehouse_description` | Robot Xacro/URDF and sensor definitions |
| `warehouse_gazebo` | Gazebo worlds, simulation assets, and launch files |
| `warehouse_bringup` | Combined system startup |
| `warehouse_navigation` | SLAM, localization and Nav2 configuration |
| `warehouse_missions` | C++ delivery mission manager |

## Prerequisites

- Ubuntu 24.04 LTS
- ROS 2 Jazzy installed at `/opt/ros/jazzy`
- Gazebo Harmonic and ROS–Gazebo integration packages
- Git, colcon, rosdep and a C++ compiler

Install common development and simulation utilities if needed:

```bash
sudo apt update
sudo apt install -y git python3-colcon-common-extensions python3-rosdep \
  ros-jazzy-ament-cmake ros-jazzy-ros-gz-sim ros-jazzy-ros-gz-bridge
```

If `rosdep` is not initialized on your machine, initialize it once with `sudo rosdep init`, then run `rosdep update`.

## HOW: Create the workspace

In a fresh terminal:

```bash
source /opt/ros/jazzy/setup.bash
mkdir -p ~/warehouse_ws/src
cd ~/warehouse_ws/src
```

Create the five packages (only if they do not already exist):

```bash
ros2 pkg create warehouse_description --build-type ament_cmake
ros2 pkg create warehouse_gazebo --build-type ament_cmake
ros2 pkg create warehouse_bringup --build-type ament_cmake
ros2 pkg create warehouse_navigation --build-type ament_cmake
ros2 pkg create warehouse_missions --build-type ament_cmake \
  --dependencies rclcpp rclcpp_action nav2_msgs geometry_msgs std_msgs sensor_msgs
```

Our mission code will use C++17; add `set(CMAKE_CXX_STANDARD 17)` to its `CMakeLists.txt` when implementing it. Do not change the language standard of every package unnecessarily.

Build:

```bash
cd ~/warehouse_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

Check package discovery:

```bash
ros2 pkg prefix warehouse_gazebo
ros2 pkg list | grep '^warehouse_'
```

The first command should print an install prefix inside `~/warehouse_ws/install/`; the second should list the five packages.

## Important: Source the right environment

**New terminal:** source the base ROS installation, then the built workspace.

```bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash
```

Do not source a deleted or not-yet-built `install/setup.bash`. If `AMENT_PREFIX_PATH` or `CMAKE_PREFIX_PATH` warnings reference a removed installation, open a clean terminal and rebuild before sourcing the workspace.

## GitHub setup

If creating this project as a new Git repository, run `git init` in `~/warehouse_ws` and connect it to a new GitHub remote. **If cloning this existing project, do not run `git init` again.**

Use a `.gitignore` at the workspace root:

```gitignore
/build/
/install/
/log/
__pycache__/
*.pyc
.vscode/
```

Build and install directories are generated locally and should not be committed.

When adding your own changes:

```bash
cd ~/warehouse_ws
git status
git add src docs README.md .gitignore
git commit -m "docs: add ROS 2 workspace setup tutorial"
git push origin main
```

If your remote contains commits that are not local, fetch and reconcile them rather than force-pushing. For this repository, you can also simply clone the existing `main` branch.

## Troubleshooting

| Symptom | Likely cause | Check or fix |
|---|---|---|
| `Package not found` | Workspace not sourced or package not built | `colcon build`, then `source install/setup.bash` |
| `unknown package` | Misspelled package name | `colcon list` |
| `AMENT_PREFIX_PATH doesn't exist` | Old shell points to deleted install path | Open fresh shell, rebuild, source again |
| Launch file missing from share directory | Resource not installed or not saved in `src` | See Lesson 02 installation rule |
| Build error after changing dependencies | Missing package or uninstalled dependency | `rosdep install --from-paths src --ignore-src -r -y` |

## Industry use

This modular package layout mirrors the separation of robot description, simulation, navigation and application logic in production robotics projects. Teams can develop and test subsystems independently.

## Exercise

1. Identify the five packages with `colcon list`.
2. Explain why `src/` is version-controlled but `build/` and `install/` are not.
3. Build only the Gazebo package with `colcon build --packages-select warehouse_gazebo`.

**Next:** [Lesson 02 — Build a Warehouse Environment](02-warehouse-environment.md).
