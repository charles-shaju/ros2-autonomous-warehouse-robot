# Lesson 03 — Design a Warehouse AMR with Xacro

> ROS 2 Jazzy · Ubuntu 24.04 · Gazebo Harmonic  
> **Status:** User verified Xacro generation, RViz visualization, TF/joint-state checks and spawning in the populated Gazebo warehouse. Motor control and simulated sensor output are **not** part of this lesson.
>
> **Previous:** [Lesson 02 — Warehouse environment](02-warehouse-environment.md) · **Next:** Lesson 04 — ros2_control and differential drive (upcoming).

## Learning goals

Build a custom two-wheel differential-drive Autonomous Mobile Robot (AMR), understand its link/joint structure, generate and validate URDF with Xacro, visualize it in RViz2, and spawn it in the Gazebo warehouse.

This is the **robot-description** phase. It gives us geometry and joint definitions to reuse in future motion-control, SLAM and Nav2 lessons.

## 1. WHAT: URDF, Xacro, links, joints and TF

- **URDF:** XML robot model describing rigid links, joint relationships, visuals, collisions and inertias.
- **Xacro:** Macro processor that generates URDF. Reusable parameters and macros avoid duplicating wheel geometry and inertia expressions.
- **Link:** A rigid robot part (chassis, wheel, caster, LiDAR mount, IMU mount).
- **Joint:** Defines how two links are connected, e.g. fixed or continuously rotating.
- **TF:** Coordinate-frame relationships used to locate robot components relative to one another.
- **SDF:** Gazebo's simulation format. We used SDF for the warehouse *world*, and Xacro → URDF for the *robot*.

### WHY this matters in industry

A parameterized robot description supports multiple mechanical variants, fast sensor-placement changes, repeatable visualization and simulation, and collision-aware robotics pipelines. A realistic controller still requires separate actuation, odometry and simulation integration.

## 2. Robot design specifications

These are **our initial simulation design values**, not manufacturer specifications.

| Parameter | Value |
|---|---:|
| Robot type | Differential-drive AMR |
| Chassis length | 0.60 m |
| Chassis width | 0.44 m |
| Chassis height | 0.16 m |
| Chassis mass | 10 kg |
| Wheel radius | 0.10 m |
| Wheel width | 0.05 m |
| Wheel-center separation | 0.50 m |
| Wheel mass | 0.8 kg each |
| Caster radius | 0.04 m |
| Caster mass | 0.2 kg |
| Chassis center above floor | 0.18 m |
| Nominal driving direction | +X |

**Coordinate convention:** X forward, Y left, Z up. Left wheel center has positive Y; right wheel center has negative Y.

### Link / joint tree

```text
base_footprint
└── [fixed] base_footprint_joint
    └── base_link
        ├── [continuous] left_wheel_joint  → left_wheel_link
        ├── [continuous] right_wheel_joint → right_wheel_link
        ├── [fixed] caster_joint          → caster_link
        ├── [fixed] lidar_joint           → lidar_link
        └── [fixed] imu_joint             → imu_link
```

Later, odometry and localization will introduce a transform chain like `map → odom → base_footprint → base_link`. **This lesson does not publish the `map` or `odom` frames.**

## 3. HOW: Prepare the package

Use the package created in Lesson 01. Do not recreate it if it already exists.

```bash
source /opt/ros/jazzy/setup.bash
cd ~/warehouse_ws

mkdir -p src/warehouse_description/{urdf,launch,rviz}

sudo apt update
sudo apt install -y \
  ros-jazzy-xacro \
  ros-jazzy-robot-state-publisher \
  ros-jazzy-joint-state-publisher-gui \
  ros-jazzy-rviz2 \
  ros-jazzy-ros-gz-sim \
  liburdfdom-tools
```

### 3.1 Create the Xacro file

Source: [`warehouse_amr.urdf.xacro`](../src/warehouse_description/urdf/warehouse_amr.urdf.xacro). **This tracked source file is the complete robot model.** Copy or inspect it rather than duplicating a long XML listing in this documentation.

```bash
code ~/warehouse_ws/src/warehouse_description/urdf/warehouse_amr.urdf.xacro
```

#### How the file is organized

| Xacro section | Function |
|---|---|
| Properties | Centralize robot dimensions, wheel separation and masses |
| Materials | Distinguish chassis, wheels, caster and sensor housings |
| Inertia macros | Calculate moments of inertia for box, cylinder and sphere |
| `base_footprint` | Ground-level reference frame |
| `base_link` | Main blue chassis link |
| `drive_wheel` macro | Creates left and right wheels from one definition |
| `caster_link` | Simplified passive support |
| `lidar_link`, `imu_link` | Sensor-mount frames and visual geometry |

Example from the real project:

```xml
<xacro:property name="wheel_radius" value="0.10"/>
<xacro:property name="wheel_separation" value="0.50"/>

<xacro:drive_wheel side="left" sign="1"/>
<xacro:drive_wheel side="right" sign="-1"/>
```

The two wheels are `continuous` joints and both use the Y axis, matching the model's intended forward direction. The wheel-cylinder visual/collision geometry is rotated to align with this axis.

The chassis and wheels have simple box/cylinder collision shapes for predictable contact. The LiDAR and IMU are **mounting frames**, not functioning simulated sensors yet.

### 3.2 Understanding inertia

The chassis is modeled as a rectangular solid. For a mass `m`, length `l`, width `w`, height `h`:

```text
Ixx = m(w² + h²) / 12
Iyy = m(l² + h²) / 12
Izz = m(l² + w²) / 12
```

The Xacro uses reusable `box_inertia`, `cylinder_inertia` and `sphere_inertia` macros. Reasonable nonzero inertias matter for stable physics.

The caster is a **fixed, low-friction sphere**. This is an early-stage simplification, not a physically accurate swiveling caster. We will reassess contact and traction once wheel controllers are added.

## 4. Install package resources

### `CMakeLists.txt`

Make sure the description package has an installation rule before `ament_package()`:

```cmake
cmake_minimum_required(VERSION 3.8)
project(warehouse_description)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY urdf launch rviz
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
```

Preserve other required settings if your existing CMake file has more content.

### `package.xml`

Inside `<package>`, add these execution dependencies if not already declared:

```xml
<exec_depend>xacro</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>joint_state_publisher_gui</exec_depend>
<exec_depend>rviz2</exec_depend>
<exec_depend>launch</exec_depend>
<exec_depend>launch_ros</exec_depend>
<exec_depend>ament_index_python</exec_depend>
```

## 5. Generate and validate URDF

```bash
cd ~/warehouse_ws

ros2 run xacro xacro \
  src/warehouse_description/urdf/warehouse_amr.urdf.xacro \
  -o /tmp/warehouse_amr.urdf

check_urdf /tmp/warehouse_amr.urdf
```

**Expected:** `check_urdf` parses the model and prints a valid link/joint hierarchy. If the command fails, fix Xacro/XML syntax and parent/child references before continuing.

> **Edit the Xacro source, not the generated `/tmp/warehouse_amr.urdf`.** The generated file will be overwritten on the next conversion.

## 6. Visualize the robot in RViz2

The repository contains the complete [`display.launch.py`](../src/warehouse_description/launch/display.launch.py). The launch file:
1. Resolves the installed Xacro path.
2. Processes it into URDF using Python's `xacro` module.
3. Starts `robot_state_publisher` with the robot description.
4. Starts `joint_state_publisher_gui` for movable-wheel joint angles.
5. Starts RViz2.

Build, source and run:

```bash
cd ~/warehouse_ws
colcon build --packages-select warehouse_description --symlink-install
source install/setup.bash

ros2 launch warehouse_description display.launch.py
```

In RViz2:

1. Set **Fixed Frame** = `base_footprint`.
2. Add **RobotModel**. Select the robot description **topic** (typically `/robot_description`); do not confuse it with an unused file path.
3. Add the **TF** display to inspect coordinate frames.
4. Move left and right wheel sliders in the Joint State Publisher GUI.

**Expected:** blue rectangular chassis, two black side wheels, a caster, LiDAR housing and IMU block. Wheel visuals move when the joint sliders change. The robot stays at the origin — the sliders do **not** simulate driving.

### Inspect ROS state

In a new sourced terminal:

```bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash

ros2 node list
ros2 topic echo /joint_states --once
ros2 run tf2_ros tf2_echo base_link lidar_link
```

The final command should report a fixed transform placing the LiDAR relative to the chassis.

## 7. Spawn in the populated warehouse (Gazebo Harmonic)

First close the RViz preview if you do not need it. Keep the Gazebo environment and robot-preview workflows separate until controller/TF integration.

**Terminal 1 — Warehouse:**

```bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash
ros2 launch warehouse_gazebo warehouse.launch.py
```

**Terminal 2 — Generate URDF and spawn:**

```bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash

ros2 run xacro xacro \
  ~/warehouse_ws/src/warehouse_description/urdf/warehouse_amr.urdf.xacro \
  -o /tmp/warehouse_amr.urdf

ros2 run ros_gz_sim create \
  -world warehouse \
  -file /tmp/warehouse_amr.urdf \
  -name warehouse_amr \
  -x 0 -y 0 -z 0.05
```

**Spawn coordinates:** `x=0, y=0, z=0.05` were the tutorial's starting example. On another warehouse layout, adjust X/Y to an open floor area and Z to avoid initial interpenetration.

### Verify

```bash
gz model --list
gz model -m warehouse_amr --pose
```

**Expected:** `warehouse_amr` is listed and remains visible on the physical ground plane. The user confirmed the lesson's practical stages worked.

> **Not implemented yet:** Gazebo ros2_control plugin, velocity-controlled wheel joints, `/cmd_vel` motion, odometry, live LiDAR scan or IMU data. The Xacro describes geometry only.

## 8. Troubleshooting

| Symptom | What to check |
|---|---|
| Xacro/URDF parsing error | XML quotes, macro names, `parent`/`child` link names; rerun `check_urdf` |
| Model absent in RViz | Fixed Frame, RobotModel description source and `robot_state_publisher` |
| Wheels absent or sliders ineffective | `/joint_states` output; continuous joint names; GUI node |
| `display.launch.py` not found | File saved in `src/warehouse_description/launch/`, CMake install rule, rebuild and source |
| Spawn command fails | `ros_gz_sim` installed, correct `-world warehouse`, Gazebo running and `/tmp/warehouse_amr.urdf` exists |
| Robot falls through floor | Inspect warehouse ground `<collision>` (Lesson 02), model positions and physics |
| Robot tilts or moves unexpectedly | Wheel/caster ground contact, mass/inertia, collision overlaps, spawn pose |
| No `/scan`, `/imu/data`, odometry or movement | Expected at this stage; sensors and controllers are future lessons |

## 9. Verification checklist

- [x] Custom Xacro file created
- [x] Converted Xacro → URDF
- [x] URDF validated
- [x] Visualized robot in RViz2
- [x] Tested wheel joint sliders
- [x] Checked robot TF relationships
- [x] Spawned the robot in the warehouse
- [x] Confirmed stable model visibility

These are based on the completed lesson report, not a remote test of hardware.

## 10. Industry applications

- **Kinematic and frame modelling:** Common foundation for TF, localization, motion planning and perception.
- **Modular robot platforms:** Shared base with interchangeable sensors or wheel dimensions.
- **Digital twins:** Robot geometry tested inside a simulated workcell or warehouse.
- **Collision and contact validation:** Check placement before developing motor control.
- **System integration:** Robot description becomes input to controllers, RViz, SLAM and Nav2.

## 11. Exercises and interview preparation

1. Change the chassis length to 0.70 m. Regenerate URDF and inspect the change in RViz.
2. Increase wheel radius from 0.10 m to 0.12 m. Explain what else must be updated for proper floor contact and accurate differential-drive odometry.
3. Explain why wheel joints are `continuous` but sensor mounting joints are `fixed`.
4. Explain the difference between `<visual>`, `<collision>` and `<inertial>`.
5. In an interview, explain **URDF vs Xacro vs SDF**, and why this project uses each.

## 12. GitHub usage

The tracked project source is:

```text
src/warehouse_description/
├── urdf/
│   └── warehouse_amr.urdf.xacro
├── launch/
│   └── display.launch.py
├── rviz/
├── CMakeLists.txt
└── package.xml
```

When making subsequent edits locally, synchronize with `main` and commit your source changes, not the generated `build/` or `install/` directories.

```bash
cd ~/warehouse_ws
git status
git add src/warehouse_description
git commit -m "feat: refine warehouse AMR description"
git pull --rebase origin main
git push origin main
```

If there are no source changes, skip the commit. If a rebase conflicts, resolve it before pushing.

**Next lesson:** Add Gazebo ros2_control and `diff_drive_controller`, then verify wheel movement, joint states, odometry and TF in the warehouse.
